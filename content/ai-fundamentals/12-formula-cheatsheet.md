---
title: "Formula Cheat Sheet"
description: "Every formula, rule of thumb, and worked number from the AI Fundamentals notes in one place — training memory, LoRA, temperature, RAG math, KV cache, pricing, and agent-loop guardrails."
tags:
  - ai
  - ai-fundamentals
  - cheatsheet
  - formulas
---

# Formula Cheat Sheet

> [!info] How to use this page
> A one-stop revision sheet for the whole vault. Each block links back to the chapter with the full explanation and the original [handwritten scans](13-original-handwritten-notes.md).

## Training & fine-tuning

| Idea | Formula / number | Chapter |
|---|---|---|
| Pre-training → mid-training → post-training (SFT → RLHF / DPO / GRPO) | Mid-training ≈ 5–15% of pre-training cost | [[01-llm-training-and-fine-tuning\|Ch. 1]] |
| Full fine-tune 7B memory | BF16 weights 14–14.6 GB + FP32 master 28 GB + AdamW (m,v) 56 GB + gradients 14–28 GB = **112–126 GB** | [[01-llm-training-and-fine-tuning\|Ch. 1]] |
| LoRA layer | $h = xW_0 + \frac{\alpha}{r} xAB$; $A$ is $d \times r$, $B$ is $r \times d$ | [[01-llm-training-and-fine-tuning\|Ch. 1]] |
| LoRA size for 4096×4096, rank 16 | $4096 \times 16 \times 2 = 131{,}072$ weights = **0.78125%** of 16,777,216 | [[01-llm-training-and-fine-tuning\|Ch. 1]] |
| QLoRA | 4-bit NF4 base + 16-bit adapter; ~0.55 bytes/weight effective; 7B fits **6–8 GB VRAM**; unpack one layer at a time | [[01-llm-training-and-fine-tuning\|Ch. 1]] |
| Imbalance trap | 80% normal / 20% urgent; always-normal model = 80% accuracy, 0% urgent recall | [[01-llm-training-and-fine-tuning\|Ch. 1]] |
| When to fine-tune | Prompt → RAG for changing facts → LoRA for stable behavior/high volume/private rules | [[01-llm-training-and-fine-tuning\|Ch. 1]] |

## Decoding & temperature

| Idea | Formula / number | Chapter |
|---|---|---|
| Softmax | $p_i = \dfrac{e^{z_i/T}}{\sum_j e^{z_j/T}}$ | [[02-temperature-and-sampling\|Ch. 2]] |
| Odds ratio between two tokens with logit gap $\Delta$ | $p_A/p_B = e^{\Delta/T}$; for $\Delta=3.5$: T=1 → **33×**, T=0.2 → **~40 million×**, T=2 → **5.75×** | [[02-temperature-and-sampling\|Ch. 2]] |
| 3-logit demo $[2,1,0]$ | T=0.5: 86.7/11.7/1.6%; T=1: 66.5/24.5/9.0%; T=2: 50.6/30.7/18.6% | [[02-temperature-and-sampling\|Ch. 2]] |
| Top-p | Keep smallest set with cumulative probability ≥ $p$; include the crossing token; renormalize | [[02-temperature-and-sampling\|Ch. 2]] |
| Top-k | Keep exactly top $K$ tokens regardless of mass | [[02-temperature-and-sampling\|Ch. 2]] |
| Min-p | Keep token $i$ if $p_i / p_{\text{top}} \ge p_{\min}$ | [[02-temperature-and-sampling\|Ch. 2]] |
| Best-of-N / pass@k | $P(\text{pass@}N) = 1-(1-p)^N$; $p=0.35$: N=3 → **72.5%**, N=5 → **88.4%** | [[02-temperature-and-sampling\|Ch. 2]] |
| Cloud T=0 drift | Shared batch size changes 16-bit addition order → score shift ≈0.0001 → near-tied token flips | [[02-temperature-and-sampling\|Ch. 2]] |
| Defaults | classification 0.0 · extraction 0–0.2 · code 0–0.2 · hard bugs best-of-N 0.6–0.8 · docs 0.2–0.4 · creative 0.8–1.0 · reasoning models omit | [[02-temperature-and-sampling\|Ch. 2]] |

## Structured outputs

| Idea | Rule | Chapter |
|---|---|---|
| Shape vs judgment | Strict JSON Schema fixes shape; rules + rationale-first + edge cases fix judgment | [[04-structured-outputs-and-few-shot\|Ch. 4]] |
| Strict mode requirements | `additionalProperties: false` on every object; **every** property in `required`; optional fields use `["string", "null"]` | [[04-structured-outputs-and-few-shot\|Ch. 4]] |
| Reasoning before label | Put `rationale` field first | [[04-structured-outputs-and-few-shot\|Ch. 4]] |
| Few-shot | 3–5 borderline examples; 100–500 labeled edge cases for evaluation | [[04-structured-outputs-and-few-shot\|Ch. 4]] |
| Runtime order | status → refusal → `finish_reason`/empty → `JSON.parse` → schema validate → app checks | [[04-structured-outputs-and-few-shot\|Ch. 4]] |
| Benchmark | Strict + rationale + 4-shot: 100% exact, 38 output tokens vs 60, 827 ms vs 938 ms | [[04-structured-outputs-and-few-shot\|Ch. 4]] |

## RAG & retrieval

| Idea | Formula / number | Chapter |
|---|---|---|
| Cosine similarity | $\cos\theta = \dfrac{a\cdot b}{\lVert a\rVert\,\lVert b\rVert}$; range −1 to 1; unit vectors → dot product | [[05-rag-and-hybrid-search\|Ch. 5]] |
| Vector storage | 1,536 dims × 4 bytes = **6 KiB/vector**; 360 chunks ≈ **2.11 MiB**; 512 dims = 2 KiB/vector (3× smaller) | [[05-rag-and-hybrid-search\|Ch. 5]] |
| Reciprocal Rank Fusion | $\text{RRF}(d)=\sum_r \dfrac{1}{k+\text{rank}_r(d)}$, $k=60$ | [[05-rag-and-hybrid-search\|Ch. 5]] |
| RRF example | b at ranks 3 + 2: $1/63+1/62 = \mathbf{0.03200}$; rank-1 in one list = $1/61 = 0.01639$ | [[05-rag-and-hybrid-search\|Ch. 5]] |
| Chunking | **250–500 tokens**, prepend title + heading | [[05-rag-and-hybrid-search\|Ch. 5]] |
| Eval metrics | Recall@k; MRR (1.0 for rank 1, 0.5 for rank 2, 0.33 for rank 3) | [[05-rag-and-hybrid-search\|Ch. 5]] |
| Hybrid test | Vector 100% R@1 0.55 ms · BM25 92% R@1 0.69 ms · RRF 100% R@1 1.31 ms | [[05-rag-and-hybrid-search\|Ch. 5]] |
| Guardrails | Filter SQL **before** top-k; verify `[chunk_id]` citations in code; "Not found" rule; check `finish_reason` | [[05-rag-and-hybrid-search\|Ch. 5]] |

## Context & cost

| Idea | Formula / number | Chapter |
|---|---|---|
| Context rot | 2K → 52K tokens: **24.9×** input cost/turn; latency 956 → 2,000 ms | [[06-context-degradation\|Ch. 6]] |
| Fresh handoff | 10,712 → 116 prompt tokens = **−98.9%** | [[06-context-degradation\|Ch. 6]] |
| Compaction triggers | Auto at 75–80% (some ~85%); practical handoff around 35–45K tokens or after **2 failed guesses** | [[06-context-degradation\|Ch. 6]] |
| Token ratios | English ≈4 chars/token · code/JSON 2.2–2.8 chars/token · Japanese/Korean/Arabic 2–3× | [[07-token-pricing-and-budgeting\|Ch. 7]] |
| Output premium | 3×–8× input (examples 4×–5×) | [[07-token-pricing-and-budgeting\|Ch. 7]] |
| Cache discount | 75–90% off cached input; prefix-only; cache lifetime minutes (5–10 in notes) | [[07-token-pricing-and-budgeting\|Ch. 7]] |
| Cache break | Timestamp on line 1: 14,336 cached → 0, cost **2.36×** | [[07-token-pricing-and-budgeting\|Ch. 7]] |
| 25-turn agent cost | 690K input + 11.25K output = **$2.24** uncached → **$0.61** cached (−72.6%) → **$0.45** cached+compacted (−79.7%) | [[07-token-pricing-and-budgeting\|Ch. 7]] |
| Long-context cliff | 195K → 200K+ tokens can **double** input price for the whole request | [[07-token-pricing-and-budgeting\|Ch. 7]] |
| Batch API | −50%, finishes within 24 h | [[07-token-pricing-and-budgeting\|Ch. 7]] |
| Self-host floor | 2× H100 + ops ≈ **$5,588/month** before user 1 | [[07-token-pricing-and-budgeting\|Ch. 7]] |

## Architecture & quantization

| Idea | Formula / number | Chapter |
|---|---|---|
| Parameters | Total params → RAM; active params → single-user speed | [[10-model-parameters-moe-and-distillation\|Ch. 10]] |
| Dense speed | 400 GB/s ÷ 18.0 GB = **22.2 tok/s** (Qwen2.5-32B 4-bit) | [[10-model-parameters-moe-and-distillation\|Ch. 10]] |
| MoE speed | Active ~1.85 GB → 400 ÷ 1.85 ≈ **216 tok/s** (Qwen3-30B-A3B) | [[10-model-parameters-moe-and-distillation\|Ch. 10]] |
| Quantization | FP32 4 B/param · BF16/FP16 2 B · FP8 1 B · INT4/Q4 ~0.55 B effective | [[10-model-parameters-moe-and-distillation\|Ch. 10]] |
| Chinchilla | ~20 tokens/param; 8B → 160B tokens | [[10-model-parameters-moe-and-distillation\|Ch. 10]] |
| Over-training | Llama 3.1 8B on 15T tokens = **1,875 tokens/param = 94× Chinchilla** | [[10-model-parameters-moe-and-distillation\|Ch. 10]] |
| Distillation | logit probabilities · verified answers · verified thinking traces | [[10-model-parameters-moe-and-distillation\|Ch. 10]] |

## KV cache

| Idea | Formula / number | Chapter |
|---|---|---|
| KV bytes | $2 \times n_{\text{layers}} \times n_{\text{kv heads}} \times d_{\text{head}} \times b_{\text{bytes}} \times L_{\text{seq}} \times B_{\text{batch}}$ | [[11-kv-cache-and-inference-memory\|Ch. 11]] |
| Llama 3.1 8B | 2×32×8×128×2 = **128 KiB/token**; 32K = **4.29 GB**; 128K = **17.18 GB** | [[11-kv-cache-and-inference-memory\|Ch. 11]] |
| Llama 3.1 70B | GQA: **320 KB/token**; old MHA: **2,560 KB/token** (8× bigger) | [[11-kv-cache-and-inference-memory\|Ch. 11]] |
| 16 users @ 32K (70B) | 16 × 10.74 GB = **≈171 GB** | [[11-kv-cache-and-inference-memory\|Ch. 11]] |
| 8-bit KV cache | Halves cache: 320 → **160 KB/token**; 32K 10.74 → **5.37 GB** | [[11-kv-cache-and-inference-memory\|Ch. 11]] |
| MLA (DeepSeek-V3) | 512 latent + 64 RoPE = **576 numbers/layer/token** → 61 × 576 × 2 = **68.6 KiB/token**; 32K = 2.30 GB | [[11-kv-cache-and-inference-memory\|Ch. 11]] |
| Attention formula | $\text{softmax}(QK^\top/\sqrt{d_k})V$; mask future tokens; causal | [[11-kv-cache-and-inference-memory\|Ch. 11]] |

## Agent loops & security checklists

**Agent loop guards** → [[09-tool-schemas-and-agent-loops|Ch. 9]]

- [ ] `maxTurns` + `AbortSignal.timeout` on model and every tool call
- [ ] Token/dollar budget from real `usage`, checked before next turn
- [ ] Duplicate-call circuit breaker on hash(name + sorted args)
- [ ] Consecutive-error counter
- [ ] Verify real outcome on `finish_reason: stop` (stop ≠ success)
- [ ] Append a result for every `tool_call_id`, even on failure (else HTTP 400)
- [ ] Strict schema, 3–8 tools, enums, flat args, helpful error JSON, capped output

**Security walls** → [[08-prompt-injection-and-jailbreaks|Ch. 8]]

- [ ] Remove at least one leg of the lethal trifecta: private data + untrusted input + external actions
- [ ] Reader call has no private data and **zero tools**
- [ ] Strip Markdown images, inline images, iframes, scripts from outputs
- [ ] Outbound calls use fixed destinations or exact-host allowlist; no `startsWith`; no redirects; block private IPs
- [ ] Dangerous actions require human approval outside chat with exact payload + single-use token
- [ ] Verify critical numbers even from isolated readers (fake summaries still possible)
