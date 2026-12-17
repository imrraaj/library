---
title: "Model Parameters, MoE & Distillation"
description: "What parameter counts really mean, dense vs Mixture-of-Experts routing, memory-bandwidth speed math, quantization from FP32 to INT4, Chinchilla vs modern over-training, and how teacher models distil into small students."
tags:
  - ai
  - ai-fundamentals
  - architecture
  - moe
  - quantization
  - distillation
---

# Model Parameters, MoE & Distillation

> [!info] The four ideas in one line
> **Parameters** are the size of the model's dials and set RAM. **Mixture-of-Experts** decides which dials a token uses and sets single-user speed. **Quantization** sets how many bits each dial takes. **Distillation** trains a small student from a bigger teacher. A newer small model often beats an older giant because labs changed *how they train*, not because parameter count stopped mattering.

**Source:** [Model parameters, MoE, and distillation explained](https://flaviocopes.com/model-parameters-distillation/) · **Notes:** scan pages 21–22 ([[13-original-handwritten-notes|see scans]])

## 1. Inside a transformer: where the parameters live

When a model says "8B" or "70B", it means **8 or 70 billion parameters** — the numeric weights adjusted during training. Downloading an 8B model downloads 8 billion dials. That count tells you **how much RAM you need and how fast it will run**, not how smart it is.

```mermaid
flowchart TD
  A["Input tokens"] --> B["Token lookup / embeddings"]
  B --> C["Transformer layer × N"]
  C --> D["Final norm + output table (lm-head)"]
  D --> E["Logits → next token"]

  subgraph C1["One transformer layer"]
    L1["Norm"] --> L2["Attention<br/>W_Q, W_K, W_V, W_O"]
    L2 --> L3["Residual add"]
    L3 --> L4["Norm"] --> L5["Feed-forward<br/>(or MoE experts)"] --> L6["Residual add"]
  end
```

![[transformer-full-architecture.png|650]]

*The original Transformer architecture (encoder left, decoder right). Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Transformer,_full_architecture.png), dvgodoy, CC BY 4.0.*

The notes' rule of thumb:

- **Token lookup** (embedding table) at the start, **output table** (lm-head) at the end.
- Most of the compute and parameters sit in **attention** and **feed-forward** layers, plus tiny normalization vectors.
- **Feed-forward ≈ 70–80%** of the model; in **MoE** designs that share rises to **≈95%**, because the experts live there.
- Attention has four learned projections: $W_Q$, $W_K$, $W_V$, $W_O$. A token forms a **query** (what it's looking for), **key** (what it advertises to later tokens), and **value** (the payload later tokens pull). Chapter 11 goes deeper.
- **Grouped-Query Attention (GQA)**: query heads share a smaller set of KV heads (e.g. 8 KV heads across 32 query heads), saving memory on the KV cache.

## 2. Dense vs Mixture-of-Experts (MoE)

| | Dense model | Mixture-of-Experts (MoE) |
|---|---|---|
| Per token | Every weight runs | Router picks a few experts (top-k); the rest stay idle |
| RAM | Total parameters | Total parameters (any expert may be needed next) |
| Single-user speed | Reads 100% of weights per token | Reads only active experts per token — much faster |
| Big batches | Scales with active weights | Many tokens wake almost all experts, so speed advantage shrinks |
| Risk | No routing errors | Badly trained router can send every token to the same few experts ("collapse"); labs add load-balancing losses |

```mermaid
flowchart LR
  T["Token hidden state"] --> R["Small router"]
  R -- "top-k" --> E1["Expert 1"]
  R -- "top-k" --> E2["Expert 2"]
  R -. "not selected" .-> E3["Other experts<br/>stay idle but remain in RAM"]
  E1 --> S["Weighted sum of expert outputs"]
  E2 --> S
```

**Rule to remember:** **total parameters set RAM; active parameters set single-user speed.**

### Worked memory-bandwidth calculation

Each generated token must stream the active weights from RAM. On a machine with ~**400 GB/s** memory bandwidth:

| Model | Type | Active weights | 4-bit size | Speed ceiling |
|---|---|---:|---:|---:|
| `Qwen2.5-32B` | Dense | 32.76B | 18.0 GB | $400 / 18.0 \approx \mathbf{22.2}$ tok/s |
| `Qwen3-30B-A3B` | MoE (8 of 128 experts) | 3.35B | 16.8 GB total (~1.85 GB active) | $400 / 1.85 \approx \mathbf{216}$ tok/s |

Both models need roughly the same RAM (~17–18 GB at 4-bit), but the MoE model is almost **10× faster** for a single user on a laptop because each token only reads its active experts. The notes capture the dense case exactly: **400 GB/s ÷ 18 GB = 22.2 tokens/s; lower speed because KV cache reads add more memory traffic** (see chapter 11).

## 3. Quantization: how many bits per weight?

Quantization stores each parameter with less precision. A weight like `0.38492` becomes `0.4`, taking far less RAM with a small quality loss.

| Format | Bytes / weight | Purpose (notes + source) |
|---|---:|---|
| **FP32** | 4 | Training master weights; 2× the VRAM of BF16; no accuracy difference on its own |
| **BF16 / FP16** | 2 | Training and inference serving; the standard reference format |
| **FP8** | 1 | Cloud GPUs; nearly lossless; also works in KV caches |
| **INT4 / Q4** | ~0.55 effective | Local laptops/Macs; 4-bit files; fits small models (notes: 1–4B) and shrinks big ones massively |

**Why ~0.55 bytes/weight instead of 0.50?** Formats like GGUF, AWQ, and GPTQ store a tiny scale/minimum per small block of weights and leave some sensitive layers at higher precision. The notes make the same point: per-block scales/minima add overhead (the notes' shorthand: ~0.4 extra bit per weight → ~4.4 bits ≈ 0.55 bytes), and some setups quantize mainly the feed-forward/linear blocks while keeping **embeddings, lm-head, and norms at higher precision**.

### Real model sizes (from the source)

| Format | Llama 3.1 8B | Qwen3-30B-A3B | Llama 3.1 70B | Common use |
|---|---:|---:|---:|---|
| 16-bit (BF16/FP16) | 16.1 GB | 61.1 GB | 141.1 GB | Training, reference serving |
| 8-bit (FP8) | 8.0 GB | 30.5 GB | 70.6 GB | Cloud GPUs, nearly lossless |
| 4-bit (INT4/Q4) | 4.4 GB | 16.8 GB | 38.8 GB | Laptops, local Macs |

> [!warning] Weights are only the floor
> Long prompts add KV-cache memory on top, pushing a 4.4 GB 4-bit 8B model to **~6–8 GB** at real context lengths. And 4-bit barely hurts a 70B model, while a **1–3B model loses coding and JSON accuracy faster**.

## 4. Chinchilla vs modern over-training

- **Chinchilla (2022)** suggested training on about **20 tokens per parameter** to balance training compute and model size. For an 8B model that's roughly **160 billion tokens**.
- Modern labs train small models **far beyond** Chinchilla because training cost is paid once while inference cost is paid millions of times. More training packs more skill into a small, fast, cheap model.

**Worked example from the notes:**

- Llama 3.1 8B was trained on **15 trillion tokens**.
- Tokens per parameter: $15 \times 10^{12} / 8 \times 10^9 = \mathbf{1{,}875}$ tokens per parameter.
- Compared with Chinchilla's 20: $1{,}875 / 20 = 93.75 \approx \mathbf{94\times}$ Chinchilla.

The source adds that Qwen2.5 saw 18 trillion tokens. Over-training is also why a modern 8B model can outperform a two-year-old 70B model.

## 5. Knowledge distillation: teacher → student

**Knowledge distillation** has a big **teacher** model teach a small **student** model. Three ways teams do it:

```mermaid
flowchart TD
  T["Big teacher model"] --> A["1. Full probability distribution<br/>(logit distillation): rank & runner-up odds"]
  T --> B["2. Verified answers:<br/>generate, filter with code/tests/JSON schema"]
  T --> C["3. Step-by-step thinking traces:<br/>chain of thought + answer"]
  A --> S["Small student model<br/>fast, cheap, specialised"]
  B --> S
  C --> S
```

1. **Copy the teacher's full probabilities (logit distillation).** Train the student on the teacher's score for every token — not just the top choice. Knowing that `lock_wait_timeout` is best, `connection_pool_exhausted` is close, and `dns_failure` is absurd teaches the student faster than hard one-hot labels.
2. **Fine-tune on verified teacher answers.** Pull 2,000–50,000 real inputs, generate teacher answers, **filter mistakes with code checks** (JSON schema or unit tests), then train a 4B–8B student on the passing rows. The notes: "train on verified teacher answers."
3. **Copy step-by-step thinking traces.** DeepSeek-R1's 671B teacher produced **800,000 verified thinking traces** used to train 7B–32B students; training on those traces beat training small models from scratch.

> [!warning] Distillation caveats
> - A student copies the teacher's **unfiltered blind spots**.
> - A 4B–8B model still holds less general world knowledge than a 70B model outside its target job.
> - Check API terms before generating training data: most closed APIs (OpenAI, Anthropic, Google) forbid training a competing model on their outputs outside their own hosted fine-tuning. If you want to own the weights, use a permissive open-weight teacher (Apache 2.0 / MIT).

### How the source picks models in practice

1. Start with a big model on 100–300 real inputs; lock the JSON schema and a grading script.
2. Try a small API model next — typically **75–85% cheaper** with zero training/GPU work, and most projects stop there.
3. For local runs, check **active parameters** and **4-bit RAM** (MoE beats dense on single-user speed).
4. Save custom distillation for rare cases: huge volume beats API pricing, privacy blocks cloud APIs, or you need sub-150 ms local speed.

![[params-terminal.webp|760]]

*Live dense-vs-MoE parameter sizes and teacher-vs-student incident-triage benchmark from the source article. Source: [Flavio Copes — Model parameters, MoE, and distillation](https://flaviocopes.com/model-parameters-distillation/).*

---

### From the notes (scan pages 21–22)

- Token lookup at start, output table at end; attention layers, feed-forward layers, tiny normalization vectors.
- Feed-forward ≈ 70–80% (MoE → 95%).
- One score per word; $W_Q, W_K, W_V, W_O$.
- GQA: 8 KV heads across 32 query heads (shared smaller).
- Memory bandwidth: 400 GB/s; 4-bit Qwen2.5-32B = 18 GB → read 18 GB per token → $400/18 = 22.2$ tokens/s; dense reads 100% of weights.
- MoE: expert block + small router → pick top-k experts, run those, leave rest. If not trained correctly, router sends every token to a few experts repeatedly; labs add load balancing.
- FP32 training master weights (2× VRAM of BF16, no accuracy difference); BF16/FP16 training and reference serving; FP8 cloud GPU nearly lossless; INT4/Q4 ~0.55 bytes/weight; fits small 1–4B models; some setups keep embeddings/lm-head/norms high precision.
- Chinchilla: 20 tokens per param. Labs train small models far beyond — Llama 8B on 15T tokens ≈ 94× Chinchilla.
- Knowledge distillation: copy teacher probabilities (logit distillation); train on verified teacher answers; train on thinking traces (DeepSeek-R1 chain of thought).

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 21 — Transformer, MoE & memory bandwidth**

![[page-21.jpg|700]]

**Page 22 — Quantization, Chinchilla, distillation**

![[page-22.jpg|700]]

**Related:** [[01-llm-training-and-fine-tuning|LLM Training & Fine-Tuning]] · [[07-token-pricing-and-budgeting|Token Pricing & Budgeting]] · [[11-kv-cache-and-inference-memory|KV Cache & Inference Memory]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]
