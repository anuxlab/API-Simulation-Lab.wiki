# Findings — Levels 5 & 6 (Research & Frontier)

> **Provenance.** Development run, `standard` scale, 3 seeds, sandbox. Authoritative `full`-scale tables will be committed by workflows 05 and 06.

---

## Level 5 — Adaptive control and optimisation

### F5.1 Static limits are right for exactly one capacity (E25)
Capacity halves for 60 s (t = 40–100) at 430 rps offered; limiter variants:

| policy | good % | rejected % | p99 (ms) |
|---|---|---|---|
| no limit | 22.5 | 0 | 646 |
| static 450 rps ("tuned for healthy") | **22.5** | 0 | 646 |
| static 250 rps ("tuned for the dip") | 54.2 | **41.9** | 572 |
| **adaptive AIMD concurrency limit** | **85.7** | 14.3 | **153** |

Note `static_450` is *bit-identical* to "no limit": 450 rps is above the 430 rps offered, so **the limit never engages — it protects against a threat that is not the one that arrives**. Tuned for the dip, the static limit rejects 42 % of traffic all the time. The AIMD limiter observes latency, shrinks concurrency during the dip and re-expands afterwards: **+31 points of goodput** over the best static choice and p99 3.7× lower. *Real life:* Netflix-style concurrency limits; any API whose backend capacity varies (noisy neighbours, GC, failover, DB compaction).

### F5.2 Gray failure: health checks cannot see "slow" (E26)
One of four replicas becomes 4× slower but keeps answering `/health`:

| routing | good % | timeouts % |
|---|---|---|
| round-robin | 81.4 | **18.4** |
| random | 81.7 | 17.9 |
| power-of-two-choices | **100** | 0 |
| least-connections | **100** | 0 |
| EWMA-latency | **100** | 0 (p99 102 ms) |

Oblivious routing keeps sending the sick replica 25 % of traffic and loses 18 % of requests. Anything that routes on *observed load or latency* steers around it with no health-check involvement. *Real life:* a bad disk, a throttled VM, a half-failed NIC.

### F5.3 Deadline scheduling: EDF is optimal until it isn't (E27)
Classes with 0.2 s / 1 s / 5 s deadlines at 1.15× load:

| discipline | overall ok % | critical | normal | batch |
|---|---|---|---|---|
| FIFO | 11.3 | 0.9 | 5.2 | 27.1 |
| strict priority | **71.6** | **100** | **100** | 5.1 |
| EDF | 10.5 | 11.9 | 11.5 | 8.1 |
| **EDF + drop-expired** | 41.0 | 42.1 | 41.9 | 38.8 |

EDF *without* dropping expired work **collapses like FIFO** (the classic EDF "domino effect": under overload it keeps serving the request closest to — or past — its deadline). Dropping expired work rescues it (41 %), but **strict priority wins on total goodput here (71.6 %)** because it sacrifices the cheap-to-lose class entirely. EDF shines when load is feasible; priority + shedding wins when it is not.

### F5.4 Fairness: the index can hide the harm (E28)
Heavy tenant = 70 % of 600 rps demand, nine light tenants; capacity 500:

| policy | light tenants ok % | heavy ok % | total ok rps | max-min Jain |
|---|---|---|---|---|
| FIFO (global bound) | **82.7** | 83.0 | 498 | **0.996** |
| **DRR fair queueing + per-tenant bound** | **99.97** | 75.5 | 497 | 1.000 |
| per-tenant quota 60 rps | 99.98 | 14.3 | **240** | 0.934 |

* FIFO's Jain index is 0.996 — "almost perfectly fair" — **while 17 % of well-behaved users' requests fail**. Aggregated indices can hide a precisely-targeted harm; report the *light-tenant success rate* too.
* DRR gives the light tenants their full demand and the heavy tenant what is left: same total throughput (497 rps), max-min fairness.
* Static quotas are **non-work-conserving**: throughput halves (240 rps) because unused quota is wasted.

### F5.5 Autoscaling: prediction buys SLO at ~10 % cost (E29)

| policy | good % | worker-seconds | p99 (ms) |
|---|---|---|---|
| static 10 | 34.3 | 4,800 | 712 |
| static 30 (peak) | **100** | **14,400** | 93 |
| reactive | 93.7 | 6,843 | 874 |
| **predictive (Holt)** | **96.7** | 7,530 | 654 |

Both autoscalers deliver ≥ 94 % goodput for **≈ 50 % of peak-provisioning cost**; trend-aware prediction adds +3 points for +10 % cost and cuts p99 by 25 %, because 15 s of provisioning delay makes a *reactive* scaler permanently one step late. (See F6.1: Holt extrapolation is only safe at *short* horizons.)

### F5.6 There is no "best" configuration, only a Pareto front (E30)
16 configurations (workers × queue cap × timeout) on bursty load; objectives p99, failure rate, cost: **8 of 16 are non-dominated; the other 8 are strictly worse** on every objective than some alternative. Longer timeouts (1 s) dominate nearly everywhere on this workload; shorter timeouts survive only with the largest pool. *Practice:* choose from the front by business priority instead of tuning one number.

---

## Level 6 — Frontier

### F6.1 Forecasting: trend extrapolation can be *worse than naive* (E31)
Seasonal + trending + bursty request rate; mean absolute % error (5 seeds):

| predictor | MAPE h = 1 | MAPE h = 30 |
|---|---|---|
| naive (last value) | 9.3 | 27.5 |
| moving average (10) | 9.8 | 28.6 |
| EWMA | 8.4 | 27.6 |
| **Holt (trend)** | **8.3** | **41.4 ✗** |
| seasonal naive (copy last cycle) | 12.7 | 12.7 ± 2.2 |
| seasonal + level correction | 10.3 | 14.1 ± 4.4 |
| **seasonal median of last 3 cycles** | 11.1 | **10.9 ± 1.5** |

* At h = 1 simple smoothers (EWMA/Holt) are best; at h = 30 **Holt is 50 % worse than doing nothing** — extrapolating a local trend across a peak overshoots.
* Seasonal predictors halve the error at long horizons, but copying one previous cycle **echoes past bursts** (wide CI ±2.2…4.4); the **median over three cycles** is both more accurate and more stable.
* *Real life:* choose the predictor to match the **provisioning delay** (horizon), not the algorithm's sophistication.

### F6.2 Learned admission control: an honest baseline (E32)
Random spike schedules (held-out); tabular Q-learning on (queue bucket, arrival-rate bucket):

| policy | good % | rejected % | p99 (ms) |
|---|---|---|---|
| accept all | 24.9 | 0 | 820 |
| queue threshold 60 | 69.3 | 30.7 | 194 |
| token bucket 450 | 67.4 | 32.5 | 109 |
| AIMD concurrency | 69.2 | 30.8 | 113 |
| **Q-learning** | **45.5** | 48.3 | 634 |

The agent learns to shed (+20 points over accept-all) but **over-rejects and trails every hand-tuned heuristic by ~24 points**. We report it *as is*: a coarse tabular agent with 40 training episodes is not competitive. Open directions: reward shaping, function approximation, model-based RL on the simulator, constrained RL ([[Roadmap-and-Research-Directions]]).

### F6.3 Learned autoscaling (E33)

| policy | good % | worker-seconds | p99 (ms) |
|---|---|---|---|
| static 8 | 38.4 | 1,280 | 868 |
| static 24 | 100 | 3,840 | 93 |
| reactive | 95.4 | **1,898** | 426 |
| predictive (Holt, short delay) | 95.4 | 2,078 | 426 |
| Q-learning | 90.9 | 3,476 | 577 |

The RL scaler beats under-provisioning and is cheaper than static-24, but **is dominated by plain reactive scaling** (worse goodput *and* 83 % more cost): it learned to over-provision. Good news for practitioners: simple signals are hard to beat.

### F6.3b Digital twin (E34)
Covered in [[Hybrid-Real-Load-and-Digital-Twin]]: p50 within 11.5 %, p95 within 8 %, throughput within 2 % of a real server.

### F6.4 Multi-region failover can be worse than no failover (E35) ⭐
Three regions at 70 % load each; region 1 fails for 70 s (8 s detection delay):

| strategy | region-1 users good % | other regions good % | overall good % | p99 (ms) |
|---|---|---|---|---|
| no failover | 61.1 | 100 | 87.0 | 94 |
| **failover, no headroom** | 61.4 | **60.7** | **61.0** | **928** |
| failover + 40 % headroom | **95.5** | 100 | **98.5** | 135 |
| failover + load shedding | 93.8 | 98.0 | 96.6 | 236 |

Moving 350 rps onto two survivors at 70 % utilisation puts them at **105 %** — queues grow without bound and **everyone** fails: the failover *spreads* the outage to healthy regions and is **26 points worse overall than doing nothing**. Either keep headroom (N+1 / +40 %) or shed at the survivors. *Real life:* the classic "regional failover took down the other region" post-mortem.

### F6.5 Self-healing: each layer buys availability (E36)
Four instances, random crashes (MTBF ≈ 90 s):

| configuration | good % |
|---|---|
| manual recovery (60 s) | 78.3 |
| auto restart (3 s detect + 8 s restart), no retries | 95.4 |
| + client retries + load-balancer ejection | 98.1 |
| **+ one spare replica (N+1)** | **99.6** |

Roughly: automation removes 80 % of the unavailability, retries+ejection half of the rest, a spare most of what remains — each step is cheap relative to the last.

---

## Level 5–6 playbook (distilled)
1. Prefer **adaptive** (AIMD / latency-driven) limits over static numbers when capacity moves.
2. Route on **observed latency/load**; health checks cannot see gray failures.
3. Under overload: priority + shedding beats EDF; always drop expired work.
4. Measure fairness with **per-class outcomes**, not just an index; use DRR + per-tenant bounds, avoid hard quotas that waste capacity.
5. Match forecasters to the provisioning horizon; use robust seasonal medians; don't extrapolate trends far.
6. Treat learned controllers as hypotheses with baselines — report when they lose.
7. **Never fail over without headroom or shedding.**
