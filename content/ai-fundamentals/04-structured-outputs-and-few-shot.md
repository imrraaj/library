---
title: "Structured Outputs & Few-Shot"
description: "How to get reliable JSON from LLMs: strict JSON Schemas for shape, nullable fields and rationale-first ordering for judgment, borderline few-shot examples, runtime checks, and when to skip structured outputs."
tags:
  - ai
  - ai-fundamentals
  - llm
  - structured-outputs
  - few-shot
---

# Structured Outputs & Few-Shot

> [!info] The core split
> There are two separate jobs: **shape** (valid JSON with the exact keys and types) and **judgment** (applying your rules to tricky inputs). Strict JSON Schemas handle shape. Key order, nullable fields, clear rules, and 3–5 borderline examples handle judgment. **Valid JSON is not the same thing as a true answer.**

**Source:** [Structured outputs and few-shot examples](https://flaviocopes.com/structured-outputs-few-shot/) · **Notes:** scan pages 10–11 ([[13-original-handwritten-notes|see scans]])

## 1. Four ways to ask for JSON

| Option | Stops markdown fences | Exact keys & types | Strict enums | What can still go wrong |
|---|---|---|---|---|
| **Prompt-only JSON** ("reply with JSON") | No | No | No | Fences, extra prose, renamed keys, broken syntax |
| **JSON mode** (`response_format: { type: "json_object" }`) | Yes | No | No | Valid JSON with missing keys or wrong types |
| **Strict structured outputs** (`json_schema`, `strict: true`) | Yes | Yes | Yes | Cut-off output, refusal, empty strings, wrong labels/values |
| **Strict tool calling** (`strict: true` on a tool) | Yes | Yes | Yes | Wrong tool picked, extra loop turn |

- The notes: "OpenAI-compatible endpoint provides a structured output param." OpenAI, Anthropic, and Gemini expose the details differently; the examples here use the OpenAI-compatible `response_format` shape from the source article.
- Use **structured outputs** when one call should return one typed object; use **tool calling** when the model needs to choose actions in a loop.

## 2. How strict structured outputs work

At each generated token, the model scores the whole vocabulary, and the server **blocks any token that would violate your JSON Schema** (gives it 0% chance). Right after `{"category":"`, triple backticks, prose, and invented enum values like `"bugfix"` are blocked. Only schema-valid tokens can be picked.

```mermaid
flowchart TD
  A["Prompt + rules + few-shot examples + JSON Schema"] --> B["Model scores next token"]
  B --> C["Server blocks tokens that break the schema"]
  C --> D["Model picks among valid tokens only"]
  D --> E["Valid JSON shape"]
  E --> F["App runtime checks:<br/>refusal, finish_reason, JSON.parse, Zod"]
  F --> G["App uses validated object"]
```

> [!important] What strict mode cannot do
> It locks **syntax**, not **truth**. If the model misreads the input, strict mode will happily lock the wrong answer into perfect JSON. It also doesn't enforce every JSON Schema keyword (see §3), so app-side validation is still required.

## 3. Schema rules and traps

### What strict mode requires

- `additionalProperties: false` on **every** object, including nested objects.
- **Every property listed in `required`.** Strict mode rejects schemas that allow omitted keys.
- If a field can be absent, make it **nullable** instead of optional:

```json
"issue_id": { "type": ["string", "null"] }
```

- Types, `properties`, `required`, `additionalProperties`, nullable types, small enums, and `const` are the safe core.
- Constraints like `minimum`, `maximum`, `minLength`, `maxItems`, and complex regex `pattern` are **often rejected or ignored** by strict-mode servers. Enforce those in app code (e.g. Zod `safeParse()` plus `.superRefine()`).
- Run real business checks in your handler after `JSON.parse()`: ownership, allowed state transitions, cross-field consistency.

> [!example] Nullable vs required string
> In a 10-entry missing-field test, a required `type: "string"` field forced empty strings on **10/10** entries. Changing it to `type: ["string", "null"]` returned clean `null` on **10/10** entries. If the model can't omit a field and can't return `null`, it will invent `""`, `"N/A"`, or a fake ID.

### Other schema traps from the notes

- **Too many optional "nice to have" fields** bloat the schema, waste output tokens, and give the model more places to guess. Keep the object flat and small.
- **Too many boolean flags** create conflicting states. Prefer one `enum` when values are mutually exclusive.
- **Missing a fallback label.** A strict enum forces a choice even when no label fits; add `"other"` or `"unknown"`.
- **Fake `"confidence"` numbers.** A model can happily print `0.95` while guessing. Use a dedicated classifier or real token probabilities if you need calibrated confidence.
- **Fewer, cleaner categories** beat overlapping buckets like `bug`, `bugfix`, `patch`, `hotfix`.

## 4. Key order sets thinking order

Because the model writes left to right, the first keys are decided before it has reasoned about the rest. If `category` comes first, it has to commit to a label before working through the input.

**Put reasoning before the label:**

```json
{
  "rationale": "Logs a warning for a future major version while current callers still work.",
  "category": "deprecation",
  "breaking": false,
  "needs_migration": false,
  "issue_id": null
}
```

A short one-sentence `rationale` lets the model work out whether the change is breaking, a deprecation, a feature, or internal *before* it picks the label. In the source test, moving `rationale` first took exact match from **86.7% → 100%**.

## 5. Few-shot examples that actually help

- **Use 3–5 examples**, and spend them on **borderline cases**, not obvious ones. "Added dark mode → feature" teaches nothing; a soft deprecation, a CI-only change, or a silent default change teaches your rules.
- **Pass examples as real `user` / `assistant` messages**, with the assistant content generated by `JSON.stringify()` so it always matches your live schema. Update examples in the same edit as the schema.
- **Keep rules short:** a 5–10 line policy plus 3–5 edge cases often beats a wall of prose.
- **The notes' eval guidance:** aim for 3–5 examples in the prompt, and build a separate test set of **100–500 labeled edge cases** across your categories (30–40 categories if your taxonomy is that large). Keep production mistakes in an `evals.jsonl` file.
- **Prompt caching:** the rules and examples should stay fixed so the prompt prefix stays cacheable. Don't inject timestamps or per-request examples into the cached prefix; if examples must vary, keep only the stable part at the top.
- **Dynamic examples + schema + policy** are the pieces; don't let examples contradict the stated rules.

### Measured effect of examples

| Setup (`gpt-4.1-mini`, 30 release notes) | Valid schema | Exact match | Avg out tokens | Median latency |
|---|---:|---:|---:|---:|
| Prompt-only, 0-shot | 0% | 0% | 27 | 807 ms |
| Strict schema, 0-shot, verdict first | 100% | 86.7% | 15 | 650 ms |
| Strict schema, rationale first | 100% | **100%** | 60 | 938 ms |
| Strict + rationale + 4-shot examples | 100% | **100%** | **38** | **827 ms** |

Adding 4 borderline examples kept 100% exact match while cutting output tokens by **37%** (60 → 38) and running **111 ms faster** than rationale-only (827 vs 938 ms), even though input tokens rose from 255 to 460.

![[structured-bench-terminal.webp|760]]

*Live 150-call structured outputs benchmark from the source article. Source: [Flavio Copes — Structured outputs and few-shot examples](https://flaviocopes.com/structured-outputs-few-shot/).*

> [!warning] Even strict mode can return empty output
> In the source test, `gpt-6-luna` with `strict: true` scored 29/30 and returned an empty string `""` on one entry when hidden reasoning tokens ate the completion budget. Always check `finish_reason`, refusals, and emptiness in code.

## 6. Runtime validation checklist

The notes: **200 response → check for refusal → check cut-off or empty → parse → use in app.**

1. Non-OK HTTP status → handle API error.
2. `message.refusal` present → handle refusal.
3. `finish_reason === "length"` or `"content_filter"` → incomplete; don't run tools on it.
4. Empty content → error.
5. `JSON.parse()` → syntax.
6. Validate against your schema (e.g. Zod `safeParse()`), including cross-field rules like "`category === 'breaking'` implies `breaking: true`".
7. Verify facts separately when truth matters — see [[03-hallucinations-and-sycophancy|Hallucinations & Sycophancy]].

## 7. When not to use structured outputs

- **High-volume sorting with real confidence scores** → a tiny fine-tuned classifier or a purpose-built decision API is faster and cheaper.
- **Sub-50 ms latency budgets** → API calls sit around 650–1,400 ms; real-time middleware belongs in local code or SQL.
- **Fixed-format inputs** (CSV, Git diff headers, structured log lines) → parse in normal code for free.
- **Long-form writing** → stuffing prose into nested JSON hurts writing quality; generate prose freely and extract metadata in a second step.

---

### From the notes (scan pages 10–11)

- Shape → parses correctly (strict schemas). Rules → did the model apply rules properly (field order, nullable checks, other edge cases).
- Prompt-only; `response_format` → JSON schema (`name`, `strict: true`, `schema`); strict mode requires every property in `required`.
- Put reasoning before label; one label can determine another's value.
- Optional fields should be nullable (`type: ["string", "null"]`) so the agent doesn't invent strings.
- JSON Schema rules: `type`, `properties`, `additionalProperties`, `enum`, `const`; `minimum`/`maximum`/`minLength`/`pattern` often unsupported.
- Valid JSON can be wrong: wrong answers in text, logic errors. Edge-case examples beat easy ones.
- 3–5 examples; 30–40 categories → 100–500 labeled edge cases. Rationale first.
- Strict mode alone fixes syntax errors; strict mode still needs runtime checks.
- 200 → refusal → cut-off/empty → parse → use.
- Don't use for high-volume sorting with confidence scores, sub-50 ms latency, fixed-format parsing, or long-form writing.

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 10 — Structured outputs & schema rules**

![[page-10.jpg|700]]

**Page 11 — Runtime checks & few-shot**

![[page-11.jpg|700]]

**Related:** [[02-temperature-and-sampling|Temperature & Sampling]] · [[03-hallucinations-and-sycophancy|Hallucinations & Sycophancy]] · [[09-tool-schemas-and-agent-loops|Tool Schemas & Agent Loops]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]
