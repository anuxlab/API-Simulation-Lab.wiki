# Level 8 — Agentic AI & data pipelines

LLM rate limits, runaway loops, tool fan-out, poison messages, bulk fetching.

Run it: GitHub **Actions → `09-agentic-and-pipelines.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L8 --scale quick`.

## A01 — Fleet of 60 agents vs an LLM API with RPM + TPM limits: naive retries, backoff, Retry-After, client-side pacing

*kind:* `sim` · *variants (4):* `naive_immediate_retry`, `exp_backoff_jitter`, `retry_after_1s`, `shared_pacer_to_limits`

**Hypothesis.** The provider's limit — not the retry strategy — bounds useful throughput; the strategies differ in how many calls (cost, abuse-detection risk, quota burn) they waste and in the latency tail they pay. Naive retries hit the limit with ~28 calls per task; backoff cuts calls ≥5× but stretches the tail; a shared pacer wastes none.

**Expected outcome.** all strategies complete within ~30% of the same throughput; naive: >90% of calls are 429s; pacer: ~0%; backoff p99 > naive p99 (politeness is paid in latency).

**Design / assumptions.** Provider limits: 10 requests/s and 20k tokens/s (TPM 1.2M). A call uses ~2k tokens × size; generation takes ~3 s × size. 60 agents loop: think 0.2 s → call.

**Primary metrics:** `completed_per_min`, `rate_limited_pct`, `calls_per_task`, `p99_ms`

## A02 — Runaway agent loops and denial-of-wallet: step caps, token budgets, loop detection

*kind:* `analytic` · *variants (5):* `no_guard`, `max_steps_25`, `token_budget_40k`, `loop_detection_8_repeats`, `all_guards`

**Hypothesis.** A small fraction of tasks that never terminate (tool-error loops) can dominate spend. Blunt caps bound the worst case but also kill legitimately long tasks; semantic loop detection removes almost all waste without hurting success.

**Expected outcome.** no guard: ~30% of tokens wasted, worst task ≈ 870k tokens; caps: max cost bounded (~40k) but waste stays ≈17% and success −2.6 pts; loop detection: waste ≈3% with no success loss.

**Design / assumptions.** 5,000 tasks. 97% healthy: steps ~ 3+Geom(p=0.25) (mean ≈ 6.0), success. 3% stuck: agent repeats the same failing tool call with prob 0.99 per step (mean ≈ 100 steps) and never succeeds.
    Each step costs ~1.5k tokens (lognormal). 2% of healthy tasks are legitimately long (≈ 30–60 steps).

**Primary metrics:** `wasted_token_pct`, `cost_per_success_ktok`, `max_task_ktok`, `success_pct`

## A03 — Agent tool fan-out (20 parallel tool calls, heavy-tailed + 5% failing): wait-all vs quorum vs hedging

*kind:* `sim` · *variants (6):* `wait_all_20`, `quorum_18_of_20`, `quorum_16_of_20`, `quorum_14_of_20`, `wait_all_20+hedge_2s`, `quorum_16+hedge_2s`

**Hypothesis.** Strict wait-all makes agent success ≈ 0.95²⁰ ≈ 36% and latency the max of 20 heavy tails. Returning at a quorum with a deadline trades completeness for success and tail latency along a smooth curve; hedging trims the tail further.

**Expected outcome.** success rises and p99 falls as the quorum is relaxed (20→18→16→14 of 20); q16 gives >90% success with p99 >3× lower than wait-all; completeness ≈ quorum/20.

**Primary metrics:** `ok_pct`, `p99_ms`, `completeness_pct`, `p50_ms`

## A04 — Streaming/ETL pipeline: poison messages (in-place retry vs re-queue vs DLQ), sink slowdown, elastic consumers

*kind:* `sim` · *variants (5):* `blocking_retry_in_place`, `requeue_forever`, `dlq_after_3`, `dlq+elastic_by_arrival_rate`, `dlq+elastic_backlog_aware`

**Hypothesis.** Retrying a poison message IN PLACE pins a consumer: a handful of them stall the whole pipeline. Re-queueing forever does not stall FIFO flow but burns spare capacity and inflates latency. A dead-letter queue (DLQ) after N attempts restores flow; elastic consumers shrink the backlog after a sink slowdown.

**Expected outcome.** blocking in-place retry: processed share collapses; re-queue forever: ~100% processed but latency/attempts inflated; DLQ: ≈99.5% processed (0.5% parked) with normal latency; +elastic: smaller backlog peak.

**Design / assumptions.** Events 300/s; consumers 10 × 20 ms (500/s). 0.5% poison messages always fail. Sink slows to 30% speed during t∈[60,120).

**Primary metrics:** `processed_pct`, `dlq_pct`, `attempts_per_req`, `p99_ms`, `max_queue`

## A05 — Bulk data fetching under an API quota: page size × parallelism × retry discipline

*kind:* `sim` · *variants (6):* `page100_c1`, `page100_c8`, `page100_c64`, `page1000_c8`, `page1000_c64`, `page100_c64_no_backoff`

**Hypothesis.** Under a request-rate quota, throughput is bought with page size, not parallelism: bigger pages cut the number of requests; excess parallelism just buys 429s; retry discipline decides whether the quota is wasted.

**Expected outcome.** 100k records: (100/page, 1 worker) slowest; (1000/page, 8) fastest; (100, 64) hits the quota and wastes calls; no-backoff retries inflate attempts.

**Design / assumptions.** API quota 50 req/s (burst 50). Latency = 30 ms + 0.2 ms/record. 100,000 records to fetch.

**Primary metrics:** `completion_s`, `records_per_s`, `rate_limited_pct`, `attempts_per_page`

