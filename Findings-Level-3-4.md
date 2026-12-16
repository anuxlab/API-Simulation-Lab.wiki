# Findings — Levels 3 & 4 (Distributed Architecture, Resilience & Failure Simulation)

> **Provenance.** Tables marked **[GH]** are the authoritative **GitHub-runner, `full` scale, 10-seed** results (workflow 12; E21 also with 30 seeds from workflow 13). Unmarked tables come from an earlier development run (3 seeds); their *orderings and mechanisms* were reproduced on GitHub, but absolute whole-run percentages shift with run length — see [[Results-Full-Scale]] and [[Validation-Report-Run-2]] for every experiment's authoritative table.

---

## Level 3 — Distributed architecture

### F3.1 Load balancing: state-aware beats oblivious by 2× on the tail (E13)

![LB and fan-out](images/F10_lb_and_fanout.png)
4 identical replicas, lognormal(cv = 2) service times, ρ = 0.85.

| algorithm | p50 (ms) | p99 (ms) | good % |
|---|---|---|---|
| random | 33.3 | 380 | 99.57 |
| round-robin | 25.4 | 359 | 99.72 |
| **power-of-two-choices** | 14.6 | **183** | 99.90 |
| **least-connections** | **13.4** | **178** | 99.90 |

p2c (sample two, pick the less loaded) is within **3 %** of full least-connections while needing only O(1) state — which is why it is the default in many proxies and service meshes. Oblivious policies queue short requests behind long ones.

### F3.2 Capacity-blind routing wastes half the fleet (E14)
Instances with 2/4/8/16 workers at 80 % of fleet capacity: **round-robin 50.2 % good (49 % timeouts)** vs 100 % for weighted-RR, least-load and EWMA. Round-robin sends 25 % of traffic to an instance that can handle 6.7 %. *Real life:* mixed instance types after a partial rollout, or canaries with different resource limits.

### F3.3 Fan-out amplifies the tail; hedging claws it back (E15)

| fan-out N | p50 (ms) | p99 (ms) | leaf calls / request |
|---|---|---|---|
| 1 | 7.5 | 70 | 1 |
| 5 | 21 | 129 | 5 |
| 20 | 42 | 199 | 20 |
| 50 | 64 | **265** | 50 |
| **20, hedged after 30 ms** | 35 | **69** | **21.2** |

Every leaf is healthy (lognormal, mean 10 ms) yet p99 grows 3.8× from N = 1 to N = 50. **Hedging the slow calls cut p99 by 65 % (199 → 69 ms) for +6 % extra calls** — the "Tail at Scale" result reproduced. *Real life:* search/aggregation services, agent tool fan-out ([[Findings-Agentic-and-Pipelines]] A03), GraphQL resolvers.

### F3.4 More replicas, same throughput (shared database) (E16)

![DB, cache, pool](images/F11_db_cache_pool.png)

| app replicas | ok rps | rejected % |
|---|---|---|
| 1 | 160 | 80.0 |
| 2 | 320 | 60.0 |
| 4 | **497** | 37.7 |
| 8 | **498** | 37.4 |
| 8 + 2× DB connections | **800** | 0 |

Throughput scales linearly until the **database (500 rps)** saturates, then plateaus; the 8-replica fleet has the same throughput as 4 and a *worse* p99 (997 vs 547 ms) because more app workers block on the same DB queue. Doubling the DB lifts the ceiling to the offered 800 rps. *Real life:* "we doubled the pods and nothing changed" — look downstream.

### F3.5 A 200-entry cache turns 0.7 % into 100 % (E17)
Zipf(1.0) over 20,000 keys, 800 rps offered, DB capacity 500 rps:

| cache size | hit ratio | DB load (rps) | good % | p99 (ms) |
|---|---|---|---|---|
| 0 | 0 % | 500 | **0.7** | 990 |
| 200 | 42.6 % | 459 | **100** | 133 |
| 2,000 | 69.2 % | 247 | 100 | 73 |
| 8,000 | 84.0 % | 128 | 100 | 60 |

Skewed popularity means a cache holding 1 % of keys absorbs 43 % of traffic — enough to drop the DB just below saturation and flip the system from collapse to healthy. Past that, a bigger cache buys *headroom and latency*, not availability.

### F3.6 Cache stampede: how the backend's latency shape decides the damage (X02)
A hot key (400 rps) expires every 10 s; the backend query takes a constant 200 ms (capacity 100 rps):

| strategy | DB peak (rps) | p99 (ms) | good % |
|---|---|---|---|
| none | **96** | **407** | 99.2 |
| single-flight (coalescing) | 1 | 102 | 100 |
| stale-while-revalidate | 1 | **1** | 100 |

Single-flight bounds latency to *one* backend call; SWR **hides the refresh entirely**. **Methodology note:** our first version used *exponential* backend latency and showed almost no stampede (peak 22 rps) — the minimum of k concurrent exponential calls finishes in ≈ 0.2/k s, so the herd *self-limits*. Real expensive queries have near-constant latency. *How you model the backend decides whether you see the problem* — a nice example of why [[E34 digital-twin validation|Hybrid-Real-Load-and-Digital-Twin]] matters.

### F3.7 Worker-pool sizing has a peak (E18)
8 cores, I/O-bound handlers (15 ms wait + 5 ms CPU), 900 rps offered, bounded queue:

| pool | 4 | 8 | 16 | 32 | **64** | 128 |
|---|---|---|---|---|---|---|
| ok rps | 200 | 399 | 619 | 805 | **827** | **667** |

Throughput rises while workers hide I/O wait, peaks near 64, then **falls 19 %** at 128 from context-switch/contention overhead. *(First version used a 500-deep queue, which put pools 4–8 on the bufferbloat cliff and obscured the story — a reminder to isolate one mechanism per experiment.)*

---

## Level 4 — Resilience & failure simulation

### F4.1 Retries work exactly as the maths says — when the server is not overloaded (E19)

| per-attempt failure p | no retry | 3 attempts (measured) | theory 1 − p³ | attempts / request |
|---|---|---|---|---|
| 1 % | 98.95 % | 99.98 % | 100.0 % | 1.01 |
| 5 % | 95.01 % | 99.97 % | 99.99 % | 1.05 |
| 20 % | 80.17 % | **99.21 %** | 99.20 % | **1.24** (= 1 + p + p²) |

### F4.2 Timeouts: too short is *worse than a failure*, it is a self-inflicted outage (E20)
ρ = 0.85, heavy-tailed service:

| timeout | timeouts % | wasted responses | goodput (rps) |
|---|---|---|---|
| 40 ms | **24.6** | **12,565** | 321 |
| 80 ms | 7.1 | 3,623 | 396 |
| 160 ms | 1.2 | 593 | 421 |
| 640 ms | 0.0 | 6 | 426 |

At 105 % load with a 500 ms timeout: **no deadline propagation 9.8 % good (goodput 52 rps)** vs **deadline propagation 73.0 % (384 rps)** — a 7.4× rescue by simply not doing work nobody is waiting for. At 85 % load, deadline propagation barely matters (zombies come from *mid-service* tails, which dropping at dequeue cannot prevent).

### F4.3 ⭐ Retry amplification and metastable failure (E21 — the headline) **[GH]**
30-second capacity dip (500 → 250 rps) at 80 % load; naive server (unbounded queue, no deadlines); clients time out at 500 ms. 10 seeds (workflow 12) and **30 seeds** (workflow 13) agree.

![Retry storm: attempts reaching the server](images/F06a_retry_attempts.png)
![Retry storm: goodput never recovers](images/F06b_retry_goodput.png)
![Recovery and amplification summary](images/F06c_retry_summary.png)

| client policy | attempts / request | peak attempts (rps) | recovery after dip (10 seeds) | recovery (30 seeds) | good % (whole run) |
|---|---|---|---|---|---|
| **no retries** | 1.0 | 465 | **42.3 ± 2.2 s** | 42.1 ± 1.0 s | 85.1 |
| immediate ×3 | 3.9 | 1,757 | **∞ (10/10)** | **∞ (30/30)** | 4.3 |
| fixed 100 ms ×3 | 3.9 | 1,749 | **∞** | **∞ (30/30)** | 4.3 |
| exponential backoff ×4 | 4.8 | 2,146 | **∞** | **∞ (30/30)** | 4.3 |
| exp. backoff + **full jitter** ×4 | 4.8 | 2,157 | **∞** | **∞ (30/30)** | 4.3 |
| backoff+jitter + **retry budget 10 %** | 1.0 | 503 | 95.0 ± 4.2 s | 92.5 ± 2.1 s | 74.5 |
| backoff+jitter + budget + **circuit breaker** | **1.0** | 465 | **0.7 ± 0.5 s** | **0.5 ± 0.24 s** | **94.8** |

What this shows:
1. **Every unbudgeted retry policy turned a 30 s dip into a permanent outage in 30 of 30 seeds** — the system stays overloaded *after the trigger is gone* (metastable failure). Backoff and jitter *alone do not fix it*: they spread retries in time but the aggregate load is the same 4.8×.
2. **Retries without a budget are worse than no retries** (∞ vs 42 s).
3. A **budget alone** caps amplification (1.0×) but still recovers more slowly than doing nothing (≈93 s vs 42 s): its retries are still wasted work on a saturated server.
4. The **breaker is what makes recovery fast**: it stops sending, which sheds load from the server so the backlog drains: recovery in **0.5 s** and *better* goodput than no retries (94.8 % vs 85.1 %).

*Real-world echo:* AWS's December 2021 us-east-1 event and Google Cloud's June 2025 incident both involved clients that did not back off adequately — see [[Case-Studies]].

### F4.4 Circuit breakers: protection vs recovery speed (E22) **[GH]**
30 s hard outage, then cold-start at 60 % capacity for 10 s:

![Circuit breaker effect](images/F07_circuit_breaker.png)

| client | calls reaching the dead backend | failure latency (p50) | recovery | good % (whole run) |
|---|---|---|---|---|
| retries, no breaker | **35,758** | 167 ms | 1.9 ± 0.2 s | 89.2 |
| breaker, open 1 s | 67 | **0 ms** | 0.0 s | 90.4 |
| breaker, open 5 s | 33 | 0 ms | 3.4 ± 0.4 s | 88.6 |
| breaker, open 30 s | 26 | 0 ms | **21.5 ± 0.4 s** | 83.2 |

A breaker cuts traffic to the failing dependency by **~500–1,400×** and fails in 0 ms instead of 167 ms. The open window is a dial: 30 s keeps the breaker open **21 s after the backend is healthy**; 1 s probes quickly at ~2× the calls.

### F4.5 Cascading failure: layers multiply, worker pools protect (E23) **[GH]**
gateway → A (40 workers) → B (database); B slows to 40 % for 30 s.

![Cascade containment](images/F08_cascade_containment.png)

| configuration | attempts/request (into A) | recovery | good % (whole run) |
|---|---|---|---|
| retries at both layers (immediate) | 3.85 | **∞** | 4.2 |
| no inner retry, outer retries kept | 3.85 | **∞** | 4.2 |
| backoff + budget at both layers | 1.02 | 60.0 ± 1.2 s | 81.7 |
| **breaker at A + budget** | 1.01 | **1.9 ± 0.2 s** | **93.5** |
| **shed at A** + short timeouts | 1.16 | 3.5 ± 0.4 s | 93.0 |

* Baseline and "no inner retry" are *identical*: the **outer** retry layer (3.85× into an unbounded queue) dominates; inner retries are second-order.
* A's **finite worker pool is an implicit bulkhead**: at most 40 calls can be in flight to B, so B's queue stays short (and with a generous inner timeout, inner retries never fire).
* Containment = **breaker + budget** or **shedding at the middle tier**.

### F4.6 Recovery time is arithmetic: backlog ÷ spare capacity (E24)

![Drain time](images/F12_drain_time.png)
Consumers down 30 s, then restored:

| ρ | backlog at restore | drain time (sim) | theory λT/(μ−λ) |
|---|---|---|---|
| 0.5 | 7.4 k | **29.0 s** | 30 s |
| 0.7 | 10.5 k | **70.0 s** | 70 s |
| 0.9 | 13.5 k | **271 s** | 270 s |
| 0.9 + 2× consumers during catch-up | 13.5 k | **24 s** | – |

Drain time explodes as ρ → 1 (a system at 90 % utilisation needs **9× the outage length** to recover). Temporarily doubling consumers shortened recovery **11×**. *Real life:* incident post-mortems ("why did lag take 4 hours to clear after a 20-minute outage?"), and the justification for keeping ρ ≤ 0.7 on queue consumers.

---

## Level 3–4 playbook (distilled)
1. Prefer **p2c / least-load** balancing; weight by capacity; never round-robin heterogeneous pools.
2. When scaling "doesn't help", find the **shared downstream** that saturated first.
3. Cache the hot 1 %; protect expiry with **single-flight or SWR**; model backend latency honestly.
4. Hedge slow calls on wide fan-outs (cost ≈ +5 %, gain ≈ −65 % p99).
5. **Retries need a budget *and* a breaker.** Backoff+jitter is necessary hygiene, not protection.
6. Propagate deadlines; size timeouts above the real p99 (too short = self-DoS).
7. Keep consumers ≤ 70 % utilised and able to burst 2× for catch-up.
