# Findings — Agentic AI & Data Pipelines (Level 8)

> **Provenance.** Re-verified against the **GitHub-runner `full` scale (10 seeds)** results of workflow 12; A04 moved materially and is updated below, others agree with the earlier development run. Token costs, loop probabilities and quotas are **illustrative parameters**, not measurements of any provider. Full tables: [[Results-Full-Scale]].

![Agentic summary](images/F16_agentic.png)

AI agents are *API clients with unusual properties*: they loop, fan out, retry on their own, act in parallel, and have **no natural brake** — and the APIs they call (LLMs, tools, SaaS) enforce **multi-dimensional quotas** (requests *and* tokens per minute).

---

## A01 — A fleet of agents against an LLM API with RPM + TPM limits
Provider: 10 requests/s and 20 k tokens/s; rejected calls still count against the request limit. 60 agents loop (think 0.2 s → call).

| strategy | tasks completed / min | calls that were 429 | calls per task | p99 (s) |
|---|---|---|---|---|
| naive retry (every ~RTT) | **578** | **98.3 %** | **28.5** | 13.5 |
| exponential backoff + jitter | 577 | 65.4 % | **2.8** | **42.2** |
| retry after ~1 s | 577 | 79.7 % | 4.8 | 18.9 |
| **shared client-side pacer** at 90 % of limits | 439 | **0.0 %** | **1.0** | 17.6 |

* **The provider's limit — not the strategy — bounds throughput** (all retrying strategies ≈ 577/min ≈ 96 % of 600).
* Naive retries get there by making **28.5 calls per task, 98 % of them 429s**: wasted cost, log noise, and — in real life — abuse-detection and ban risk.
* **Politeness is paid in tail latency:** backoff cuts calls 10× but triples p99 (13.5 → 42.2 s) because agents idle while quota is free.
* A **pacer** (shape requests to the limits, delay instead of reject) wastes nothing and is predictable; here its 10 % safety margin plus conservative token accounting leaves ~24 % of throughput on the table — tune the margin.

## A02 — Runaway loops and denial-of-wallet
5,000 tasks; 3 % get stuck in a tool-error loop (mean ≈ 100 steps, never succeed); 2 % of healthy tasks are legitimately long (30–60 steps).

| guard | tokens wasted | max single task (k tokens) | success |
|---|---|---|---|
| none | **32.1 %** | **867** | 96.9 % |
| max 25 steps | 17.1 % | 41 | 94.6 % |
| token budget 40 k | 18.0 % | 40 | 94.8 % |
| **loop detection (8 repeats)** | **3.2 %** | 87 | **96.9 %** |
| all guards | 11.8 % | 40 | 94.6 % |

A **3 % tail of stuck tasks burns ~⅓ of the bill**, with a single runaway task costing ~50× a typical task (867 k vs ≈ 15 k tokens). **Blunt caps bound the worst case but also kill legitimate long tasks** (−2.3 points of success) and still waste 17 %. **Semantic loop detection removes ~90 % of the waste with no success loss.** Layering both gives the best tail bound. *Real life:* cap spend per task *and* detect repetition; alert on token burn rate.

## A03 — Agent tool fan-out: wait-all vs quorum vs hedging
20 parallel tool calls per step, lognormal(mean 1 s, cv 2), 5 % failing; 5 s deadline.

| strategy | step success | p50 (s) | p99 (s) | completeness |
|---|---|---|---|---|
| wait for all 20 | **31.6 %** | 4.3 | **13.9** | 94.7 % |
| quorum 18/20 | 78.3 % | 2.2 | 4.8 | 88.6 % |
| **quorum 16/20** | **97.1 %** | 1.4 | **4.1** | 79.9 % |
| quorum 14/20 | 99.0 % | 0.9 | 2.5 | 70.0 % |
| wait-all + hedge 2 s | 35.4 % | 2.6 | 6.2 | 95.1 % |
| quorum 16 + hedge 2 s | **98.4 %** | 1.4 | **2.8** | 80.0 % |

Strict wait-all makes a step succeed with probability ≈ 0.95²⁰ ≈ 36 % (31.6 % measured) — **brittle by construction**. Relaxing to a quorum trades *completeness* for *success and latency* along a smooth curve; q16 gives 97 % success at **3.4× lower p99**. Hedging trims the tail further. *Design question for agent builders:* how many tool results does the next reasoning step actually need?

## A04 — Streaming/ETL pipeline: poison messages and sink slowdown
300 events/s; 10 consumers (500/s); 0.5 % poison messages; sink slows to 30 % for 60 s.

| strategy | processed | attempts / msg | p99 | max backlog |
|---|---|---|---|---|
| **retry in place** (consumer pinned on the message) | **2.0 %** | 1.0 | 328 s | 141,201 |
| re-queue forever | 98.8 % | **1.5** | 30.5 s | 9,735 |
| **DLQ after 3 attempts** | 99.5 % (0.5 % parked) | 1.0 | 28.7 s | 9,090 |
| DLQ + elastic consumers, **sized by arrival rate** | 99.5 % | 1.0 | 28.7 s | **9,090** *(identical to static)* |
| DLQ + elastic consumers, **backlog-aware** | 99.5 % | 1.0 | **6.6 s** | **2,250** (−75 %) |

* **Retry-in-place stalls the whole pipeline:** ten poison messages pin all ten consumers (2.0 % processed; backlog 141 k messages).
* **Re-queue forever doesn't stall but wastes ~33 % of server work (1.5 attempts/message)** on messages that can never succeed (attempts/msg 1.4) and inflates tail latency.
* **A DLQ restores flow** and parks 0.5 % for humans.
* ⭐ **The arrival-rate autoscaler is *blind* to a degraded sink:** arrivals haven't changed (300/s), so "needed workers = rate × nominal service time" stays at 9 — the result is *bit-identical* to no autoscaler. A **backlog-aware** scaler sees the queue and cuts the backlog peak 75 % and p99 from 28.7 s to 6.6 s. *Real life:* Kafka consumer lag, SQS depth, Celery queues.

## A05 — Bulk paginated fetching under an API quota
100,000 records; quota 50 req/s; latency 30 ms + 0.2 ms/record.

| page size × workers | completion (s) | records/s | 429 % | attempts / page |
|---|---|---|---|---|
| 100 × 1 | 50.0 | 2,000 | 0 | 1.0 |
| 100 × 8 | 21.1 | 4,753 | 31.5 | 1.5 |
| 100 × 64 | 22.0 | 4,543 | 65.8 | 2.9 |
| **1000 × 8** | **3.0** | **33,411** | 0 | 1.0 |
| 1000 × 64 | 1.8 | 57,170 | 47.7 | 1.9 |
| 100 × 64, **no backoff** | **19.1** | 5,241 | **97.6** | **41.9** |

* Under a *request* quota, **throughput is bought with page size, not parallelism**: 10× bigger pages (8 workers) are **7× faster** with **zero** 429s; going from 8 to 64 workers at page 100 buys nothing (22.0 vs 21.1 s) and doubles the 429s.
* ⭐ **The selfish optimum:** without backoff, a lone client finishes *sooner* (19.1 s vs 22.0 s) by hammering the quota — **42 attempts per page, 97.6 % rejected**. It is individually rational and collectively destructive (a fleet of such clients is a retry storm), which is exactly why providers add penalties and why politeness has to be engineered in.

---

## Level 8 playbook (distilled)
1. **Pace, don't hammer:** shared client-side limiter sized to *both* RPM and TPM; Retry-After + jitter as fallback.
2. **Budget everything an agent can loop on:** steps, tokens, wall-clock, spend; add *semantic* repetition detection.
3. **Fan-out with quorum + deadline + hedge;** decide how many results the next step needs.
4. **Pipelines need a DLQ, a bounded retry count, and backlog-aware autoscaling.**
5. **Fetch in big pages** before adding concurrency; never retry without backoff.
6. Monitor *calls per task*, *429 ratio*, *tokens per successful task*, *consumer lag* — not just throughput.
