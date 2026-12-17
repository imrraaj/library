---
title: "RAG & Hybrid Search"
description: "Retrieval-Augmented Generation from first principles: indexing, chunking, embeddings, cosine similarity, vector storage math, SQLite FTS5/BM25, Reciprocal Rank Fusion, citations, and retrieval evals."
tags:
  - ai
  - ai-fundamentals
  - rag
  - retrieval
  - embeddings
---

# RAG & Hybrid Search

> [!info] In one line
> **RAG is a search engine with a language model at the end.** Before calling the chat model, search your own documents, grab the best matching passages, and paste them into the prompt with IDs. When search hands the model the right paragraphs, even a small model answers cleanly; when search misses, the biggest model can only guess.

**Source:** [RAG basics: how to build, measure, and debug retrieval](https://flaviocopes.com/rag-basics/) · **Notes:** scan pages 12–14 ([[13-original-handwritten-notes|see scans]])

![[rag-diagram.svg|600]]

*RAG combines external documents with the user query into an augmented prompt for the LLM. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:RAG_diagram.svg), Turtlecrown, CC BY-SA 4.0.*

## 1. Two separate jobs: indexing and answering

Mixing indexing with question-answering makes things slow and bugs hard to trace. Keep them separate:

```mermaid
flowchart TD
  subgraph Indexing["Indexing (background, on data change)"]
    A["Docs / markdown / HTML"] --> B["Clean:<br/>strip frontmatter, nav menus, boilerplate"]
    B --> C["Split into chunks<br/>250–500 tokens; prepend title + heading"]
    C --> D["Batch embed with embedding model"]
    D --> E["Save text, metadata, vectors,<br/>full-text index (SQLite FTS5)"]
  end

  subgraph Answering["Answering (live, per question)"]
    F["User question"] --> G["Clean question"]
    G --> H["Embed question<br/>(same model as indexing)"]
    G --> I["Keyword search<br/>(FTS5 / BM25)"]
    H --> J["Vector search"]
    J --> K["Merge ranked lists<br/>(RRF)"]
    I --> K
    K --> L["Take top 4–6 chunks;<br/>attach stable chunk IDs"]
    L --> M["Prompt + chunks + citation rules"]
    M --> N["LLM response<br/>with [chunk_id] citations"]
  end
```

**Indexing** runs in the background; **answering** runs on every question. The user should never wait on indexing, and updates should only re-embed changed chunks.

### Why wrong RAG answers happen

The notes list three culprits: a **weak/cut-off model**, a **wrong passage**, or retrieval missing entirely. Most of the time the fix is not a bigger model — it is better retrieval. **Small model can work if correct results are supplied.**

## 2. Indexing step by step

1. **Clean the data.** Strip YAML frontmatter, navigation menus, repeated boilerplate, and site chrome. Keep the document title and active section heading with each chunk — otherwise a chunk that says "Enable this before deploying" has no idea which tool it is talking about ("heading amnesia").
2. **Split into chunks.** The source's tested range is **250–500 tokens** per chunk. Keep chunks focused; don't cut tables or code in half.
3. **Batch embed.** Send chunks to the embedding model in batches (the source batches 64 chunks per call).
4. **Store everything** in SQLite (or a vector store): chunk text, metadata (source, heading, tenant, version), vector as a binary `Float32Array` blob, and a full-text index row.
5. **Re-index incrementally.** Save a content hash (e.g. SHA-256) per source file; skip unchanged files, delete rows for removed files, re-embed only changed chunks.
6. **Wrap inserts in a transaction.** Without an explicit `BEGIN … COMMIT`, SQLite syncs to disk on every insert call and indexing crawls. Also consider WAL mode.

> [!note] SQLite FTS5 gotchas from the source
> - `node:sqlite` + `FTS5` gives keyword search in one `.db` file with zero extra infrastructure.
> - Sanitize input before `MATCH`: quotes, `-`, `:` and `*` break FTS5 on ordinary questions. Strip punctuation, quote each term, join with `OR`.
> - Sort `bm25()` **ascending**: SQLite returns negative numbers where *more negative is a better match* (e.g. `-14.2` beats `-2.1`).

## 3. Embeddings and cosine similarity

An **embedding model** turns any text — a 5-word question or a 300-word paragraph — into a fixed list of numbers (a vector). Similar meanings land close together; unrelated meanings land far apart.

- With `text-embedding-3-small` (from the notes: "1536d OpenAI-3 embedding"), vectors have **1,536 dimensions**.
- **Never mix embedding models.** Indexing and query time must use the same model; two models build different "maps", so comparing their vectors is noise. Store the model name + dimensions in metadata and fail fast on mismatch.
- Newer OpenAI embedding models can shorten dimensions: `text-embedding-3-small` with `dimensions: 512` cuts RAM, search work, and disk roughly **3×** with little quality loss (1,536 / 512 = 3).

### Cosine similarity

$$
\cos(\theta) = \frac{a \cdot b}{\lVert a \rVert \, \lVert b \rVert}
= \frac{\sum_i a_i b_i}{\sqrt{\sum_i a_i^2}\,\sqrt{\sum_i b_i^2}}
$$

- Range: **−1** (opposite) → **0** (unrelated / orthogonal) → **1** (same direction).
- If vectors are **length-normalized** ($\lVert a \rVert = \lVert b \rVert = 1$), cosine similarity is just the dot product:

$$
\cos(\theta) = a \cdot b = \sum_i a_i b_i
$$

- Worked 2D example: $q = (0.6, 0.8)$ and $c = (0.8, 0.6)$ are both unit length, so $\cos = 0.6(0.8) + 0.8(0.6) = 0.48 + 0.48 = \mathbf{0.96}$ — very similar.

### Vector storage math

| Item | Calculation | Size |
|---|---|---:|
| One 1,536-dim vector, 32-bit float | $1{,}536 \times 4$ bytes | **6,144 bytes = 6 KiB** |
| 360 chunks | $360 \times 6$ KiB | **2,160 KiB = 2.11 MiB** (≈2.21 MB decimal) |
| Same 360 chunks at 512 dims | $360 \times 512 \times 4$ bytes | **720 KiB** (3× smaller) |
| One vector stored as JSON text | ~18 KB | ~3× larger than binary (source measurement) |

The notes: *"32-bit float = 4 bytes; 1536 vector = 6 KB per vector; 360 chunks ⇒ 2.11 MB."* Store vectors as raw binary `Float32Array` blobs, not JSON.

## 4. Hybrid search: vector + BM25 + RRF

Neither retriever wins every query:

| Retriever | Best at | Weak at |
|---|---|---|
| **Vector / semantic** | Paraphrases, synonyms, "how do agents shrink history?" matching "context compaction" | Exact strings: `ERR_SQLITE_ERROR`, `--network=none`, `mcp-2026-07-28` |
| **BM25 / FTS5** | Exact flags, error codes, names, SKUs, version tags | Paraphrased questions |

So run both and merge the ranked lists. **Reciprocal Rank Fusion (RRF)** combines them by rank position, ignoring raw scores (which live on incomparable scales: cosine similarity vs negative BM25):

$$
\text{RRF}(d) = \sum_{r \in \text{retrievers}} \frac{1}{k + \text{rank}_r(d)}
$$

with $k = 60$ typically.

### Worked RRF example

- Document **b** is rank **3** in the vector results and rank **2** in the FTS results:
  $\text{RRF}(b) = \frac{1}{60+3} + \frac{1}{60+2} = \frac{1}{63} + \frac{1}{62} \approx 0.01587 + 0.01613 = \mathbf{0.03200}$.
- A document appearing at rank **1** in only one list:
  $\frac{1}{60+1} = \frac{1}{61} \approx 0.01639$.
- **b wins** because it appears near the top of *both* lists.
- A document at rank 1 in both lists would score $\frac{2}{61} \approx 0.03279$.

> [!note] About the handwritten example on page 15
> The notes wrote `score_2 = 0.4 + 1/(60+2) = 0.4 + 1/62 ≈ 0.416`, adding a vector similarity score to the reciprocal rank. That is a **hybrid-weighted variant**; pure RRF ignores raw scores and sums only `1/(k + rank)`. Pure RRF is easier to reason about because cosine and BM25 scores aren't on the same scale.

### The answer step

1. Clean the question for keyword search.
2. Embed the question with the **same embedding model** as indexing.
3. Run vector search and FTS; merge with RRF.
4. Take the **top 4–6 chunks** (not 15–20 — a large `k` drowns the answer in noise).
5. Give every chunk a readable ID like `[agent-prompt-caching#0]`.
6. Prompt with strict grounding rules: **"Answer ONLY from context. Cite [chunk_id]. If missing, reply: 'Not found in the indexed documents.'"**
7. Log the question, retrieved chunk IDs + text, tokens, and `finish_reason` on every call.

> [!important] Filter before top-k
> If results must be limited to a customer, role, or document version, filter **in SQL before picking top-k** (`WHERE tenant_id = ?`). Filtering after a global top-5 can leave a user with one weak chunk even when 20 good chunks exist in their own documents.

### Grounding and guardrails

- **Verify every cited ID in code** — regex-extract `[chunk_id]` tags and confirm each came from the retrieved list before showing the answer.
- **Set a similarity floor.** Check top vector scores on 10–20 out-of-scope questions; many doc sets show a gap (e.g. real matches >0.45, irrelevant <0.28) so you can return "Not found" *before* paying for a chat call.
- **Check `finish_reason`.** In the source run, a 220-token cap cut a bullet mid-sentence; `length` should raise `max_tokens`.
- **Treat indexed text as untrusted.** Wrap chunks as quoted data and never attach write-capable tools to that chat call — see [[08-prompt-injection-and-jailbreaks|Prompt Injection & Jailbreaks]].

## 5. Measuring retrieval

Don't test with three questions in chat; build a real eval set first (20–50 real questions with expected doc slugs, plus 5–10 out-of-scope questions in a JSON file).

| Metric | Definition |
|---|---|
| **Recall@k** | How often the right document appears in the top `k`. If you pass 5 chunks to the model, Recall@5 is your accuracy ceiling. |
| **MRR** (Mean Reciprocal Rank) | How high the first relevant hit lands: 1.0 for rank 1, 0.5 for rank 2, 0.33 for rank 3, averaged over queries. |

The source's live benchmark over 38 posts → 360 chunks → 25 questions:

| Retriever | Recall@1 | Recall@3 | Recall@5 | MRR | p50 local query |
|---|---:|---:|---:|---:|---:|
| Vector (`text-embedding-3-small`) | 100% | 100% | 100% | 1.000 | 0.55 ms |
| BM25 (SQLite FTS5) | 92% | 100% | 100% | 0.960 | 0.69 ms |
| **Hybrid RRF** (`k = 60`) | **100%** | **100%** | **100%** | **1.000** | **1.31 ms** |

Why keep BM25/RRF if vector search already hit 100% on clean blog posts? Production docs contain error codes, SKUs, version tags, and flags where exact matching matters; hybrid catches them for under a millisecond more locally.

![[rag-eval-terminal.webp|760]]

*Live Node.js + SQLite RAG benchmark from the source article (360 chunks, 25 questions). Source: [Flavio Copes — RAG basics](https://flaviocopes.com/rag-basics/).*

### Debugging: did search miss, or did the model misread?

**Ask: is the answer sitting inside the retrieved chunks?**

- **Not in the chunks → search missed.** Check missing/stale files, heading amnesia, bad splits or stripped symbols.
- **In the chunks → the model stumbled.** Check stale docs outranking new ones, `finish_reason === "length"`, or too many chunks flooding context.
- If Recall@20 is 98% but Recall@5 is 76%, a **reranker** (slower second pass, +100–400 ms) can help. If Recall@20 is already 76%, fix search first — a reranker can't recover chunks it never sees.

## 6. When *not* to use RAG

- **Small, shared docs that fit in one cached prompt.** The source test set is 70,859 tokens; if docs are under ~50K–80K tokens, change rarely, and need no per-user permissions, skip chunking/search bugs with a cached full-doc prompt.
- **Codebases.** 500-token code chunks rarely beat `ripgrep`, file globs, and AST search — those are always current with no index.
- **Counting, filtering, totals.** RAG returns "4 passages about topic X", not "4 invoices that failed in October". Keep structured data in SQL and query it directly.

---

### From the notes (scan pages 12–14)

- RAG → search your docs, add relevant info in prompt → LLM response. Search engine.
- Wrong answer → weak/cut-off model or wrong passage; small model can work if correct results supplied.
- FTS → Full Text Search; OpenAI `text-embedding-3-small` 1536d; 512d option cuts RAM/search/disk 3×.
- Indexing: clean data (YAML frontmatter, nav menu, repeated things), split into chunks, batch embed, save text/metadata/vectors/FTS index; re-index on change; user never waits on it.
- Question: clean → embed (same model) → vector search & SQLite FTS → merge ranked lists / top-k → label chunks with IDs → prompt + chunks → log IDs + reply.
- Filter for specific users **before** top-k.
- Embedding: text → float vectors; cosine similarity −1 to 1, 0 unrelated; dot = cos when unit length; indexing and query models must match.
- 32-bit float = 4 bytes; 1536 dims = 6 KB/vector; 360 chunks = 2.11 MB; binary blobs.
- SQLite: without a transaction, inserts sync to disk each call (`BEGIN … COMMIT`).
- RRF: use rank positions, not raw scores; `1/(60 + rank)`, sum over retrievers. MHA? no — merge vector + FTS.
- Chunk size 250–500 tokens works better.

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 12 — RAG pipeline & indexing**

![[page-12.jpg|700]]

**Page 13 — Embeddings, cosine, storage, RRF**

![[page-13.jpg|700]]

**Page 14 — RRF example & context degradation**

![[page-14.jpg|700]]

**Related:** [[03-hallucinations-and-sycophancy|Hallucinations & Sycophancy]] · [[06-context-degradation|Context Degradation]] · [[07-token-pricing-and-budgeting|Token Pricing & Budgeting]] · [[08-prompt-injection-and-jailbreaks|Prompt Injection & Jailbreaks]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]
