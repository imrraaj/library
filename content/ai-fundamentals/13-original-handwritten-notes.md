---
title: "Original Handwritten Notes"
description: "The original 25-page AI Fundamentals PDF and page-by-page scans, mapped to the cleaned-up chapters of this vault."
tags:
  - ai
  - ai-fundamentals
  - scans
  - archive
---

# Original Handwritten Notes

> [!info] Keep the source close
> This is the raw source behind the vault: the original 25-page PDF and every scanned page, in order. Each cleaned-up chapter also embeds its own scan pages at the bottom for quick side-by-side reference.
>
> **[[ai-fundamentals-original.pdf|Download the original PDF]]** · [[ai-fundamentals/index|Back to AI Fundamentals]]

## Page map

| Pages | Topics | Written up in |
|---:|---|---|
| 1–4 | Training stages, full fine-tuning memory math, LoRA, QLoRA, dataset hygiene, when to fine-tune | [[01-llm-training-and-fine-tuning\|Ch. 1 — LLM Training & Fine-Tuning]] |
| 5–8 | Temperature, softmax, T=0 drift on cloud APIs, top-p, top-k, min-p, penalties, best-of-N | [[02-temperature-and-sampling\|Ch. 2 — Temperature & Sampling]] |
| 9 | Hallucinations, sycophancy, post-training incentives, fixes | [[03-hallucinations-and-sycophancy\|Ch. 3 — Hallucinations & Sycophancy]] |
| 10–11 | Structured outputs, strict JSON Schema, nullable fields, key order, few-shot, runtime checks | [[04-structured-outputs-and-few-shot\|Ch. 4 — Structured Outputs & Few-Shot]] |
| 12–14 | RAG pipeline, indexing, embeddings, cosine similarity, vector storage, SQLite FTS, RRF | [[05-rag-and-hybrid-search\|Ch. 5 — RAG & Hybrid Search]] |
| 14–15 | Context degradation, compaction, caching, subagents, handoff, AGENTS.md | [[06-context-degradation\|Ch. 6 — Context Degradation]] |
| 16–17 | Cost buckets, tokenization, prompt caching, Batch API, spend caps, hosting tiers | [[07-token-pricing-and-budgeting\|Ch. 7 — Token Pricing & Budgeting]] |
| 18–19 | Jailbreaks, direct/indirect prompt injection, trust hierarchy, attacks, defense checklist | [[08-prompt-injection-and-jailbreaks\|Ch. 8 — Prompt Injection & Jailbreaks]] |
| 19–20 | Tool-call lifecycle, strict tool schemas, enums, errors, idempotency, stopping rules | [[09-tool-schemas-and-agent-loops\|Ch. 9 — Tool Schemas & Agent Loops]] |
| 21–22 | Transformer components, dense vs MoE, memory bandwidth, quantization, Chinchilla, distillation | [[10-model-parameters-moe-and-distillation\|Ch. 10 — Model Parameters, MoE & Distillation]] |
| 23–25 | 4-bit weights, KV cache basics, prefill/decode, KV formula, MHA/MQA/GQA/MLA, RoPE | [[11-kv-cache-and-inference-memory\|Ch. 11 — KV Cache & Inference Memory]] |

## All 25 scanned pages

*Thumbnails are below; open the original PDF above for full-size pages.*

| Page | Page |
|---|---|
| **1 — Training stages**<br>![[page-01.jpg\|340]] | **2 — Full fine-tune memory & LoRA**<br>![[page-02.jpg\|340]] |
| **3 — LoRA rank & QLoRA**<br>![[page-03.jpg\|340]] | **4 — Data hygiene & when to fine-tune**<br>![[page-04.jpg\|340]] |
| **5 — Temperature & randomness**<br>![[page-05.jpg\|340]] | **6 — Temperature odds, T=0 drift**<br>![[page-06.jpg\|340]] |
| **7 — Floating point, seed, top-p, top-k**<br>![[page-07.jpg\|340]] | **8 — Min-p, penalties, best-of-N**<br>![[page-08.jpg\|340]] |
| **9 — Hallucinations & sycophancy**<br>![[page-09.jpg\|340]] | **10 — Structured outputs & schema rules**<br>![[page-10.jpg\|340]] |
| **11 — Runtime checks & few-shot**<br>![[page-11.jpg\|340]] | **12 — RAG pipeline & indexing**<br>![[page-12.jpg\|340]] |
| **13 — Embeddings, cosine, storage, RRF**<br>![[page-13.jpg\|340]] | **14 — RRF example & context degradation**<br>![[page-14.jpg\|340]] |
| **15 — Context degradation fixes**<br>![[page-15.jpg\|340]] | **16 — Token cost buckets & caching**<br>![[page-16.jpg\|340]] |
| **17 — Cost controls & hosting tiers**<br>![[page-17.jpg\|340]] | **18 — Prompt injection & defenses**<br>![[page-18.jpg\|340]] |
| **19 — Tools, tool calls & messages**<br>![[page-19.jpg\|340]] | **20 — Strict tool schemas & stop rules**<br>![[page-20.jpg\|340]] |
| **21 — Transformer, MoE & memory bandwidth**<br>![[page-21.jpg\|340]] | **22 — Quantization, Chinchilla, distillation**<br>![[page-22.jpg\|340]] |
| **23 — 4-bit weights & KV cache basics**<br>![[page-23.jpg\|340]] | **24 — KV cache sizes & formula**<br>![[page-24.jpg\|340]] |
| **25 — GQA, FP8/INT4, MLA & RoPE**<br>![[page-25.jpg\|340]] |  |

> [!note] Transcription conventions
> The cleaned-up chapters keep every study point from these pages. Where a handwritten line was ambiguous or had an arithmetic slip, the chapter either reads it in the mathematically consistent way and says so (e.g. the 80/20 imbalance example, the pure-RRF formula), or marks the statement as coming from the notes.
