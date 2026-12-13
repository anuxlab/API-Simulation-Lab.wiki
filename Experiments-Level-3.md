# Level 3 — Distributed architecture

Load balancing, fan-out, shared database, caching, stampede, pool sizing.

Run it: GitHub **Actions → `03-distributed-architecture.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L3 --scale quick`.

## E13 — Load-balancing algorithms on 4 identical replicas (high service-time variance)

*kind:* `sim` · *variants (4):* `random`, `rr`, `p2c`, `lc`

**Hypothesis.** State-aware balancing (least-connections, power-of-two-choices) cuts tail latency vs oblivious round-robin/random because it avoids queueing behind long jobs.

**Expected outcome.** p99: lc ≈ p2c < rr < random at ρ=0.85 with lognormal(cv=2) service times.

**Primary metrics:** `p99_ms`, `p50_ms`, `good_pct`

## E14 — Heterogeneous instances (2/4/8/16 workers): capacity-blind vs capacity-aware routing

*kind:* `sim` · *variants (4):* `rr`, `wrr`, `lc`, `ewma`

**Hypothesis.** Capacity-blind round-robin overloads the smallest instance; weighted/least-load/EWMA routing uses the fleet's full capacity.

**Expected outcome.** rr goodput ≪ wrr/lc/ewma at 80% of total capacity.

**Primary metrics:** `good_pct`, `p99_ms`, `timeout_pct`

## E15 — Microservice fan-out: tail-latency amplification and hedged requests

*kind:* `sim` · *variants (5):* `n1`, `n5`, `n20`, `n50`, `n20_hedged_30ms`

**Hypothesis.** A request that waits for N parallel sub-calls inherits the max of N latencies; p99 grows with N even when every leaf is healthy. Hedging the slowest calls recovers most of the loss at small extra load.

**Expected outcome.** p99(N=50) ≫ p99(N=1); hedged N=20 p99 < unhedged N=20 p99.

**Primary metrics:** `p99_ms`, `p50_ms`, `leaf_calls_per_req`

## E16 — Shared-database bottleneck: scaling app replicas does not scale throughput

*kind:* `sim` · *variants (5):* `app_x1`, `app_x2`, `app_x4`, `app_x8`, `app_x8_db2x`

**Hypothesis.** When app instances share a fixed-capacity database, throughput rises with replicas only until the DB saturates; beyond that more replicas add queueing, not capacity.

**Expected outcome.** ok_rps plateaus near DB capacity (500 rps) for 4 and 8 replicas; doubling DB capacity lifts the plateau.

**Primary metrics:** `ok_rps`, `good_rps`, `p99_ms`

## E17 — Cache simulation: hit ratio, DB offload and latency (Zipf popularity, LRU)

*kind:* `sim` · *variants (4):* `cache_0`, `cache_200`, `cache_2000`, `cache_8000`

**Hypothesis.** With skewed (Zipf) key popularity a small LRU cache absorbs most traffic, moving the system from DB-bound to cache-bound.

**Expected outcome.** hit ratio rises with cache size (≈0 → ≈85%); DB load falls proportionally; good% jumps once DB load < DB capacity (500 rps).

**Primary metrics:** `hit_ratio_pct`, `db_rps`, `good_pct`, `p99_ms`

## E18 — Worker-pool sizing with CPU contention (8 cores, I/O-bound handlers)

*kind:* `sim` · *variants (6):* `pool_4`, `pool_8`, `pool_16`, `pool_32`, `pool_64`, `pool_128`

**Hypothesis.** Throughput rises with pool size while workers wait on I/O, peaks once cores saturate, then falls because of context-switch overhead: bigger pools are not always better.

**Expected outcome.** ok_rps(4) < ok_rps(32…64) and ok_rps(128) < peak.

**Design / assumptions.** service = 15 ms I/O wait + 5 ms CPU; CPU part is stretched by busy/cores and a 1%/extra-thread switching tax.

**Primary metrics:** `ok_rps`, `p99_ms`, `util_pct`

## X02 — Cache stampede (thundering herd) on a hot key: none vs single-flight vs stale-while-revalidate

*kind:* `sim` · *variants (3):* `no_protection`, `single_flight`, `stale_while_revalidate`

**Hypothesis.** When a hot key expires, every concurrent request misses and hits the expensive backend at once; coalescing or serving stale data removes the spike.

**Expected outcome.** DB peak load: none (≈80 identical queries per expiry) ≫ single-flight = SWR (1 query); p99: none ≈ several backend calls queued, single-flight ≈ ONE backend call, SWR ≈ cache latency (the refresh is hidden).

**Primary metrics:** `db_peak_rps`, `p99_ms`, `good_pct`

