---
title: "LLM Training & Fine-Tuning"
description: "How a base model becomes an assistant through pre-training, mid-training, SFT, RLHF, DPO, and GRPO — plus full fine-tuning memory math, LoRA, QLoRA, data hygiene, and when fine-tuning is actually worth it."
tags:
  - ai
  - ai-fundamentals
  - llm
  - training
  - fine-tuning
---

# LLM Training & Fine-Tuning

> [!info] In one line
> Pre-training teaches a model to predict the next token; mid-training stretches its context and sharpens code/math; post-training shapes it into an assistant. When you need a custom behavior, reach for **prompting → RAG → LoRA/QLoRA → full fine-tuning**, in that order.

**Source:** [How LLM training and fine-tuning work](https://flaviocopes.com/llm-training-fine-tuning/) · **Notes:** scan pages 1–4 ([[13-original-handwritten-notes|see scans]])

## 1. The three-stage training pipeline

A raw base model is an autocomplete engine, not an assistant. It continues your prompt in whatever format looks most likely from web text — often turning a request into a numbered homework list instead of answering it. The stages after random initialization fix that.

```mermaid
flowchart TD
  A["Random weights"] --> B["1. Pre-training<br/>trillions of tokens<br/>next-token prediction"]
  B --> C["Base model<br/>'autocomplete only'"]
  C --> D["2. Mid-training<br/>long context + clean code, math, reasoning"]
  D --> E["3. Post-training<br/>SFT + feedback + verifiable rewards"]
  E --> F["Assistant model"]
  F -. "optional, cheap" .-> G["Your LoRA / QLoRA adapter"]
```

| Stage | What the model reads | What it teaches | Typical scale |
|---|---|---|---|
| **Pre-training** | Trillions of web, book, and code tokens | Language, facts, coding basics | Thousands of GPUs for weeks/months |
| **Mid-training** | Long repos, books, clean code and math | 128K+ context and sharper reasoning | ~5–15% of pre-training cost |
| **Post-training (SFT)** | 10K–2M example chats | Turn-taking, tool calls, formatting | Hours to days |
| **Post-training (RL)** | Human picks and automated tests | Tone, safety, self-checking | Days to weeks |

### Pre-training — raw data and next-token prediction

- Starts with **random weights**. At every token the model guesses what comes next, checks the real next token, and nudges its weights slightly to guess better next time.
- Because the next token is already in the text, nobody has to label it. Repeated across trillions of tokens, next-token prediction forces the model to learn grammar, code structure, logic, and facts.
- **Months** of GPU time and **broad knowledge**. Clean data beats raw volume: strip cookie banners, SEO junk, duplicate pages, and personal details, then boost clean code, math, and technical docs.
- Output: a **base model** that knows a lot but does not know how to take turns, stop, refuse, or return clean JSON.

### Mid-training — long context and sharper skills

- Pre-training uses short chunks (4K or 8K tokens) because long documents would burn far more GPU memory.
- Once the base model is smart, mid-training stretches the context window to **128K or 1M tokens** using long files: full codebases, books, technical papers.
- Weight updates slow down, and training shifts from broad web pages to the cleanest verified code, math, and reasoning examples.
- Cost: roughly **5–15% of pre-training** (the notes' shorthand: "5–15% pre-training cost").

### Post-training — turning the model into an assistant

**1. Supervised Fine-Tuning (SFT).** Training switches from raw articles to real chat transcripts with roles (`system`, `user`, `assistant`). The model reads the whole conversation, but **only the assistant's response is scored**. With 10K–2M good conversations it learns turn-taking, Markdown, JSON tool calls, and when to stop.

**2. Preference and reward training.** The mountain of acronyms in the notes is easier to read as three related tools:

| Method | What happens | What it teaches |
|---|---|---|
| **RLHF** (Reinforcement Learning from Human Feedback) | Model writes multiple replies; humans pick the winner. Updates the weights based on those picks. | Tone, helpfulness, safety limits (pushed too hard, this can also create flattery/sycophancy) |
| **DPO** (Direct Preference Optimization) | Works from **chosen / rejected pairs** directly; can be done in hours. | The same preference signal without a separate full RL loop |
| **GRPO** (Group Relative Policy Optimization) | Model makes **8–16 attempts** at a verifiable problem; a grader checks the answers; attempts are ranked by the group average. Winning attempts are reinforced, failing attempts pushed down. | Step-by-step reasoning, code, and math |

- **Verifiable rewards** matter for code and math: real unit tests and compilers grade the attempts instead of humans comparing prose.
- With GRPO, the notes describe the model learning to work step by step and backtrack when an approach breaks.

## 2. Full fine-tuning and memory math

**Fine-tuning** starts from an already-trained model and updates it for a specific task, style, or label set. The main choice is **how many weights you update**.

**Full fine-tuning** updates every weight. For a 7B model, the weights alone are not the problem — training state is.

| Component | Precision | Bytes per parameter | 7B model |
|---|---|---|---|
| Weights | BF16 | 2 | ≈14 GB (notes: 14.6 GB) |
| Master weight copy | FP32 | 4 | 28 GB |
| AdamW optimizer states (`m`, `v`) | FP32 × 2 | 8 | 56 GB |
| Gradients | BF16–FP32 | 2–4 | 14–28 GB |
| **Starting total** | | | **≈112–126 GB** |

The notes' breakdown is 14.6 GB + 28 GB + 56 GB = 98.6 GB before gradients and activations. Add gradients and you land at the source article's **112–126 GB just to start**, not counting text batches, KV cache, and activations.

- Every custom full fine-tune also leaves you with another ~14 GB model copy to store and serve.
- Training memory grows with batch size and sequence length; this is why product teams rarely start here.

## 3. LoRA — freeze the base, train a tiny adapter

**LoRA (Low-Rank Adaptation)** leaves the original weights untouched and freezes them completely. Next to a frozen layer $W_0$, it adds two small trainable matrices $A$ and $B$:

$$
h = xW_0 + \frac{\alpha}{r}\,xAB
$$

- $W_0$ is frozen — no gradients and no optimizer state for the base model.
- $A$ has shape $d \times r$ (the down-projection) and $B$ has shape $r \times d$ (the up-projection).
- **Rank $r$** (notes: 4, 8, 16, 32; the source also mentions 64 for larger style shifts) controls how much the adapter can learn — the size of the "sticky-note pad".
- **$\alpha / r$** controls how strongly the adapter nudges the weights. The notes phrase it as: $r$ = how much it can learn; $\alpha / r$ = how hard it nudges.
- Simple labels or formatting often work at $r=8$ or $r=16$; a big style shift or new language likes $r=32$ or $r=64$.

### How small is it? (worked calculation)

Take a single square $4096 \times 4096$ transformer layer:

- Full layer: $4096 \times 4096 = 16{,}777{,}216$ weights (≈16.8M).
- Rank-16 LoRA: $4096 \times 16 \times 2 = 131{,}072$ weights.
- Fraction of the layer: $131{,}072 / 16{,}777{,}216 = 0.0078125 = \mathbf{0.78\%}$.

That matches the note: **4096 × 4096 layer ⇒ 16M weights, rank-16 LoRA ⇒ 131,072 weights ⇒ 0.78%**.

![[lora-low-rank.gif|600]]

*Low-rank approximation, the core trick behind LoRA: a 100×100 target is represented as $A \times B$ with rank 8 — 1,600 trainable values instead of 10,000. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Low-rank_matrix_approximation_illustrating_LoRA.gif), Matejkoncal, CC BY-SA 4.0.*

> [!tip] Serving LoRA adapters
> At inference you can **merge** $A B$ back into $W_0$ for zero extra latency, or keep **one frozen base model** in memory and swap megabyte-sized adapters per customer/task. The notes: "Zero speed penalty if serving multiple customers; $W_0$ can be shared by all."

### Real benchmark: LoRA vs full fine-tuning vs prompting

The source article classified 160 real commit messages into four buckets, training on 120 and testing on 40:

| Method | Trainable weights | % of full | File size | Test accuracy |
|---|---|---:|---:|---:|
| Full fine-tune | 394,500 | 100% | 770.5 KB | **82.5%** |
| LoRA $r=8$ | 15,364 | 3.89% | 30 KB | 72.5% |
| LoRA $r=16$ | 29,700 | 7.53% | 58 KB | **82.5%** |
| `gpt-4.1-mini` 0-shot | 0 | 0% | 0 KB | 45.0% |
| `gpt-4.1-mini` 8-shot | 0 | 0% | 0 KB | 55.0% |

At $r=16$, LoRA matched full fine-tuning's 82.5% while training **92.5% fewer weights** (29,700 vs 394,500), shrinking the artifact from 770.5 KB to 58 KB. The 8-shot prompt stalled at 55% because the labels followed *private repo habits* that examples alone could not convey.

![[lora-training-run.webp|760]]

*Live benchmark from the source article: full fine-tune vs LoRA ranks vs prompting on 160 repository commits. Source: [Flavio Copes — LLM training and fine-tuning](https://flaviocopes.com/llm-training-fine-tuning/).*

## 4. QLoRA — 4-bit base, 16-bit adapter

**QLoRA** compresses the frozen base model to **4-bit NF4 (NormalFloat)** while keeping the small LoRA adapter in 16-bit precision.

- **NF4** is a 4-bit floating-point format designed for weights that are approximately normally distributed around zero.
- It stores per-block **scales and minima**. The notes' shorthand: about **0.4 extra bit per weight** for that metadata — so roughly ~4.4 bits/weight (~0.55 bytes/weight) effective instead of a pure 4 bits. (Chapter 10 repeats the common 0.55 bytes/weight figure for 4-bit files.)
- During each training step, one layer is **unpacked to 16-bit**, used for the forward/backward math, and then thrown away.
- The base stays frozen, so you avoid full-precision master weights, gradients, and AdamW states for the base.

**Memory headline:** a 7B model at BF16 takes ~14.6 GB; 4-bit NF4 drops weights to roughly **4–5 GB**, fitting a 7B QLoRA run in **6–8 GB VRAM** (notes: "7B ⇒ 4.86 GB VRAM"). The source notes that QLoRA fits a 70B model onto a single 48 GB workstation card with nearly the same accuracy as 16-bit LoRA.

> [!note] From the notes
> - Base model still needed: 7B BF16 = ~14.6 GB; 4-bit NF4 fits in 6–8 GB VRAM.
> - One layer unpacks to 16-bit, compute runs, then it is discarded.
> - Local test: rank-16 LoRA reached **the same accuracy as full training**.

## 5. Data hygiene and evaluation traps

The notes list the failures that make a fine-tune look better than it is:

- **Duplicates → accuracy shoots up for the wrong reason.** Duplicate rows across train/test are leakage. Remove duplicates.
- **Leakage hides in metadata:** timestamps, footers, file names, commit prefixes, ticket IDs. Inspect 20 random rows by hand and ask: *could the label be guessed from a stray clue?*
- **Class imbalance fools accuracy.** In an **80% normal / 20% urgent** log split, a model that always predicts "normal" gets **80% accuracy** while missing 100% of urgent logs — useless. Track per-class precision/recall and a confusion matrix.
- **Fine-tuning loss (catastrophic forgetting):** the model forgets general skills it had, like writing Markdown, when trained on too little or too narrow data. Check general capabilities after training.
- **Few hundred examples → overfit.** Hold out a real test set, stop early when test error rises, and don't train on test rows.
- **Dirty datasets contain test cases.** Deduplicate and clean *before* splitting.
- **Old facts get stuck in the weights.** Fine-tune on v1 API docs and ship v2, and the weights keep pulling old names back. You have to retrain again — that's what RAG is for.
- **Never bake changing docs into weights.** Fine-tune *how* to answer; pass fresh facts at runtime.

> [!tip] The three habits before you train
> 1. **Clean data beats huge data.** A hundred clean deduplicated examples beat ten thousand messy logs.
> 2. **Protect a test split and stop early.** Test error creeping up means memorization.
> 3. **Never bake changing docs into weights.** Fine-tune stable behavior, retrieve volatile facts.

## 6. Prompting vs RAG vs fine-tuning

The notes: **"Prompting a strong API model — tweaking a prompt takes 30 seconds; when a new model drops you just swap it in."** Only move down the ladder when a real constraint (cost, volume, private rules) proves prompting isn't enough.

```mermaid
flowchart TD
  A["Need an AI behavior"] --> B["Start: strong API model + tight prompt"]
  B --> C{"Do facts or user data change?"}
  C -- "Yes" --> D["RAG + prompting<br/>re-index on change"]
  C -- "No" --> E{"Stable private rules, style, or high volume?"}
  E -- "No" --> B
  E -- "Yes" --> F["LoRA / QLoRA fine-tune"]
  F --> G["Keep a real eval set; swap the model when a better one ships"]
```

| Approach | Setup effort | Updating facts | High-volume cost | Best fit |
|---|---|---|---|---|
| **Prompting** | Minutes | Instant | Medium–high | Prototypes, general tasks, low volume |
| **RAG + prompting** | Hours–days | Instant (re-index) | Medium | Changing docs, user data, cited answers |
| **LoRA / QLoRA** | Days | Slow (retrain) | Very low | High-volume private sorting, strict formats, local models |
| **Full fine-tuning** | Days–weeks | Very slow | Low per token, high ops | New languages, AI labs |

**Rule of thumb:** use **RAG for changing facts**, and **fine-tuning for stable behavior**. Skip fine-tuning when docs change constantly, the tool only costs a few dollars a month on an API, the rules change weekly, or there is no real test set.

---

### From the notes (scan pages 1–4)

- Pre-training → raw data, next-token prediction, months, broad knowledge.
- Mid-training → next-token with long context, crisp code/math, 5–15% of pre-training cost.
- Post-training → model becomes an assistant: SFT, then RLHF (human picks), DPO (chosen/rejected pairs in hours), GRPO (verifiable rewards, grading, 8–16 attempts, group ranking, step-by-step reasoning → better code and math).
- Full fine-tune 7B: BF16 14.6 GB, FP32 master 28 GB, AdamW 56 GB, plus gradients/KV cache.
- LoRA: freeze $W_0$, train $A$ (width $r$) and $B$ (height $r$); $r$ controls capacity, $\alpha/r$ controls nudge; 0.78% of a 4096×4096 layer at rank 16.
- QLoRA: NF4 4-bit base, unpack a layer to 16-bit, compute, discard; 6–8 GB VRAM; near 16-bit LoRA accuracy.
- Data: duplicates, timestamp/footer/file-name leakage, imbalance trap (80/20), forgetting, overfitting, stale facts.
- Fine-tune only when prompting is insufficient due to cost, high volume, or private rules.

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 1 — Training stages**

![[page-01.jpg|700]]

**Page 2 — Full fine-tune memory & LoRA**

![[page-02.jpg|700]]

**Page 3 — LoRA rank & QLoRA**

![[page-03.jpg|700]]

**Page 4 — Data hygiene & when to fine-tune**

![[page-04.jpg|700]]

**Related:** [[02-temperature-and-sampling|Temperature & Sampling]] · [[05-rag-and-hybrid-search|RAG & Hybrid Search]] · [[10-model-parameters-moe-and-distillation|Model Parameters, MoE & Distillation]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]
