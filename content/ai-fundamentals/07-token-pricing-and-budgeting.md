---
title: "Token Pricing & Budgeting"
description: "The four token buckets on an LLM bill, tokenization ratios, why agent loops multiply cost, prompt caching that actually hits, the 200K long-context cliff, Batch API, spend caps, and closed vs hosted open-weight vs self-hosted models."
tags:
  - ai
  - ai-fundamentals
  - pricing
  - cost
  - prompt-caching
---

# Token Pricing & Budgeting

> [!info] In one line
> You pay for **input, cached input, output, and hidden reasoning tokens** — and LLM APIs are stateless, so every agent turn re-sends the system prompt, all tool schemas, and the entire history. Protect the static prefix for prompt caching, cap tool outputs and spend, and route routine work to cheaper models.

**Source:** [Token pricing and budgeting for LLM apps and coding agents](https://flaviocopes.com/llm-token-pricing-budgeting/) · [Open-weight vs proprietary AI models](https://flaviocopes.com/open-weight-vs-proprietary-models/) · **Notes:** scan pages 16–17 ([[13-original-handwritten-notes|see scans]])

## 1. The four token buckets

| Bucket | What's in it | Cost behavior |
|---|---|---|
| **1. Input tokens** | User message, system prompt, tool definitions, attached files, entire chat history | Base input rate per million tokens |
| **2. Cached input tokens** | Unchanged prefix of the prompt reused from a previous call | **75–90% cheaper** than fresh input |
| **3. Output tokens** | The model's visible reply | Always more expensive than input: **3×–8×** depending on model (notes: 4×–5×) |
| **4. Hidden reasoning tokens** | Private thinking tokens of reasoning models | Billed at the **full output price** |

- A coding agent can send **2,000 tokens of repo rules + 10,000 tokens of JSON schemas for 40 tools** before your 8-token message — even if it only calls `read_file`. The source's 30-day analysis saw one short prompt ship **150,000+ input tokens**.
- A worked 25-turn agent session later in the source: 6,000 base tokens + 1,800 per turn → by turn 25 a single call sends 49,200 tokens; across 25 calls that's **690,000 input + 11,250 output** tokens. **Over 92% of the bill is re-sending earlier input.**

### Why output costs more

- **Prefill** reads the whole prompt in parallel; GPUs and Apple Silicon love parallel math.
- **Decode** generates one token at a time: each new token must read the **entire model's weights plus the KV cache** from RAM. It is memory-bandwidth-bound (see [[11-kv-cache-and-inference-memory|KV Cache & Inference Memory]]).
- So output tokens carry the slow serial decode cost and are priced accordingly.

### Tokenization ratios

| Content | Tokens |
|---|---|
| Plain English prose | ≈ **4 characters per token** |
| Code, JSON, stack traces | ≈ **2.2–2.8 characters per token** |
| European languages | +20–40% more tokens vs English |
| Japanese / Korean / Arabic | **2×–3×** more tokens |
| Screenshots | Source test: **1,000–1,500 visual tokens** per screenshot. Notes: ~**170 tokens per 512×512 tile** (varies by provider/settings) |

> [!tip] Cheaper replies
> Ask for a compact JSON object instead of a 700-token explanation. A 35-token JSON object is dramatically cheaper than a 700-token essay on every call.

## 2. Prompt caching

**Prompt caching** saves work on the start of your prompt if that prefix is unchanged on a subsequent call. It is essentially the provider keeping your prompt's KV cache warm in server memory.

| Provider | Mechanics (from the source) |
|---|---|
| **OpenAI** | Automatic caching on the first 1,024 tokens in 128-token chunks; 75% off cached input on `gpt-4.1-mini` |
| **Anthropic** | Explicit `cache_control` breakpoints; write fee (1.25× for 5 min, 2× for 1 hour), 90% off reads |

The notes: **75–90% off with caching; cache lifetime ~5–10 minutes**; add a cache key (`prompt_cache_key`, or Anthropic's `cache_control`) to route repeated calls to the same warm worker.

### Why one line breaks everything

Prompt caching matches **prefix-only**. Because each token's KV notes depend on every token before it, editing one character near the top invalidates everything below. A dynamic timestamp on line 1 changes the prompt before the first 128-token chunk is even complete.

In the source's live 8-turn `gpt-4.1-mini` test:

- Stable system prompt: 17,869 input tokens, **14,336 cached (80.2%)**, cost **$0.0032**.
- Timestamp on line 1: 18,076 input tokens, **0 cached (0%)**, cost **$0.0076** — **2.36× more expensive**.
- The timestamp only added 25 tokens per turn. Cached tokens fell from 14,336 to 0.

For the modeled 25-turn Sonnet 4.5 agent:

| Setup | Cached input | Cost | Saving |
|---|---:|---:|---:|
| No caching | 0% | $2.24 | baseline |
| Stable prefix (88% cached) | 601,920 tokens | $0.61 | **−72.6%** |
| Cached + compact at turn 13 | 86.8% | $0.45 | **−79.7%** |

![[token-budget-terminal.webp|760]]

*Live 8-turn prompt-cache test and 25-turn agent cost model from the source article. Source: [Flavio Copes — Token pricing and budgeting](https://flaviocopes.com/llm-token-pricing-budgeting/).*

### Prompt order that keeps the cache warm

Put **least-changing content at the top, most-changing content at the bottom**:

1. Static system prompt (no timestamps, request IDs, or user names)
2. Tool definitions — frozen list, sorted JSON keys deterministically
3. Static reference docs or examples
4. Conversation history — **append-only**, never edit earlier turns
5. Per-request data: current time, user ID, retrieved RAG chunks
6. Latest user message

Habits that break the cache:

- **Date/time or trace ID on line 1** → move to the latest user message.
- **Putting anything dynamic in the system prompt** (notes call this out explicitly).
- **Reordering or toggling tools mid-chat**; tool definition keys shouldn't be random or change order.
- **Stuffing per-user RAG chunks into the system prompt.**
- **Editing or dropping older messages in place** — trimming a noisy tool output from turn 2 busts the cache from turn 2 onward.
- **Swapping to a cheaper model mid-chat** — you lose the warm cache; a whole conversation may need re-prefilling.

> [!note] Tracking cache health
> Log `cached_tokens` next to `prompt_tokens` from every `usage` object. OpenAI's `prompt_tokens` **includes** cached tokens; Anthropic's `input_tokens` counts only fresh uncached tokens (plus separate cache read/write fields). If `cached_tokens` is 0, something changed — you're paying full prefill again. The source's rule: if multi-turn flows sit **below 60%** cache hit ratio, fix it right away.

## 3. Long-context pricing cliff and Batch API

- **~200K-token cliff:** once a single request passes around **200,000 input tokens** on many flagship models, the price jumps for the **entire** request (often 2× input and 1.5× output). The notes' phrasing: drifting from **195K to 200K tokens doubles per-turn input spend on the spot**.
- **Batch API:** **50% discount** in exchange for an asynchronous promise to finish within **24 hours**. Perfect for nightly evals, bulk summaries, tagging old threads, and anything where no user is waiting on a spinner.
- **Hidden reasoning tokens:** reasoning models spend output-priced thinking tokens before answering. In the source benchmark, one model spent 14,445 hidden reasoning tokens to write 178 output tokens, making a cheap list price cost almost the same as a flagship model. Turn reasoning effort **low** for routine classification/extraction.

## 4. Budgeting rules that keep the bill sane

The notes' controls:

- **Per-user daily $ caps** plus **rate limits**, **logs**, and a **kill switch**.
- **Hard cap on the provider account** (a monthly dashboard cap protects the card; a stuck agent at 3 a.m. can still burn the whole allowance, so add code-level per-request and daily caps).
- **Per-request worst-case estimate** before calling: `estimatedInputTokens` + `maxOutputTokens` vs caps; then record real cost from the response's `usage` object.
- **Cap tool outputs** before appending; cap `max_completion_tokens` to match your UI; compact history around turn 12–15 on heavy loops.
- **Route simple standalone tasks** (tagging, field extraction, short summaries) to a mini model; keep hard tasks on the frontier model.
- **Don't bounce between models mid-chat** if it means losing a warm cache; the source's example: saving half a cent by routing one turn to a mini model could cost 12 cents to rewrite 35K tokens if the Sonnet cache expires.

### Worked cost math: the 25-turn agent

At Claude Sonnet 4.5 list prices (from the source): $3.00/M input, $0.30/M cached input (90% off), $15.00/M output.

**No caching:**

$$
690{,}000 \times \frac{\$3.00}{10^6} + 11{,}250 \times \frac{\$15.00}{10^6}
= \$2.07 + \$0.16875 = \boxed{\$2.24}
$$

**88% cached prefix** (601,920 cached tokens, 88,080 fresh input):

$$
\frac{88{,}080 \times 3.00 + 601{,}920 \times 0.30 + 11{,}250 \times 15.00}{10^6}
\approx \$0.264 + \$0.181 + \$0.169 = \boxed{\$0.61}
$$

**Cached + compacted at turn 13:** total input drops to 435,200 tokens, cached 377,696 (86.8%), bill **$0.45** (−79.7%).

> [!tip] Small internal scripts
> If you run a small script 5 times a day on a mini model for $3/month, skip the spend-tracking code. Use a dedicated API key with a $20/month cap, set `max_completion_tokens`, keep the system prompt fixed, and move on.

## 5. Hosting tiers: closed vs hosted open-weight vs self-hosted

The notes' three-tier view:

| Tier | What you pay for | Pros | Cons |
|---|---|---|---|
| **Closed APIs** (OpenAI, Anthropic, Google) | Per million tokens, zero GPU | Frontier reasoning, PDF/image reading, built-in prompt caching, uptime | Lock-in; provider can retire snapshots (~6–12 months); data/routing rules; forced upgrades |
| **Hosted open-weight APIs** (Together, Fireworks, Groq, Cloudflare Workers AI, OpenRouter) | Per million tokens, zero GPU | Open weights (Apache 2.0 / MIT); **5×–15× cheaper** than flagship closed APIs; switch hosts; zero ops | Two hosts serving the "same" model can differ in compression/tool formatting; cache wins vary |
| **Self-hosted** (Mac or rented GPUs) | Hourly GPU bills 24/7 + ops | Full control, VPC privacy, custom LoRA, locked versions forever | You pay for peak load even at 3 a.m.; cold starts; multi-GPU ops; rarely beats hosted on token price |

The notes' verdict: **"Self-hosting will never make sense — use open-weight hosted API"** unless you have a real trigger. The source agrees on the trigger list: **strict VPC privacy, custom fine-tuned weights, locked versions forever, or a $10K+/month frontier bill** you can move to open weights.

### Renting GPUs vs hosted: the napkin math

- An H100 rents around **$2.80/hour**. Real traffic peaks at 2 p.m. and is quiet at 3 a.m., so you size for peak and pay full rent overnight.
- High availability needs at least **2 H100s** (~$2,044/month each at $2.80/hr) + ~**$1,500/month** load balancing/monitoring/ops = **$5,588/month starting floor** before one user arrives.
- Self-hosting only beats a frontier API around **931M tokens/month** at the source's blended prices — and even at **5B tokens/month**, a hosted open-weight API ($2,063) still beat 5 H100s ($11,720).

| Monthly volume | Hosted open-weight | Small closed API | Frontier closed API | Self-hosted cloud GPUs |
|---:|---:|---:|---:|---:|
| 50M tokens | $21 | $35 | $300 | $5,588 |
| 200M tokens | $83 | $140 | $1,200 | $5,588 |
| 500M tokens | $206 | $350 | $3,000 | $5,588 |
| 1,500M tokens | $619 | $1,050 | $9,000 | $5,588 |
| 5,000M tokens | $2,063 | $3,500 | $30,000 | $11,720 |

**Hybrid routing** is usually the real answer: send ~80–85% of routine tokens (tagging, extraction, summaries) to cheap hosted open weights and escalate hard reasoning/coding/PDF work to a frontier API. On a 1.5B token/month app, 85% open-weight + 15% frontier dropped the bill from $9,000 all-frontier to **$1,876/month with zero GPUs**. Log tier, latency, and fallback rate; never switch providers mid-chat.

### License check before shipping open weights

| License | Example models | Paid SaaS | Distill into other families? | Main catch |
|---|---|---|---|---|
| **Apache 2.0** | Qwen3 family | Yes | Yes | Keep notice + patent grant |
| **MIT** | DeepSeek V3 / R1 | Yes | Yes | Keep copyright/license text |
| **Llama Community License** | Llama 3 / 4 | Yes under cap | No (Llama only) | 700M monthly user cap + "Built with Llama" branding |
| **Custom** | Gemma, some flagship models | Check the file | Varies | Prohibited-use pass-through or API resale caps |

Always read the repo's `LICENSE`, not the announcement post. Most closed APIs (OpenAI, Anthropic, Google) also forbid using their outputs to train a competing model outside their own hosted fine-tuning.

![[tier-benchmark-terminal.webp|760]]

*Live streaming, tool-guard, and monthly cost model from the source article. Source: [Flavio Copes — Open-weight vs proprietary AI models](https://flaviocopes.com/open-weight-vs-proprietary-models/).*

---

### From the notes (scan pages 16–17)

- Output costs more: **4×–5×** input. System prompt + tool definitions are sent with every request; long chats re-sent every turn.
- Changing one line in the prompt breaks prompt caching. Never put anything dynamic in the system prompt; tool-definition key order shouldn't be random.
- Per token; GPU needed to run models. Reading prompt happens in parallel; generating tokens one by one takes more GPU.
- English ≈ 4 chars/token; JSON/code 2.2–2.8 chars/token; non-English languages 2×–3× more. Screenshot ≈ 170 tokens per 512×512 tile (source test: 1,000–1,500/screenshot).
- Prompt caching skips system + tools + old messages, reuses saved work, processes new tokens. 75–90% off; 5–10 min; add `prompt_cache_key`.
- Thinking tokens: providers drop old reasoning steps in the next request.
- Batch API: half price, finish within 24h; nightly tests, summarizing records, tagging old threads.
- 195K–200K tokens → doubles per-input spend on the spot.
- Per-user $ cap; rate limits/logs/kill switch; hard cap on provider account. Monitor cached_tokens / prompt_tokens ratio; multi-turn flows under ~60% need fixing.
- Closed: pay per million, zero GPU, storage, image/PDF, prompt caching, lock-in, third-party data rules, forced upgrades when a model retires.
- Hosted open-weight: zero GPU, pay per million, 5×–15× cheaper; run on multiple hosts (e.g. OpenRouter).
- Self-hosted: rent H100/H200/B200 GPUs, run vLLM in VPC, custom LoRA, pay hourly GPU bills; the notes' verdict: use open-weight hosted APIs unless there's a real trigger.

## Scanned pages

Full gallery: [[13-original-handwritten-notes|Original Handwritten Notes]] · [[ai-fundamentals-original.pdf|original PDF]]

**Page 16 — Token cost buckets & caching**

![[page-16.jpg|700]]

**Page 17 — Cost controls & hosting tiers**

![[page-17.jpg|700]]

**Related:** [[05-rag-and-hybrid-search|RAG & Hybrid Search]] · [[06-context-degradation|Context Degradation]] · [[11-kv-cache-and-inference-memory|KV Cache & Inference Memory]] · [[12-formula-cheatsheet|Formula Cheat Sheet]]
