# Production Playbook — from results to configuration and runbooks

A decision guide that maps **symptoms → experiments → mitigations**, with starting-point numbers. Always calibrate with your own measurements ([[Hybrid-Real-Load-and-Digital-Twin]]).

## 1. Symptom → likely cause → experiment

| Symptom | Likely cause | Run | First mitigation |
|---|---|---|---|
| p99 explodes while p50 is fine | high service-time variance, head-of-line blocking | E05, E06 | isolate heavy endpoints; cap sizes |
| Latency fine, then cliff at ~X rps | ρ → 1 | E03 | autoscale at ρ ≈ 0.7; add admission control |
| Throughput flat, users complain | goodput collapse (zombie work) | E07, E08, E09 | bound queues; drop expired work |
| "We doubled pods and nothing changed" | shared downstream saturated | E16 | scale/pool the DB; cache |
| A short incident lasts 10× longer | retry storm / backlog / metastability | E21, E24 | retry budget + breaker; consumer catch-up |
| One dependency slowdown takes everything down | cascading failure, blocked workers | E23 | timeouts + breaker + shed at middle tier; bulkheads |
| One bad node hurts 25 % of requests | gray failure | E26 | latency-aware routing, outlier ejection |
| Regional failover made it worse | no headroom | E35 | N+1 / shed at survivors |
| One tenant ruins everyone's day | no isolation | E28 | DRR/fair queue + per-tenant queue bounds |
| 429 storms from agents | quota-blind retries | A01 | shared pacer, Retry-After + jitter |
| Surprise LLM bill | runaway loop | A02 | step/token/time budgets + loop detection |
| Consumer lag never recovers | poison message / blind autoscaler | A04 | DLQ, bounded retries, backlog-aware scaling |
| Login endpoint melts / users locked out | credential stuffing, lockout DoS | S01 | layered reputation + soft lockout |
| DB melts under "normal" GET traffic | cache busting / enumeration | S04, S05 | canonical cache keys; authz + detector |

## 2. Sizing rules of thumb (from the experiments)

* **Utilisation target:** ≤ 70–80 % for request/response; ≤ 70 % for queue consumers (so a 20-min outage drains in ~45 min — E24).
* **Queue bound:** `qcap ≤ 0.25 × timeout × throughput`; keep a tiny buffer (≥ 10) to absorb micro-bursts (E09).
* **Timeouts:** above the real p99 of the dependency (≥ 2×), below the caller's SLO; propagate deadlines (E20).
* **Retries:** ≤ 2–3 attempts; exponential backoff + **full jitter**; **budget ≈ 10 %** of requests; **breaker** per dependency (E21–E23).
* **Breaker open window:** 1–5 s (longer delays recovery by the same amount — E22).
* **Worker pool:** find the knee (E18); beyond it throughput *falls*.
* **Hedging:** hedge at ≈ p95 for wide fan-outs (≈ +5 % calls, −65 % p99 — E15).
* **Failover headroom:** survivors must stay < 85 % after absorbing the failed region's load (E35).
* **Autoscaling signals:** arrival rate *and* queue age/backlog; predictors matched to provisioning delay (E29, E31, A04).
* **Agents:** pace to RPM *and* TPM at ~90 %; cap steps, tokens, wall-clock and spend; quorum for fan-out (A01–A03).

## 3. A reference "overload-safe" client/server configuration

```
Client                                      Server / gateway
──────                                      ────────────────
timeout           = 2 × dependency p99      concurrency limit  = AIMD (latency-driven)
retries           = ≤3, backoff+full jitter queue discipline   = LIFO or FIFO + queue-delay cap
retry budget      = 10 % of requests        queue bound        = ≤ 0.25 × timeout × throughput
circuit breaker   = 50 % errors / 20 calls, drop expired work  = yes (deadline propagation)
                    open 1–5 s, probe 3      admission          = priority-aware shed (429/503 + Retry-After)
hedge (fan-out)   = at ~p95                  per-tenant bounds  = DRR fair queue
deadline header   = propagate                cache              = canonical keys + single-flight/SWR
```

## 4. Runbook snippets

**"Latency up, errors up, retries up" (suspected retry storm)**
1. Check `attempts/request` (or retry ratio) — > 1.3 means amplification.
2. Disable or reduce client retries (feature flag) *before* adding capacity.
3. Enable shedding / reduce concurrency at the edge; verify queue age falls.
4. After recovery, drain backlog with temporary consumer scale-up (2× rule of thumb — E24).
5. Post-incident: add a budget and a breaker; add an experiment to your suite that reproduces it.

**"Failover just triggered, other region degrading"**
1. Shed low-priority traffic at survivors immediately; raise capacity; consider failing *back*.
2. Review headroom policy (E35).

**"LLM bill spiking"**
1. Find tasks with unusual steps/tokens; kill by budget.
2. Turn on repetition detection; alert on tokens/min and calls/task.
3. Check for 429 storms (calls/task ≫ 1).

## 5. Using the lab as a regression suite
Treat each experiment's checks as *design assertions about your policies*. Copy a scenario, plug in your calibrated numbers (E34 method), and run it in CI: if a future change makes "budget+breaker recovers in < 5 s" false, you find out before production does.
