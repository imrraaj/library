---
title: "Temperature & Sampling"
description: "How LLM decoding actually picks a token: logits, softmax, temperature, top-p, top-k, min-p, repetition penalties, best-of-N, and why temperature 0 still drifts on shared cloud APIs."
tags:
  - ai
  - ai-fundamentals
  - llm
  - sampling
  - temperature
---

# Temperature & Sampling

> [!info] In one line
> A model does not write sentences — at every step it scores every token in its vocabulary, turns those scores into probabilities, and rolls a weighted die. **Temperature** reshapes the odds before the roll; **top-p / top-k / min-p** trim the candidate list; **penalties** discourage repeats. None of these settings makes a wrong fact right.

**Source:** [Temperature and response randomness in LLMs](https://flaviocopes.com/llm-temperature-randomness/) · **Notes:** scan pages 5–8 ([[13-original-handwritten-notes|see scans]])

## 1. The decoding loop

```mermaid
flowchart TD
  A["Tokens so far"] --> B["Model scores every token in the vocab<br/>(raw logits)"]
  B --> C["Apply sampling settings<br/>temperature, top-p/top-k/min-p, penalties"]
  C --> D["Softmax → probabilities that sum to 100%"]
  D --> E["Roll a weighted die (or greedy pick at T=0)"]
  E --> F["Append chosen token"]
  F -->|"repeat until stop token / max tokens"| A
```

- The vocabulary is roughly **200,000 word pieces**.
- The model reads **all tokens so far** at each step and assigns a raw score to each vocabulary token. It does not plan the whole sentence.
- The server converts those scores into percentages adding up to 100% using **softmax** — after applying your sampling settings.
- **Seed** controls the random number generator used when rolling the die. It does not remove non-determinism from shared cloud batching (see §3).

## 2. Temperature

Temperature divides every logit $z_i$ by $T$ before softmax:

$$
\text{scaled logit}_i = \frac{z_i}{T}
\qquad
p_i = \frac{e^{z_i / T}}{\sum_j e^{z_j / T}}
$$

- **$T = 0$** — skip the die roll, always pick the top token (**greedy decoding**).
- **Low $T$ (0.1–0.3)** — sharpens the distribution; the top token almost always wins.
- **$T = 1.0$** — the model's natural distribution.
- **High $T$ (1.5–2.0)** — flattens the gaps; runner-ups and weird tokens start winning.
- **$T \to \infty$** — all tokens get equal probability; picks uniformly at random.
- **$T \approx 1.8\text{–}2$** — the notes' observation: models start breaking down (code/gibberish risk rises sharply).

### Worked example: odds of token A vs token B

If token A's logit is **3.5** higher than token B's, the ratio $p_A / p_B = e^{3.5/T}$:

| Temperature | Odds ratio $e^{3.5/T}$ | Meaning |
|---:|---:|---|
| $T = 1.0$ | $e^{3.5} \approx 33$ | A is ~33× more likely than B |
| $T = 0.2$ | $e^{3.5/0.2} = e^{17.5} \approx 3.98 \times 10^7$ | A is ~40 **million**× more likely |
| $T = 2.0$ | $e^{1.75} \approx 5.75$ | A's lead collapses to ~5.8× |

### Softmax demo with three logits

Take raw logits $[2, 1, 0]$ and apply softmax at three temperatures:

| $T$ | Scaled logits | Probabilities |
|---:|---|---|
| 0.5 | $[4, 2, 0]$ | **86.7%** / 11.7% / 1.6% |
| 1.0 | $[2, 1, 0]$ | **66.5%** / 24.5% / 9.0% |
| 2.0 | $[1, 0.5, 0]$ | **50.6%** / 30.7% / 18.6% |

Higher temperature doesn't add knowledge; it just gives the long tail more chances to win.

### Real measured probabilities

In the source article's live test on `gpt-4.1-mini` where `SQLite` was strongly favored:

| Token | $T=0.2$ | $T=0.7$ | $T=1.0$ | $T=1.5$ | $T=2.0$ |
|---|---:|---:|---:|---:|---:|
| `SQLite` | 100.00% | 99.33% | 96.98% | 90.26% | 82.31% |
| `For` | 0.00% | 0.67% | 2.93% | 8.75% | 14.30% |

And that table only shows the top two words: at $T=1.0$ the other ~199,992 tokens add up to about 0.04%; at $T=2.0$ every junk token rises at once until the pile starts winning rolls. Across a 300-token reply you roll the die 300 times, so small per-step error compounds.

![[temp-sweep-terminal.webp|760]]

*Live 270-call temperature sweep from the source article: JSON extraction stayed 100% while JavaScript code pass rate fell from 100% at T=0 to 60% at T=1.8. Source: [Flavio Copes — Temperature and response randomness](https://flaviocopes.com/llm-temperature-randomness/).*

> [!warning] Temperature never fixes wrong facts
> If the model is inventing fake API flags or ignoring a rule, lowering temperature only gives you the wrong answer more consistently. Fix the prompt, add docs/tools, or switch models.

## 3. Why `temperature: 0` still drifts on cloud APIs

In theory $T=0$ always picks the #1 token. In practice, a shared cloud API packs your request into a **shared GPU batch** with other users' requests, and the batch size changes from call to call. Changing the batch changes the order of 16-bit floating-point additions:

$$
(a+b)+c \ne a+(b+c) \quad \text{in floating point}
$$

That changes partial sums by roughly **0.0001**. When the top two tokens are nearly tied, that nudge flips which token is #1. Once one token differs, every later step sees a different prefix — the rest of the reply branches off.

```mermaid
flowchart TD
  A["Same prompt, T=0, same seed"] --> B["Packed into a shared GPU batch"]
  B --> C["Batch size differs across calls"]
  C --> D["16-bit addition order changes"]
  D --> E["Scores shift by ~0.0001"]
  E --> F{"Are the top two tokens nearly tied?"}
  F -- "No" --> G["Same token wins"]
  F -- "Yes" --> H["Top token flips"]
  H --> I["New prefix → rest of answer changes"]
```

- **Seed** only controls the die roll (which is skipped at $T=0$); batch rounding happens before the roll, so seeds don't help.
- **Longer replies** have more steps where a near-tie can flip, so they are more likely to change. A 12-token headline may look identical while 15 identical code calls produce 4 different functions.
- **`system_fingerprint`** (e.g. `fp_44796f97`) identifies the backend configuration that ran the request. It can change with inference kernels, hardware/routing, or decoding implementation changes — but it does **not** identify which users shared your GPU batch. The same fingerprint can still produce different outputs.
- In a live test, 20 identical calls to `gpt-4.1-mini` with `temperature: 0` and `seed: 42` returned **20/20 unique outputs** with **1 unique fingerprint**; runs agreed for 246 characters and diverged at character 247.

> [!tip] Practical consequence
> On a cloud API, `temperature: 0` is **low-variance mode**, not a pure function. Don't assert exact strings in tests or key caches on raw model output. If you need byte-identical replies for audits or caching, store the response in your own database keyed by a hash of the request.

## 4. Sampling controls

| Control | How it works | Good at | Watch out for |
|---|---|---|---|
| **Temperature** | Divides logits before softmax; sharpens or flattens the whole distribution | Overall creativity vs consistency | High $T$ lets junk tokens leak in; reasoning models may reject/lock it |
| **Top-p** (nucleus) | Sort by probability; keep the smallest set whose cumulative probability reaches $p$; discard the rest and renormalize | Cutting unlikely tail while staying adaptive | Don't tune temperature and top-p at the same time — they fight each other |
| **Top-k** | Keep exactly the top $K$ tokens regardless of probability mass | Simple cap on candidate pool | Keeps junk when the distribution is peaked; $K$ is not adaptive |
| **Min-p** | Keep token $i$ only if $p_i / p_{\text{top}} \ge p_{\min}$ | Relative cutoff that scales with confidence | Needs a sensible $p_{\min}$; notes suggest ~0.05 at $T=1$ |
| **Frequency penalty** | Subtract more each time a token repeats | Breaking repetitive loops | Punishes legitimately repeated syntax like `const`, `}`, `;` in code |
| **Presence penalty** | Subtract a flat amount for tokens already used | Nudging toward new topics and wording | Can push away from terms you actually need again |

### Top-p worked example

Suppose after sorting the next-token distribution is:

| Token | Prob | Cumulative |
|---|---:|---:|
| A | 0.10 | 0.10 |
| B | 0.50 | 0.60 |
| C | 0.20 | 0.80 |
| D | 0.15 | **0.95** |
| E | 0.05 | 1.00 |

With **top-p = 0.90**, tokens A, B, C, and D are kept: D is the token that crosses the 90% threshold, so it stays. E is discarded, and the remaining probabilities are renormalized over 0.95. Conceptually: "throw away everything once cumulative total hits $p$" — the threshold-crossing token is still included.

### Top-k worked example

With **top-k = 40**, exactly 40 tokens stay in the pool no matter what. If token A has 99% and token #40 has 0.0009%, all 40 still get sampled, so the model can drag in a very unlikely token even when A wins almost every roll.

### Min-p

Keep a token only if its probability is at least a fixed fraction of the top token's probability:

$$
\frac{p_i}{p_{\text{top}}} \ge p_{\min}
$$

If $p_{\text{top}} = 0.50$ and $p_{\min} = 0.05$, the cutoff is $0.50 \times 0.05 = 0.025$; only tokens with at least 2.5% probability pass. The notes' starting point: `temperature = 1, min-p = 0.05`.

### Frequency vs presence penalty

- **Frequency penalty** — subtracts **more** every time a token repeats. Great for killing repetitive loops; bad for code, where `const`, brackets, and keywords repeat constantly (it "punishes correct syntax").
- **Presence penalty** — subtracts a **flat** amount from any used token. Nudges the model toward a new topic or wording instead of a new count-based loop-breaker.

## 5. Best-of-N sampling (`pass@k`)

Generate $N$ candidate responses, run a real test/checker on each, and keep the first (or best) that passes.

- Works when you have an automated verifier: unit tests, `tsc --noEmit`, a linter, JSON schema + Zod, or a SQL check.
- **Raising temperature doesn't fix a wrong assumption at $T=0$** — repeating greedy decoding just gives the same broken answer. Best-of-N uses $T \approx 0.6\text{–}0.8$ so attempts differ, and tests pick the winner.
- Cost: output tokens multiply by $N$, so reserve it for hard bugs that fail on attempt one.
- If a single attempt passes with probability $p$, the chance at least one of $N$ passes is:

$$
P(\text{pass@}N) = 1 - (1-p)^N
$$

For $p = 0.35$: 3 attempts give $1 - 0.65^3 = \mathbf{72.5\%}$; 5 attempts give $1 - 0.65^5 = \mathbf{88.4\%}$.

## 6. Reasoning models and temperature

- OpenAI reasoning models reject non-default temperatures (unless reasoning is off); Anthropic's extended thinking locks `temperature` to `1.0`.
- They are trained to think at $T = 1.0$; greedy decoding can loop in long thinking chains ("Wait, let me double check that…"), while $T=1.0$ lets the model backtrack.
- The useful dial on reasoning models is **reasoning effort / thinking budget**, not temperature. Omit `temperature` for those models unless you know the provider allows it.

## 7. Starting defaults

| Task | Start with | Pair with |
|---|---:|---|
| Classification / routing | 0.0 | Structured output enum |
| Data / JSON extraction | 0.0–0.2 | JSON Schema / Zod |
| Single-shot code / SQL | 0.0–0.2 | Linter, typecheck, tests |
| Hard bug fix (best-of-N) | 0.6–0.8 | Automated test suite |
| Docs Q&A over context | 0.2–0.4 | Source snippets / citations |
| Brainstorming / headlines | 0.8–1.0 | Different angles in the prompt |
| Reasoning models | omit param | `reasoning_effort` + tests |

Production rarely needs anything above 1.0 for normal chat models.

---

### From the notes (scan pages 5–8)

- LLM reads all tokens so far, assigns a raw score to every token in the vocab; server turns scores into probabilities with softmax.
- Temperature: how strongly the picker favors top tokens vs runner-ups; $T=0$ → top token (greedy); $T \to \infty$ → all equal; $T \approx 1.8\text{–}2$ breaks down.
- Odds example: logit gap 3.5 → 33× at $T=1$, 40 million× at $T=0.2$.
- `temperature: 0` still varies on cloud APIs: shared GPU batches change batch size → 16-bit rounding shifts scores ~0.0001 → one token flips → rest of answer changes.
- `system_fingerprint` = backend configuration (inference kernel, hardware/routing, decoding implementation) — not shared-batch identity.
- Top-p = sort by probability, keep until cumulative reaches $p$; top-k = keep fixed $K$; min-p = $p_i/p_{\text{top}} \ge p$.
- Frequency penalty punishes repetition harder each time (bad for code); presence penalty is flat (nudges new topic).
- Best-of-N / `pass@k`: keep candidates that pass the response test; changing $T$ from 0.7 to 0 never fixes a wrong answer, it just makes the wrong answer consistent.

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 5 — Temperature & randomness**

![[page-05.jpg|700]]

**Page 6 — Temperature odds, T=0 drift**

![[page-06.jpg|700]]

**Page 7 — Floating point, seed, top-p, top-k**

![[page-07.jpg|700]]

**Page 8 — Min-p, penalties, best-of-N**

![[page-08.jpg|700]]

**Related:** [[01-llm-training-and-fine-tuning|LLM Training & Fine-Tuning]] · [[03-hallucinations-and-sycophancy|Hallucinations & Sycophancy]] · [[04-structured-outputs-and-few-shot|Structured Outputs & Few-Shot]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]
