# Level 1 — Fundamentals

Request lifecycle, arrival processes, distributions, queueing theory.

Run it: GitHub **Actions → `01-fundamentals.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L1 --scale quick`.

## E01 — Sequential requests (closed loop, 1 client)

*kind:* `sim` · *variants (3):* `const_20ms`, `exp_20ms`, `lognormal_20ms`

**Hypothesis.** A single client issuing back-to-back requests experiences latency equal to service time and throughput equal to 1/service-time; no queueing occurs.

**Expected outcome.** ok_rps ≈ 1/mean_service (50 rps for 20 ms); p50≈service time; max_queue = 0.

**Design / assumptions.** Closed loop with N=1 and zero think time; the server has 1 worker.

**Primary metrics:** `ok_rps`, `p50_ms`, `p99_ms`

## E02 — Concurrent burst: 1,000 requests arrive at t=0

*kind:* `sim` · *variants (4):* `workers_1`, `workers_10`, `workers_50`, `workers_200`

**Hypothesis.** Makespan and tail latency of a simultaneous burst fall ~linearly with worker count until the burst fits in the pool; the last request waits ≈ N·S/c.

**Expected outcome.** makespan ≈ 1000×20ms/c for small c (20 s, 2 s) but the naive formula UNDER-estimates it increasingly as c grows (straggler effect: c=200 → ≈2× theory, since the last of ~5 random service rounds per worker decides the finish).

**Primary metrics:** `makespan_s`, `makespan_theory_s`, `straggler_factor`, `p99_ms`

## E03 — Fixed-rate traffic sweep vs capacity (ρ = 0.2 … 1.2)

*kind:* `sim` · *variants (7):* `rho_0.20`, `rho_0.50`, `rho_0.80`, `rho_0.90`, `rho_0.95`, `rho_1.00`, `rho_1.20`

**Hypothesis.** Mean latency follows the M/M/c curve: flat at low utilisation, hockey-stick near ρ→1, unbounded for ρ>1.

**Expected outcome.** Simulated mean latency within ~15% of the Erlang-C prediction for ρ ≤ 0.8; goodput saturates at ~500 rps; p99 explodes beyond ρ=1.

**Primary metrics:** `p99_ms`, `good_rps`, `mean_ms`

## E04 — Variable-rate traffic: ramp, sine wave, triangle

*kind:* `sim` · *variants (3):* `ramp_up`, `sine`, `triangle`

**Hypothesis.** Latency tracks instantaneous load with hysteresis: the queue built while ρ>1 drains only after load falls below capacity.

**Expected outcome.** Ramp and triangle profiles produce a queue peak that lags the load peak; a sine wave with mean utilisation 70% still breaks the SLO for a sizeable share of requests because each crest (>500 rps) leaves a backlog that drains slowly (hysteresis).

**Primary metrics:** `p99_ms`, `max_queue`, `good_pct`

## E05 — Request-size variation and head-of-line blocking

*kind:* `sim` · *variants (4):* `uniform_fifo`, `bimodal_fifo`, `bimodal_sjf`, `pareto_fifo`

**Hypothesis.** At equal mean service demand, a size mix with rare very large requests inflates tail latency (head-of-line blocking); shortest-job-first lowers median latency but starves large jobs.

**Expected outcome.** bimodal/pareto p99 ≫ uniform p99 at ρ=0.8; SJF cuts MEAN latency by ~25% (the large jobs wait) but leaves p99 essentially unchanged.

**Primary metrics:** `p50_ms`, `p99_ms`, `mean_ms`

## E06 — Service-time distributions at identical mean

*kind:* `sim` · *variants (5):* `const`, `uniform`, `exp`, `lognormal_cv2`, `pareto_a1.8`

**Hypothesis.** Same mean service time and utilisation, different variability: p99 latency is dominated by the service-time tail (Pollaczek–Khinchine).

**Expected outcome.** p99: const < uniform < exp < {lognormal cv=2, pareto α=1.8} at ρ=0.8. Pareto's signature is not p99 but its huge seed-to-seed variance (infinite variance ⇒ wide CI) and its extreme p99.9.

**Primary metrics:** `p50_ms`, `p99_ms`, `p999_ms`, `mean_ms`

## X01 — Open-loop vs closed-loop load generation under overload

*kind:* `sim` · *variants (2):* `open_750rps`, `closed_750users_think1s`

**Hypothesis.** A closed-loop generator self-throttles (coordinated omission) and hides overload; an open-loop generator keeps arriving and exposes it.

**Expected outcome.** At the same nominal demand (750 rps), open-loop shows unbounded queue growth and SLO collapse; closed-loop plateaus at capacity with bounded latency.

**Primary metrics:** `p99_ms`, `good_pct`, `max_queue`

## X03 — Arrival burstiness at EQUAL mean rate: evenly spaced (k6) vs Poisson vs phase-locked users (Locust-like)

*kind:* `sim` · *variants (6):* `constant_evenly_spaced`, `poisson`, `phase_locked_window_1.0s`, `phase_locked_window_0.5s`, `phase_locked_window_0.25s`, `phase_locked_window_0.1s`

**Hypothesis.** With a bounded queue, shedding is driven by the *shape* of arrivals, not only their mean: evenly spaced arrivals never overflow a queue that Poisson arrivals occasionally do, and phase-locked virtual users — N requests landing in a short window every second — overflow it massively, at exactly the same average rate.

**Expected outcome.** at 300 rps on 8 workers × 20 ms (capacity 400) with a 64-slot queue: constant ≈ 0 % shed < Poisson (small) < clustered(window 0.25 s) ≈ 40 %; shedding falls monotonically as the clustering window widens to 1 s (evenly spread).

**Design / assumptions.** Server = the real mock API's capacity model (E34): 8 workers, Exp(20 ms), 64-slot queue. Mean offered rate 300 rps in every variant.

**Primary metrics:** `rejected_pct`, `p99_ms`, `ok_rps`

