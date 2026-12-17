---
title: "Context Degradation"
description: "Why long chats get slower, costlier, and less reliable before they hit the context limit — giant tool outputs, dead-end guesses, stale snapshots, lossy compaction — and how to fix it with pruning, subagents, and fresh handoffs."
tags:
  - ai
  - ai-fundamentals
  - context
  - agents
  - context-engineering
---

# Context Degradation

> [!info] In one line
> A big context window tells you how much text the API will *accept*, not how much the model can keep sharp. Long chats get slower, more expensive, and start ignoring early rules long before the advertised limit — this is **context rot**. Every turn resends the whole history, and every old log, failed guess, and stale file competes for attention.

**Source:** [Context rot in long AI chats](https://flaviocopes.com/context-degradation/) · **Notes:** scan pages 14–15 ([[13-original-handwritten-notes|see scans]])

## 1. What degrades, and by how much

The model has no built-in "archive" flag. Old stack traces, old diffs, reversed instructions, and dropped guesses stay in the same thread as your active rules. The model has to guess from wording alone which older messages still count — and it tends to anchor on the wrong things.

The source's live tests on `gpt-4.1-mini` from ~2K to ~52K tokens:

| Test | Prompt tokens | Accuracy | Avg response time | Cost vs 2K |
|---|---:|---:|---:|---:|
| Buried 5-field config (~2K) | 2,092 | 5/5 | 956 ms | 1.0× |
| Buried 5-field config (~32K) | 28,864 | 5/5 | 1,789 ms | 13.8× |
| Buried 5-field config (~52K) | 52,034 | 5/5 | 2,000 ms | **24.9×** |
| 4 scattered numbers (~2K) | 1,852 | 4/4 + sum | 810 ms | 1.0× |
| 4 scattered numbers (~44K) | 37,843 | 4/4 + sum | 1,563 ms | 20.4× |

**Clean needle-in-a-haystack lookups still passed at 52K tokens.** The damage showed up in cost, latency, and *messy multi-turn chats*:

- Input tokens per turn jumped **24.9×**; with history resent every turn, 10 extra turns at 52K process half a million input tokens for a few small edits.
- On a 5-rule SQLite task after 18 noisy turns, the prompt hit **10,712 tokens** (105× bigger) and still passed all five rules — but the reply crept to **44 words out of a 45-word cap**, one word from breaking.
- Resetting to a fresh handoff cut prompt tokens by **98.9%** (10,712 → 116), brought latency back down, and returned the reply to 41 words.
- On a date-bug debugging test, a clean session solved it directly; a session polluted by earlier wrong guesses burned extra output tokens arguing against its own prior theory. Fresh chat was **52% fewer total tokens** and **28% faster**.

Raw "lost in the middle" benchmark scores can hide this. Real chats are full of **lookalike code**, old versions of the same file, and giant logs with repeated function names.

![[context-rot-terminal.webp|760]]

*Live context-rot benchmark from the source article: config lookup, rule counts, and debugging runs from 2K to 52K tokens. Source: [Flavio Copes — Context rot in long AI chats](https://flaviocopes.com/context-degradation/).*

## 2. Four things that quietly poison a long chat

| Poison | What it looks like | Why it hurts |
|---|---|---|
| **Giant tool outputs** | A `vitest` run with 90 stack traces, `tsc` dumping 400 errors, `git diff` hitting a lockfile, a minified file read into chat | One 15K-token dump gets re-sent on every later turn (15 more turns × 15K = 225K extra input tokens) |
| **Failed dead-end attempts left in history** | 10 turns chasing a wrong theory or a bad fix | The model predicts the next token from everything above it, including its own wrong guess — so it piles on more patches instead of backing up |
| **Contradicting instructions & stale code** | "Skip Redis, use SQLite instead" with both versions still in the prompt; old file reads kept as snapshots of what the file *used* to look like | No "outdated" label, so deleted params and cancelled rules sneak back in |
| **Lossy auto-compaction** | The tool compacts when context is 75–80% (some at ~85%) full | It keeps the broad story but drops exact header names, config values, edge cases, and smaller decisions you already made |

The notes' shorthand for the same four: **old diffs & lookalike code; sticking to an early wrong guess; tool-call logs; lossy auto-compaction.**

> [!warning] Prompt caching is not a cure
> Prompt caching lowers the bill and speeds up repeated prefixes. A cached 60,000-token pile of old logs is still a 60,000-token mess for the model to read. See [[07-token-pricing-and-budgeting|Token Pricing & Budgeting]].

## 3. Watching the warning signs

- **Track prompt tokens** — Quartz's own context meter is a start; the API's `usage.prompt_tokens` is the truth.
- **Compare `cached_tokens` to `prompt_tokens`.** If `cached_tokens` drops to 0, something near the top of your prompt changed (timestamp, reordered tools, edited history) and you're now paying the full prefill cost again.
- **Watch the model's behavior:** re-reading files it just opened, ignoring agreed rules, asking questions already answered, replies getting noticeably wordier or slower. That's the signal to reset, not a prompt to keep arguing.

```mermaid
flowchart TD
  A["Check session health"] --> B{"Two failed fixes or wrong-guess loop?"}
  B -- "Yes" --> C["Write short handoff + start fresh chat"]
  B -- "No" --> D{"Switching from research to coding?"}
  D -- "Yes" --> C
  D -- "No" --> E{"Next step needs heavy search<br/>(many files/logs)?"}
  E -- "Yes" --> F["Send to read-only subagent<br/>return only paths/lines/values"]
  E -- "No" --> G{"Above ~30K tokens or replies sluggish?"}
  G -- "Yes" --> H["Compact on purpose at a clean milestone<br/>then run survival check"]
  G -- "No" --> I["Keep going in this chat"]
```

## 4. Four ways to fix context rot

### 1. Start a fresh chat with a short handoff

Once a chat crosses **35K–45K tokens**, after **two failed guesses** on the same bug, or right after planning before writing code, write a short handoff brief, close the old thread, and open a new one.

A reusable template:

```text
Goal: [one sentence — what "done" looks like]

Hard rules:
- [exact config values, signatures, formatting constraints]
- [naming/header/response-shape rules that must not change]

Confirmed facts:
- [verified root cause, exact paths, what already passes/fails]

Dead ends (do not retry):
- [theories you already ruled out, and why]

Files in scope:
- [list exact paths]

Last check:
- [N passed, M failed — which tests]

Next step:
- [the single next action]
```

The **"Dead ends"** line is the most valuable part — without it a fresh chat will re-try the idea you just ruled out. Delete temporary handoff files when the job is done so they don't end up in git.

### 2. Prune giant tool outputs and compact on purpose

- Don't append raw huge outputs. Save the full log to a temp file on disk and return only the exit code, failing lines, first/last lines, and the log path. The source's example: a 55,000-character `vitest` dump (~14,000 tokens) shrinks to ~650 tokens.
- If you stay in one thread for a longer feature, **compact deliberately at a clean milestone** (e.g. right after tests pass) rather than waiting for automatic compaction at 75–85%. Ask it to preserve exact config values, file paths, and rejected ideas.
- The notes: **keep junk out of the main conversation** — truncate tool output *before* appending.

### 3. Send messy searches to a subagent

Read-only exploration (finding every caller, triaging a huge log, scanning a repo for a pattern) belongs in a **subagent's own context**. It can burn 25K tokens exploring and return a 300-token list of file paths, line numbers, and values; the clutter disappears with the subagent. Good tasks: codebase discovery, CI triage, diff checking. Don't bother for a small 2-file edit where you already know the change — spawning one just adds delay.

### 4. Run a survival check before letting the agent edit

After compaction or a fresh handoff, spend one quick turn asking the agent to reply in 6 lines or fewer with:

1. The exact hard rules and config values it must keep.
2. The exact files it plans to edit.
3. Any rejected approaches it will avoid.

You will spot missing details before a single line of code changes. The source saw a compacted summary turn `"X-Ledger-Key"` into "custom ledger header" and invent `X-Idempotency-Key`, drop a config flag, and lose the list of rejected approaches.

> [!tip] Move permanent rules out of chat history
> - Permanent project/architecture rules → **`AGENTS.md`**
> - Exact constants/config values → **config files**
> - Behavioral requirements → **unit tests** (failing tests survive compaction and model swaps)
>
> The notes' exact split: *permanent + architecture rules in AGENTS.md; behavioral requirements → unit tests; config in config files.*

## 5. Practical policy

- **Keep going** under ~25K–30K tokens when iterating tightly on one module and replies stay sharp.
- **Use a subagent** when the next step means reading ten unfamiliar files or triaging a big error log.
- **Compact on purpose** at a clean milestone once tests pass, then run the survival check.
- **Start fresh with a handoff** after two failed guesses, after planning, or when the model re-reads files it just opened or ignores agreed rules.
- Skip resets for short brainstorming (resetting too early flattens nuance) and quick 5-turn tweaks (handoff overhead is bigger than the benefit).

---

### From the notes (scan pages 14–15)

- Long chat history → more latency, more cost (24× input in long prompts).
- Context degradation happens well before the advertised context limit; every follow-up re-sends everything.
- Four poisons: old diffs & lookalike code; sticking to early wrong guess; tool call logs; lossy auto-compaction.
- Every old file stays in chat as a snapshot of what it looked like.
- Auto-compaction at 75–80% full frees context but loses exact details like header names and smaller decisions you made.
- Track prompt tokens; check cached_tokens vs prompt_tokens; if cached_tokens = 0, something changed and you now pay full prefill cost.
- Keep junk out of main conversation; reset thread after it outlives usefulness; tool output truncation; subagent isolation for codebase discovery, CI triage, diff checking; compaction; handoff.
- Ask agent after compaction about constraints, edge cases, and files it plans to edit to verify compaction worked.
- Permanent + architecture rules in AGENTS.md; behavioral requirements → unit tests; config in config files.

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 14 — RRF example & start of context degradation**

![[page-14.jpg|700]]

**Page 15 — Context degradation fixes**

![[page-15.jpg|700]]

**Related:** [[05-rag-and-hybrid-search|RAG & Hybrid Search]] · [[07-token-pricing-and-budgeting|Token Pricing & Budgeting]] · [[09-tool-schemas-and-agent-loops|Tool Schemas & Agent Loops]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]
