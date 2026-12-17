---
title: "KV Cache & Inference Memory"
description: "How LLM inference actually uses memory: prefill vs decode, Q/K/V and causal attention, the KV-cache formula with worked numbers, MHA/MQA/GQA/MLA, KV quantization, and why RAM caps concurrent users."
tags:
  - ai
  - ai-fundamentals
  - inference
  - kv-cache
  - memory
---

# KV Cache & Inference Memory

> [!info] In one line
> The **KV cache** stores the Key and Value vectors for every token so the model doesn't re-read the whole chat on every new word. **Prefill** reads the prompt in parallel and fills the cache; **decode** writes one token at a time and must stream the model weights **plus the entire KV cache** from RAM. That's why long chats eat memory, why generated tokens are slower/cheaper to control, and why server RAM caps how many users fit on a GPU.

**Source:** [LLM KV cache explained: prefill, decode, RAM, and prompt caching](https://flaviocopes.com/llm-kv-cache/) · **Notes:** scan pages 23–25 ([[13-original-handwritten-notes|see scans]])

## 1. What the KV cache is and why it exists

A language model predicts one token at a time, appends it to the conversation, and loops again. To pick a good next word it has to look back at everything said so far. Without a cache, generating 500 tokens after a 1,000-token prompt would re-read the whole conversation 500 times.

The KV cache fixes this by keeping the model's "reading notes" in memory. For every token, each layer saves two vectors:

- **Key ($K$)** — a sticky tab marking what this token is about, so later tokens can find it.
- **Value ($V$)** — the actual information later tokens pull from it.
- **Query ($Q$)** — what the current token is looking for. Every new token makes a Query, uses it **once** to scan past Keys and Values, and **throws it away**. That's why it's a KV cache, not a QKV cache.

Tokens only look **backward** (causal masking). So once a token is computed, its Key and Value **never change** as long as the earlier text doesn't change. Instead of recomputing the whole chat on every new word, each decode step only computes K/V for **one new token** and reads the rest from RAM.

> [!note] The notes' bridge
> `q_i = x_i W_Q` — what this token is looking for.
> `k_i = x_i W_K` — key: what this token advertises to later tokens.
> `v_i = x_i W_V` — payload later tokens pull.
> Token at $t$ compares $q_t$ against every key from $1 \to t$, converts the scores to percentages, and blends values $v_1 \dots v_t$ using those percentages.

## 2. Prefill vs decode: waiting vs typing speed

Every LLM call has two very different halves:

```mermaid
flowchart TD
  A["Your whole prompt"] --> B["Prefill: read all prompt tokens at once<br/>compute-heavy, parallel"]
  B --> C["Write K/V notes for prompt tokens<br/>into the KV cache"]
  C --> D["Emit token 1<br/>sets time to first token (TTFT)"]
  D --> E["Decode: generate one new token at a time<br/>memory-heavy"]
  E --> F["Read model weights + entire KV cache from RAM"]
  F --> G["Append 1 new K/V slot, emit next token"]
  G -->|"repeat until done"| E
```

| Stage | What happens | Bottleneck | What you feel | KV-cache work |
|---|---|---|---|---|
| **Prefill** | Reads your whole prompt at once | Raw compute | Pause before word 1 (**TTFT**) | Writes notes for all prompt tokens |
| **Decode** | Writes one token at a time | Memory speed (bandwidth) | Words per second | Reads all past notes, appends 1 slot |

- During **prefill**, GPUs and Apple Silicon run compute cores near 100%. Doubling an uncached prompt more than doubles the initial pause.
- During **decode**, compute finishes in microseconds and spends the rest of the time waiting on memory bandwidth. Every single token has to stream the whole KV cache. That's why local models feel snappy at the start of a chat and sluggish after pasting a large codebase.
- **API prompt caching** is just the provider keeping your prefix's KV cache warm between calls so it can skip prefill. That's why caching is prefix-only, chunked, and expires in minutes — see [[07-token-pricing-and-budgeting|Token Pricing & Budgeting]].

### Worked decode-speed example (Llama 3.1 8B, 4-bit weights)

The source's Apple M4 Max test: ~4.4 GB of weights, 16-bit KV cache.

| Context length | KV cache | Each word reads | Rough speed ceiling |
|---:|---:|---:|---:|
| 1K | ~0.13 GB | ~4.5 GB | up to ~120 tok/s |
| 32K | **4.29 GB** (same size as the model) | ~8.7 GB | ~63 tok/s |
| 128K | **17.18 GB** | ~21.6 GB | ~25 tok/s |

The notes' headline numbers: **16-bit KV cache: 1K → 0.13 GB; 32K → 4.29 GB (same size as the model); 128K → 17.18 GB (4×)**. Compressing the weights to 4-bit does **not** compress the KV cache; most runners keep it in 16-bit by default.

## 3. The attention computation

For each token $i$:

$$
q_i = x_i W_Q, \qquad k_i = x_i W_K, \qquad v_i = x_i W_V
$$

For the token at position $t$, attention compares its query against every key up to $t$:

$$
\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{Q K^\top}{\sqrt{d_k}}\right) V
$$

- Scores for future tokens are masked out — a token can only look backward.
- The softmax turns scores into percentages that sum to 100%.
- The output is a weighted blend of every past token's Value vector using those percentages.
- In a full Transformer layer, the result goes through the output projection $W_O$, residual adds, normalization, and the feed-forward block (see [[10-model-parameters-moe-and-distillation|Model Parameters, MoE & Distillation]]).

![[transformer-attention-block.png|260]]

*Scaled dot-product attention: MatMul → Scale → Mask → Softmax → MatMul with Values. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Transformer,_attention_block_diagram.png), dvgodoy, CC BY 4.0.*

## 4. The KV-cache size formula

$$
\text{KV bytes} =
\underbrace{2}_{K + V}
\times n_{\text{layers}}
\times n_{\text{kv heads}}
\times d_{\text{head}}
\times b_{\text{bytes per element}}
\times L_{\text{seq}}
\times B_{\text{batch}}
$$

| Term | Meaning (from the notes) |
|---|---|
| $2$ | One cache for **K** + one for **V** |
| $n_{\text{layers}}$ | Every layer keeps its own cache |
| $n_{\text{kv heads}}$ | Number of Key/Value heads (not query heads) |
| $d_{\text{head}}$ | Size of one head — **128** is typical |
| $b_{\text{bytes per element}}$ | Quantization level: **2** for FP16/BF16 (16-bit), **1** for FP8/8-bit |
| $L_{\text{seq}}$ | Context length / sequence length |
| $B_{\text{batch}}$ | Batch size — active chats on a server |

> [!note] Why Q isn't counted
> Every token $t$ needs its own fresh $q_t$ once and never needs the previous tokens' Queries again. Dropping Q from the cache saves one third of the memory for free.

### Worked example 1 — Llama 3.1 8B (GQA, 16-bit)

Llama 3.1 8B has 32 layers, 8 KV heads, head dim 128, and 16-bit cache (2 bytes):

$$
2 \times 32 \times 8 \times 128 \times 2
= 131{,}072 \text{ bytes/token}
= \mathbf{128\ KiB/token}
$$

| Context | Calculation | KV cache |
|---:|---|---:|
| 4K (4,096) | 128 KiB × 4,096 | 512 MiB = **0.54 GB** |
| 32K (32,768) | 128 KiB × 32,768 | 4 GiB = **4.29 GB** |
| 128K (131,072) | 128 KiB × 131,072 | 16 GiB = **17.18 GB** |

This matches the notes and source table exactly.

### Worked example 2 — Llama 3.1 70B (GQA vs old MHA)

- **Old 70B (MHA, 64 KV heads):** 80 layers, head dim 128, 16-bit → $2 \times 80 \times 64 \times 128 \times 2 = 2{,}621{,}440$ bytes = **2,560 KB/token**.
- **Llama 3.1 70B (GQA, 8 KV heads):** $2 \times 80 \times 8 \times 128 \times 2 = 327{,}680$ bytes = **320 KB/token** — **8× smaller**, "almost no quality loss."
- At 32K context: 2,560 KB × 32,768 = 80 GiB = **85.90 GB** (old MHA) vs 320 KB × 32,768 = 10 GiB = **10.74 GB** (GQA).
- **Each user needs their own KV cache:** 16 users × 10.74 GB = **≈171.8 GB** at 32K on the 70B GQA model. That's the notes' "16 users @ 32K = 171 GB". **KV-cache RAM caps the number of concurrent users.**
- Split the cache evenly across multiple GPUs when a model spans several GPUs.

![[kv-cache-terminal.webp|760]]

*Live benchmark from the source article: KV cache sizes for six model setups and five real OpenAI prompt-caching calls. Source: [Flavio Copes — LLM KV cache explained](https://flaviocopes.com/llm-kv-cache/).*

### KV sizes across real setups

| Model setup | Per token | 4K context | 32K context | 128K context |
|---|---:|---:|---:|---:|
| Llama-2-70B (old full-head MHA) | 2,560 KB | 10.74 GB | 85.90 GB | 343.60 GB |
| Llama-3.1-70B (GQA) | 320 KB | 1.34 GB | 10.74 GB | 42.95 GB |
| Llama-3.1-70B (GQA + 8-bit KV) | 160 KB | 0.67 GB | 5.37 GB | 21.47 GB |
| Qwen2.5-32B (GQA) | 256 KB | 1.07 GB | 8.59 GB | 34.36 GB |
| Llama-3.1-8B (GQA) | 128 KB | 0.54 GB | 4.29 GB | 17.18 GB |
| DeepSeek-V3 (compressed latent KV / MLA) | 68.6 KB | 0.29 GB | 2.30 GB | 9.21 GB |

### What a 4-bit 8B model actually loads

The notes: **8B → 4-bit ≈ 4 GB + 0.46 GB = 4.46 GB**, where the extra ~0.46 GB is the initial lookup table kept at full precision. The source's 4-bit Llama 3.1 8B sits at **4.4 GB**. And that's before any KV cache: at 32K context you add another **4.29 GB**, at 128K another **17.18 GB**.

## 5. Attention variants that shrink the KV cache

![[deepseek-kv-cache-comparison.svg|760]]

*How Queries share Keys and Values across Multi-Head Attention, Grouped-Query Attention, Multi-Query Attention, and Multi-Head Latent Attention. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DeepSeek_KV_cache_comparison_between_MHA,_GQA,_MQA,_MLA.svg), DeepSeek, MIT.*

| Variant | How KV is stored | Cache |
|---|---|---|
| **MHA** (Multi-Head Attention) | Every query head has its own K and V | Largest; "64 layers ⇒ 64 KV caches" (one per layer) |
| **MQA** (Multi-Query Attention) | One shared Key and Value across all query heads | Tiny KV, but can cost quality |
| **GQA** (Grouped-Query Attention) | Query heads are split into groups; each group shares one KV pair — the modern default | Notes: split query heads → **8 KV pairs**; Llama 3.1 has **64 query heads → 8 groups of 8** |
| **MLA** (Multi-Head Latent Attention) | Compress K/V into a single **latent vector** per token instead of storing full K/V per head | DeepSeek's approach; much smaller cache |

### MLA and RoPE (DeepSeek)

- Instead of full K/V per head, MLA stores a **single 512-number latent vector** per token per layer.
- Positional information uses **RoPE** (Rotary Position Embeddings): a separate **64-number** positional key part.
- Total cached per layer per token: $512 + 64 = \mathbf{576}$ numbers.
- With 61 layers at 16-bit: $61 \times 576 \times 2 = 70{,}272$ bytes ≈ **68.6 KiB/token** — the source table's 68.6 KB. At 32K context that's only **2.30 GB**.

![[deepseek-moe-mla.svg|600]]

*DeepSeek-V2's MoE and MLA architecture: latent KV plus decoupled RoPE keys are what get cached during inference. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DeepSeek_MoE_and_MLA_(DeepSeek-V2).svg), DeepSeek, MIT.*

## 6. Quantizing the KV cache

- Default cache precision is **16-bit** (BF16/FP16) — 2 bytes per number.
- **8-bit / FP8 KV cache** halves memory with almost no quality drop: Llama 3.1 70B GQA drops from 320 KB → **160 KB/token**, so 32K context drops from 10.74 GB → **5.37 GB**.
- The notes: **FP8 works in the KV cache; INT4 breaks** — outliers in the key vectors blow up and produce **attention sinks**. Prefer 8-bit KV cache before shrinking model weights below 4-bit.
- Quantizing the KV cache also reduces the bytes streamed per decode step, speeding up generation.

> [!tip] Practical local setup
> On a Mac, cap daily coding context at 8K–16K tokens for speed. If you need 32K–64K, turn on an **8-bit KV cache (`q8_0`)** before dropping model weights below 4-bit. Use the context window fit checker / KV formula to estimate whether weights + KV cache fit in RAM.

---

### From the notes (scan pages 23–25)

- 16-bit KV cache: 1K → 0.13 GB; 32K → 4.29 GB (same size as model); 128K → 17.18 GB (4×). Every single token has to stream the whole KV cache.
- Each user needs their own KV cache: 16 users @ 32K = 171 GB; KV-cache RAM caps the number of users.
- Formula: $KV_{bytes} = 2 \times n_{layers} \times n_{kvHeads} \times H_{dim} \times bytes\_per\_elem \times seq_{len} \times batch\_size$; $2 = K+V$; $H_{dim}$ usually 128; bytes = quantization level; seq_len = context window; batch size = active chats.
- MHA: every query head had own key-value; 64 layers → 64 KV per token/layer. MQA: one key, one value across all heads. GQA: default; split query heads into 8 KV pairs; Llama 3.1: 64 query heads → 8 groups of 8.
- Split evenly across multiple GPUs. 8× GQA → 70B model 2560 KB/token → 320 KB/token, almost no quality loss.
- FP8 works in KV cache; INT4 breaks → outliers in keys → attention sinks.
- MLA: multi-head latent attention; instead of KV, a single 512-number vector; RoPE positional part 64 numbers → $512+64=576$ numbers per layer per token.
- 8B → 4-bit ≈ 4 GB + 0.46 GB = 4.46 GB (initial lookup table in full precision).
- Prefill → burn GPU, wait time; decode → fetch whole model + cache, memory bottleneck.

**Related:** [[10-model-parameters-moe-and-distillation|Model Parameters, MoE & Distillation]] · [[07-token-pricing-and-budgeting|Token Pricing & Budgeting]] · [[02-temperature-and-sampling|Temperature & Sampling]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 23 — 4-bit lookup table + KV cache basics**

![[page-23.jpg|700]]

**Page 24 — KV cache sizes & formula**

![[page-24.jpg|700]]

**Page 25 — 8× GQA, FP8/INT4, MLA & RoPE**

![[page-25.jpg|700]]
