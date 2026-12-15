# Findings — Levels 5 & 6 (Research & Frontier)

> **Provenance.** Tables marked **[GH]** are the authoritative GitHub-runner, `full` scale, 10-seed results (workflow 12). Where a fault is injected for a fixed duration, whole-run percentages are *diluted* by run length, so those tables also give **fault-window** values (scale-invariant; local `standard` scale, 5 seeds, marked **[window]**). Everything else: development run, 3 seeds; full tables in [[Results-Full-Scale]].

---

## Level 5 — Adaptive control and optimisation

### F5.1 Static limits are right for exactly one capacity (E25) **[GH + window]**
Capacity halves for 60 s (t = 40–100) at 430 rps offered:

![Adaptive vs static limits](images/F13_adaptive_limit.png)

| policy | good % whole run [GH] | good % **inside the dip** [window] | rejected % | p99 (ms) [GH] |
|---|---|---|---|---|
| no limit | 41.7 | **1.0** | 0 | 834 |
| static 450 rps ("tuned for healthy") | 41.8 | **1.0** | 0.1 | 809 |
| static 250 rps ("tuned for the dip") | 56.6 | 45.7 | **41.8** | 517 |
| **adaptive AIMD concurrency limit** | **92.8** | **57.8** | 7.2 | **130** |

`static_450` is *indistinguishable* from "no limit": 450 rps is above the 430 rps offered, so **the limit never engages**. Tuned for the dip, the static limit rejects 42 % of traffic all the time. The AIMD limiter observes latency, shrinks concurrency during the dip and re-expands afterwards: **+36 points** of whole-run goodput over the best static choice and p99 4× lower. *Real life:* Netflix-style concurrency limits; any API whose backend capacity varies.

### F5.2 Gray failure: health checks cannot see "slow" (E26)
One of four replicas becomes 4× slower but keeps answering `/health`:

| routing | good % | timeouts % |
|---|---|---|
| round-robin | 90.8 [GH, diluted] / **75.1 inside the window** | 9.1 [GH] |
| random | 90.8 / 75.2 | 9.1 |
| power-of-two-choices | **100** / 100 | 0 |
| least-connections | **100** / 100 | 0 |
| EWMA-latency | **100** / 100 | 0 (p99 98 ms) |

Oblivious routing keeps sending the sick replica 25 % of traffic and loses **25 % of requests inside the gray-failure window** (9 % of the whole 300 s run). Anything that routes on *observed load or latency* steers around it with no health-check involvement. *Real life:* a bad disk, a throttled VM, a half-failed NIC.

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

![Fairness, autoscale, Pareto](images/F14_fairness_autoscale_pareto.png)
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

![Forecasting](images/F22_forecasting.png)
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

### F6.2 Learned admission control: an honest baseline (E32) **[GH]**
Random spike schedules (held-out); tabular Q-learning on (queue bucket, arrival-rate bucket), 80 training episodes at `full` scale:

| policy | good % | rejected % | p99 (ms) |
|---|---|---|---|
| accept all | 31.5 ± 10.3 | 0 | 866 |
| queue threshold 60 | 74.5 ± 8.0 | 25.5 | 191 |
| token bucket 450 | 72.5 ± 8.2 | 27.5 | 104 |
| AIMD concurrency | 74.4 ± 8.0 | 25.6 | 112 |
| **Q-learning** | **60.7 ± 9.1** | 37.9 | 395 ± 232 |

The agent learns to shed (+29 points over accept-all) and **improves with training** — 45.5 % with 40 episodes (dev run) → **60.7 % with 80 episodes** — but still **trails the tuned heuristics by 12–14 points** and has high variance (p99 CI ±232 ms). A coarse tabular agent is not yet competitive. Open directions: reward shaping, function approximation, model-based RL on the simulator, constrained RL ([[Scaling-Economics-and-Research-Problems]]).

### F6.3 Learned autoscaling (E33) **[GH]**

| policy | good % | worker-seconds | p99 (ms) |
|---|---|---|---|
| static 8 | 32.9 ± 7.2 | 1,280 | 868 |
| static 24 | 100 | 3,840 | 92 |
| reactive | **95.0 ± 4.2** | **2,002** | 535 ± 233 |
| predictive (Holt, short delay) | 95.5 ± 3.9 | 2,243 | 497 ± 250 |
| Q-learning | 78.8 ± **15.0** | 3,594 | 678 ± 236 |

The RL scaler beats under-provisioning and is slightly cheaper than static-24, but is **clearly dominated by plain reactive scaling** (16 points less goodput *and* 80 % more cost) with a very wide CI (±15): it learned to over-provision unreliably. Simple signals are hard to beat.

### F6.3b Digital twin (E34)
Covered in [[Hybrid-Real-Load-and-Digital-Twin]]: p50 within 11.5 %, p95 within 8 %, throughput within 2 % of a real server.

### F6.4 Multi-region failover can be worse than no failover (E35) ⭐ **[GH + window]**
Three regions at 70 % load each; region 1 fails for 70 s (8 s detection delay).

![Failover timelines](images/F09_failover.png)

| strategy | whole run, overall good % [GH] | **inside the outage window** [window]: region-1 users | surviving regions | overall |
|---|---|---|---|---|
| no failover | 93.5 | 6.7 | **100** | 68.9 |
| **failover, no headroom** | **81.7** | 12.1 | **24.3** | **20.2** |
| failover + 40 % headroom | 99.3 | **89.2** | 100 | **96.4** |
| failover + load shedding | 98.3 | 85.0 | 95.4 | 91.9 |

Moving 350 rps onto two survivors at 70 % utilisation puts them at **105 %** — queues grow without bound and **healthy regions fall from 100 % to 24 % good**: the failover *spreads* the outage and leaves the system 49 points worse *inside the window* than doing nothing (and p99 rises 9×, 94 → 859 ms, whole run). Either keep headroom (N+1 / +40 %) or shed at the survivors. *Real life:* the classic "regional failover took down the other region" post-mortem.

### F6.5 Self-healing: each layer buys availability (E36) **[dev, 3 seeds]**
Four instances, random crashes (MTBF ≈ 90 s):

| configuration | good % |
|---|---|
| manual recovery (60 s) | 78.3 |
| auto restart (3 s detect + 8 s restart), no retries | 95.4 |
| + client retries + load-balancer ejection | 98.1 |
| **+ one spare replica (N+1)** | **99.6** |

Automation removes ~80 % of the unavailability, retries + ejection more than half of the rest, a spare most of what remains.

---

## Level 5–6 playbook (distilled)
1. Prefer **adaptive** (AIMD / latency-driven) limits over static numbers when capacity moves.
2. Route on **observed latency/load**; health checks cannot see gray failures.
3. Under overload: priority + shedding beats EDF; always drop expired work.
4. Measure fairness with **per-class outcomes**, not just an index; use DRR + per-tenant bounds, avoid hard quotas that waste capacity.
5. Match forecasters to the provisioning horizon; use robust seasonal medians; don't extrapolate trends far.
6. Treat learned controllers as hypotheses with baselines — report when they lose (they improve with training, but E32/E33 still trail simple heuristics).
7. **Never fail over without headroom or shedding.**
