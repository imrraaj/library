---
title: "Tool Schemas & Agent Loops"
description: "How an LLM agent loop really works: tool-call message lifecycle, strict schemas with enums and helpful errors, tool_choice, token/cache costs, idempotency, and the four stopping rules that keep loops from spinning forever."
tags:
  - ai
  - ai-fundamentals
  - agents
  - tools
  - tool-calling
---

# Tool Schemas & Agent Loops

> [!info] In one line
> An agent is a `while` loop around a **stateless** text API. The model never runs your code or touches your database; everything it knows about your backend comes from the JSON tool definitions and the conversation you resend each turn. Good schemas and four guardrails in *your* loop fix most "the model is dumb" failures.

**Source:** [Tool schemas and stopping conditions for reliable agent loops](https://flaviocopes.com/tool-schemas-stopping-conditions/) · **Notes:** scan pages 19–20 ([[13-original-handwritten-notes|see scans]])

## 1. The loop, step by step

```mermaid
sequenceDiagram
  participant App as Your app / runner
  participant LLM as LLM API
  participant Tool as Tool handler

  App->>LLM: messages + tools JSON + tool_choice
  LLM-->>App: message.tool_calls (id, name, args JSON string)
  Note over App: Check finish_reason before parsing args
  App->>Tool: Validate args + run handler
  Tool-->>App: result or error JSON
  App->>App: Append role:"tool" message with matching tool_call_id
  App->>LLM: Updated messages (all prior turns resent)
  LLM-->>App: final text (finish_reason: stop) OR another tool call
  Note over App: Verify real outcome or escalate
```

- The model has **no memory** between calls. On every turn you send the conversation history plus the JSON list describing your tools.
- Everything the model knows about your backend comes from those definitions and your prompt. If something is unclear, it guesses — and guessing inside a loop is not free.
- By turn 10, your tool schemas have been sent ten times. Sloppy tools hurt both reliability and cost.

## 2. Tool-call message lifecycle

When the model chooses a tool, it emits a structured tool call in `message.tool_calls`:

```json
{
  "id": "call_abc123",
  "type": "function",
  "function": {
    "name": "list_orders",
    "arguments": "{\"status\":\"paid\",\"region\":\"EU\"}"
  }
}
```

Rules from the notes and source:

- **Check `finish_reason` before parsing JSON.** Never run tool calls when `finish_reason === "length"` (arguments are cut off), `content_filter`, or the message is a refusal.
- Append the assistant message, then **one `role: "tool"` message for every tool call** the model made, with the matching `tool_call_id`.
- **Even if a tool fails, times out, or throws**, append a tool result for that ID. Skipping one ID makes the next API call fail with **HTTP 400**.
- When running multiple independent tools in parallel, use `Promise.allSettled()` so every result/failure is collected and appended.
- **Idempotency:** for side-effecting tools, derive an idempotency key from `(runId, toolName, args)` so a retried call doesn't double-charge or double-refund.

### `tool_choice` steers the model

| Value | Meaning |
|---|---|
| `auto` | Let the model choose between calling a tool and replying with text |
| `required` | Must call at least one tool |
| `none` | No tool calls; final answer only |

## 3. Designing tool schemas a model can use

- **3–8 tools per agent** (notes + source). Verb-first names that group complete jobs: `list_orders`, `mark_order_refunded` — not every REST endpoint or database table.
- If you can't explain a tool in one sentence without "or", split it into two tools.
- **Flat arguments with enums.** Free-text filter strings are the worst; the model will try `"state:paid AND region:EU"`, then `filter_mode: "and"`, then drop flags. Give each filter its own flat field, and use `enum` whenever values come from a fixed list.
- **Too many boolean flags create conflicting states.** Three booleans (`include_all`, `include_archived`, `exact_match`) make 8 combinations. Replace with one enum:

```json
"visibility": { "type": "string", "enum": ["active_only", "include_archived"] }
```

- Split `dry_run: true` into separate preview and write tools instead of a flag.
- **Turn on `strict: true`** (or the provider equivalent) so the server blocks illegal tokens during generation. Requirements:
  - `additionalProperties: false` on every object (nested objects too)
  - Every property listed in `required`; optional fields use nullable types like `["string", "null"]`
  - Complex patterns may be rejected — keep schemas simple and run business checks in your handler after `JSON.parse()`
- **Descriptions: 1–2 sentences.** Say what it does, whether it mutates state, where IDs come from, and **when not to call it** ("Read-only. Do not call again with the same filters once you have the order ID.").
- **Helpful errors.** Never return a bare `ERR_INVALID_FILTER`. Return a small JSON object with a plain `message`, a `hint` for what to try next, and `retryable: false` when retrying is pointless, so the model can recover instead of guessing again.
- **Page reads and cap output size.** Return `limit = 20` pages and cap tool outputs around ~8,000 characters inside valid JSON metadata so a 14,000-row query doesn't blow up the context window. The notes: **cap oversized tool output before adding**.

```json
{
  "type": "function",
  "function": {
    "name": "mark_order_refunded",
    "strict": true,
    "description": "Mark one paid order as refunded. Mutates state. Call only after confirming the order ID with list_orders. Never call on pending or refunded orders.",
    "parameters": {
      "type": "object",
      "additionalProperties": false,
      "required": ["order_id", "reason"],
      "properties": {
        "order_id": { "type": "string", "description": "Exact order ID from list_orders, like ord_101." },
        "reason": {
          "type": "string",
          "enum": ["customer_request", "duplicate_charge", "fraud_prevention"],
          "description": "Refund category stored on the order."
        }
      }
    }
  }
}
```

### How tool definitions affect token costs & caching

- A bloated CRUD schema (40 tools, huge JSON schemas) is sent on **every turn**, even when the model only calls one tool.
- Keep the tool array **stable and consistently ordered** so the prompt cache stays warm. **Adding or reordering tools mid-chat breaks the cache** (see [[07-token-pricing-and-budgeting|Token Pricing & Budgeting]]).
- Keep descriptions short and stable; avoid random keys or timestamps in tool definitions.

## 4. Why agent loops spin forever (and the 4 stopping rules)

Three common causes:

1. **Retried bad arguments** — vague errors make the model tweak arguments forever.
2. **Vague upstream outages** — a 503 makes a helpful model retry the same call hoping the outage clears.
3. **Missing exit checks** — the model apologizes, the API returns `stop`, and your code logs a silent failure as "done".

> [!important] "Stop after 3 retries" is advice; your loop must enforce exits
> Every stopping condition belongs in code around the model call, not in the prompt.

### Rule 1 — Max turns + hard timeout

Set `maxTurns` for the workflow (e.g. 6–8 for a 2–4 turn job) and pass `AbortSignal.timeout(maxDurationMs)` into the model fetch **and** every tool call so a stuck socket can't hang your server.

### Rule 2 — Token and dollar budget

Read real usage from `usage.prompt_tokens` and `usage.completion_tokens` after each turn. Before the next turn, halt if `totalTokens` or spend hits the cap. Don't estimate with `text.length / 4` when the API gives exact usage.

### Rule 3 — Duplicate-call circuit breaker

- Hash `toolName + sorted JSON args` (so `{region,status}` and `{status,region}` match).
- If the same signature appears 2–3 times, block it before running the tool and halt the loop. Allow read-only polling tools a higher repeat allowance.
- Track `consecutiveErrors` (e.g. 3) to catch models that tweak arguments slightly and fail every turn.

### Rule 4 — Clear finish / escalation path

- Handle abnormal reasons first: never execute tool calls on `length`; halt on `content_filter` or refusals.
- On a normal `stop`, **verify the real outcome in code** (e.g. confirm `ord_101` is actually `refunded`), or require a `finish` / `escalate` tool call.
- Return one structured result: `{ status, stopReason, lastError, turns, totalTokens }` so the UI can hand off cleanly.

```mermaid
flowchart TD
  A["Start turn"] --> B{"Hit max turns,<br/>timeout, or token/$ budget?"}
  B -- "Yes" --> Z["Stop / escalate with partial result"]
  B -- "No" --> C["Call model API"]
  C --> D{"What did the model return?"}
  D -- "Truncated / filtered / refused" --> Z
  D -- "Tool call(s)" --> E{"Duplicate-call circuit breaker?"}
  E -- "Tripped" --> Z
  E -- "New call" --> F["Validate + run tool;<br/>append result for every tool_call_id"]
  F --> G{"Too many consecutive errors?"}
  G -- "Yes" --> Z
  G -- "No" --> A
  D -- "finish_reason: stop" --> H["Verify real outcome in code"]
  H -- "Verified" --> Y["Return completed structured result"]
  H -- "Not done" --> Z
```

### Live benchmark: schema + breaker

On `gpt-4.1-mini`, refunding a paid EU order:

| Scenario | Turns | Tool calls | Tool errors | Total tokens | Refunded? | Stop reason |
|---|---:|---:|---:|---:|---|---|
| Sloppy 3-tool schema | 7 | 6 | 6 | 1,783 | No | `end_turn` |
| **Tight strict schema** | **3** | **2** | **0** | **788** | **Yes** | `end_turn` |
| Forced 503 retry loop | 3 | 3 | 2 | 819 | Halted safely | `duplicate_call_loop_breaker` |

Tightening the schema alone cut turns from 7 to 3 and tokens by **56%**. The duplicate-call breaker stopped the 503 loop on turn 3 instead of letting it spin for ten turns. Notice the sloppy run ended cleanly with `end_turn` even though the refund never happened — **`stop` does not mean success**.

![[tool-schema-benchmark.webp|760]]

*Live `gpt-4.1-mini` tool schema and stop-condition benchmark from the source article. Source: [Flavio Copes — Tool schemas and stopping conditions](https://flaviocopes.com/tool-schemas-stopping-conditions/).*

> [!tip] When not to use a loop
> If every request runs the same 2–3 steps in a fixed order, a plain script with one structured-output call is faster, cheaper, and easier to test. Reserve agent loops for workflows that genuinely need model-chosen tools.

---

### From the notes (scan pages 19–20)

- Everything model knows about tools comes from tools JSON.
- Emits structured tool call → `message.tool_calls`: `id`, function name, arguments as a JSON string.
- Check `finish_reason` before JSON parse.
- Append `role: "tool"` for every tool call made; if a tool fails, times out, or throws, still append a result. Skip one ID → conversation 400s out.
- `tool_choice`: `auto` → model chooses tool vs text; `required` → at least one tool call; `none` → final answer.
- Effect of tools array on token costs: bloated CRUD schema sent every turn; keep caches warm → stable array of tools; adding/changing order breaks cache.
- Strict mode: 3–8 tools per agent; every prop required; `additionalProperties: false`; use enums instead of boolean flags; add param descriptions.
- Error message should tell the exact error so the model can recover; cap oversized tool output; `Promise.allSettled()` for parallel calls.
- Idempotency for needed tool calls derived from `(runId, toolName, args)`.
- How to stop: `stop_reason`/`finish_reason`; max turn cap; wall-clock deadline; token/dollar budget; error loop breakers; duplicated tool calls.

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 19 — Tools, tool calls & messages**

![[page-19.jpg|700]]

**Page 20 — Strict tool schemas & stop rules**

![[page-20.jpg|700]]

**Related:** [[03-hallucinations-and-sycophancy|Hallucinations & Sycophancy]] · [[04-structured-outputs-and-few-shot|Structured Outputs & Few-Shot]] · [[06-context-degradation|Context Degradation]] · [[08-prompt-injection-and-jailbreaks|Prompt Injection & Jailbreaks]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]
