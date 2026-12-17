---
title: AI Fundamentals
description: "A linked study vault covering LLM training, sampling, structured outputs, RAG, context engineering, pricing, security, agent loops, MoE, distillation, and KV cache — transcribed from handwritten notes and checked against Flavio Copes' AI theory guides."
tags:
  - ai
  - ai-fundamentals
  - index
---
# AI Fundamentals

> [!info] What this vault is
> These are my handwritten AI fundamentals notes, cleaned up and turned into a linked Obsidian notebook. I kept every idea from the original scans, expanded the terse arrows into explanations, and cross-checked the facts, formulas, and numbers against the [Flavio Copes AI theory articles](https://flaviocopes.com/ai/#ai-theory) they came from.
>
> Original 25-page [[ai-fundamentals-original.pdf|PDF]] · [[13-original-handwritten-notes|page-by-page scans]] · [[12-formula-cheatsheet|formula cheat sheet]]

## Learning path

Two tracks: **how models are built and run** (1–2, 10–11) and **how to use them reliably** (3–9, 12).

```mermaid
flowchart TD
  subgraph Build["Build & Inference"]
    A["1. LLM Training & Fine-Tuning"]
    B["2. Temperature & Sampling"]
    J["10. Parameters, MoE & Distillation"]
    K["11. KV Cache & Inference Memory"]
    A --> B
    J --> K
  end

  subgraph Use["Use Reliably"]
    C["3. Hallucinations & Sycophancy"]
    D["4. Structured Outputs & Few-Shot"]
    E["5. RAG & Hybrid Search"]
    F["6. Context Degradation"]
    G["7. Token Pricing & Budgeting"]
    H["8. Prompt Injection & Jailbreaks"]
    I["9. Tool Schemas & Agent Loops"]
    C --> D --> E --> F
    E --> I
    H --> I
    F --> G
  end

  B --> C
  K --> G
```

## Chapters

1. [[01-llm-training-and-fine-tuning|LLM Training & Fine-Tuning]] — pre-training → mid-training → post-training, SFT/RLHF/DPO/GRPO, full fine-tuning memory math, LoRA, QLoRA, data hygiene, and when to fine-tune vs prompt vs RAG.
2. [[02-temperature-and-sampling|Temperature & Sampling]] — softmax, temperature, top-p, top-k, min-p, repetition penalties, best-of-N, and why `temperature: 0` still drifts on cloud APIs.
3. [[03-hallucinations-and-sycophancy|Hallucinations & Sycophancy]] — why models invent flags and cave under pushback, and which fixes actually work (hint: tools beat prompt warnings).
4. [[04-structured-outputs-and-few-shot|Structured Outputs & Few-Shot]] — shape vs judgment, strict JSON Schemas, nullable fields, key order, edge-case examples, runtime validation, and when not to use JSON.
5. [[05-rag-and-hybrid-search|RAG & Hybrid Search]] — indexing, chunking, embeddings, cosine similarity, vector storage math, SQLite FTS5/BM25, Reciprocal Rank Fusion, citations, and retrieval evals.
6. [[06-context-degradation|Context Degradation]] — why long chats get slower, costlier, and dumber before hitting the context limit; compaction, subagents, handoffs, and `AGENTS.md`.
7. [[07-token-pricing-and-budgeting|Token Pricing & Budgeting]] — the 4 token buckets, prompt caching, Batch API, spend caps, and closed vs hosted open-weight vs self-hosted models.
8. [[08-prompt-injection-and-jailbreaks|Prompt Injection & Jailbreaks]] — jailbreaks vs direct/indirect injection, the lethal trifecta, hidden attack channels, and code-level defenses.
9. [[09-tool-schemas-and-agent-loops|Tool Schemas & Agent Loops]] — tool-call lifecycle, strict schema design, `tool_choice`, idempotency, token costs, and the four stopping rules every loop needs.
10. [[10-model-parameters-moe-and-distillation|Model Parameters, MoE & Distillation]] — parameters, dense vs Mixture-of-Experts, quantization formats, Chinchilla vs modern over-training, and teacher → student distillation.
11. [[11-kv-cache-and-inference-memory|KV Cache & Inference Memory]] — QKV, prefill vs decode, the KV-cache formula, MHA/MQA/GQA/MLA, KV quantization, and why RAM caps concurrent users.
12. [[12-formula-cheatsheet|Formula Cheat Sheet]] — every formula and worked number in one place.
13. [[13-original-handwritten-notes|Original Handwritten Notes]] — the original PDF and all 25 page scans, mapped to the chapters.

## Source & credits

- **Primary source:** handwritten notes from the [Flavio Copes AI guides](https://flaviocopes.com/ai/#ai-theory) (articles updated Dec 16, 2026). Each chapter links its specific source article and the scan pages it came from.
- **Images:** Wikimedia Commons diagrams (credited inline) plus live benchmark screenshots from the Flavio Copes articles, downloaded locally so the site stays self-contained.
- **What I changed:** expanded shorthand into complete sentences, added Mermaid diagrams and worked calculations, and fixed arithmetic slips (e.g. using the intended 80/20 split in the imbalance example). Uncertain or note-only claims are marked as such.

> [!warning] Read the source for changing facts
> Model names, prices, token limits, and API parameters change constantly. The numbers here reproduce the notes and the source articles' live tests at the time of writing; verify current provider docs before shipping anything.
