# Level 5 — Research: adaptive control & optimisation

Adaptive limits, gray failure, EDF, fairness, autoscaling, Pareto search.

Run it: GitHub **Actions → `05-research-optimization.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L5 --scale quick`.

## E25 — Adaptive rate limiting (AIMD concurrency limit) vs static limits when capacity changes

*kind:* `sim` · *variants (4):* `no_limit`, `static_450rps`, `static_250rps`, `adaptive_aimd`

**Hypothesis.** A static limit is right for only one capacity: tuned for the healthy state it fails to protect during degradation; tuned for the degraded state it wastes capacity. An AIMD limiter driven by observed latency tracks capacity without being told.

**Expected outcome.** adaptive: highest good% over the whole run; static_450 collapses in the dip; static_250 rejects ~half of the healthy-period traffic.

**Primary metrics:** `good_pct`, `win_good_pct`, `rejected_pct`, `p99_ms`

## E26 — Gray failure: latency-aware routing when one replica silently degrades (4× slower, still 'healthy')

*kind:* `sim` · *variants (5):* `rr`, `random`, `p2c`, `lc`, `ewma`

**Hypothesis.** Health checks do not see a replica that answers slowly; round-robin keeps sending it 25% of traffic. Routing on observed load or latency (least-connections, EWMA) steers around it.

**Expected outcome.** rr loses a large share of requests; lc/p2c/ewma stay >95% good.

**Primary metrics:** `win_good_pct`, `good_pct`, `p99_ms`, `timeout_pct`

## E27 — Deadline-aware scheduling: FIFO vs priority vs EDF (earliest-deadline-first) at 1.15× load

*kind:* `sim` · *variants (4):* `fifo`, `priority`, `edf`, `edf+drop_expired`

**Hypothesis.** When classes have different deadlines, scheduling by deadline (EDF) wastes the least work; priority protects the critical class but starves others; FIFO misses deadlines for everyone.

**Expected outcome.** EDF (+ expired-work dropping) achieves the highest overall success; priority has the best critical success.

**Primary metrics:** `ok_pct`, `critical_ok_pct`, `normal_ok_pct`, `batch_ok_pct`

## E28 — Multi-tenant fairness: noisy neighbour vs FIFO, DRR fair queueing and per-tenant quotas

*kind:* `sim` · *variants (3):* `fifo`, `drr_fair_queue`, `per_tenant_quota_60rps`

**Hypothesis.** Under FIFO a heavy tenant takes service in proportion to its arrival rate and degrades everyone; deficit-round-robin with per-tenant queue bounds (or quotas) approaches max-min fairness.

**Expected outcome.** Jain index of throughput relative to max-min fair share: drr/quota ≫ fifo; light tenants keep >90% success under drr.

**Primary metrics:** `maxmin_jain`, `light_ok_pct`, `heavy_ok_pct`, `ok_rps`

## E29 — Predictive vs reactive autoscaling (15 s provisioning delay, oscillating demand)

*kind:* `sim` · *variants (4):* `static_low_10`, `static_peak_30`, `reactive`, `predictive_holt`

**Hypothesis.** Because capacity arrives late, reactive scaling is always one step behind a rising load; trend-aware (Holt) prediction scales early, trading a little cost for fewer SLO violations.

**Expected outcome.** predictive good% ≥ reactive good%; both far cheaper than static peak provisioning; static_low violates the SLO at every crest.

**Primary metrics:** `good_pct`, `worker_seconds`, `p99_ms`

## E30 — Multi-objective configuration search: p99 latency × failure rate × cost (Pareto front)

*kind:* `sim` · *variants (16):* `w8_q20_t250`, `w8_q20_t1000`, `w8_q200_t250`, `w8_q200_t1000`, `w10_q20_t250`, `w10_q20_t1000`, `w10_q200_t250`, `w10_q200_t1000`, `w14_q20_t250`, `w14_q20_t1000`, `w14_q200_t250`, `w14_q200_t1000`, `w20_q20_t250`, `w20_q20_t1000`, `w20_q200_t250`, `w20_q200_t1000`

**Hypothesis.** No single (workers, queue cap, timeout) setting is best on all objectives; the set of non-dominated configurations is the real answer and many 'reasonable' settings are strictly dominated.

**Expected outcome.** A Pareto front with ≥2 configurations spanning a cost range; several configurations are dominated.

**Primary metrics:** `p99_ms`, `fail_pct`, `worker_seconds`

