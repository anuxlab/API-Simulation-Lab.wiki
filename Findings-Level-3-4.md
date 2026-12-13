# Findings — Levels 3 & 4 (Distributed Architecture, Resilience & Chaos)

> **Provenance.** Development run at `standard` scale, **3 seeds**, 1-vCPU sandbox (all hypothesis checks passing). These are *not yet* the GitHub-runner numbers: workflows 03 and 04 will commit the authoritative `full`-scale versions under `results/`. Shapes and ratios should reproduce; exact digits will move within the CIs.

---

## Level 3 — Distributed architecture

### F3.1 Load balancing: state-aware beats oblivious by 2× on the tail (E13)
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

## Level 4 — Resilience & chaos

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

### F4.3 ⭐ Retry amplification and metastable failure (E21 — the headline)
30-second capacity dip (500 → 250 rps) at 80 % load; naive server (unbounded queue, no deadlines); clients time out at 500 ms.

| client policy | attempts / request | peak attempts (rps) | recovery after dip | good % |
|---|---|---|---|---|
| **no retries** | 1.0 | 454 | **42.7 s** | 70.0 |
| immediate ×3 | 3.7 | 1,734 | **∞ (never)** | 8.7 |
| fixed 100 ms ×3 | 3.7 | 1,733 | **∞** | 8.7 |
| exponential backoff ×4 | 4.6 | 2,128 | **∞** | 8.7 |
| exp. backoff + **full jitter** ×4 | 4.6 | 2,137 | **∞** | 8.7 |
| backoff+jitter + **retry budget 10 %** | 1.1 | 506 | 97.0 s | 48.1 |
| backoff+jitter + budget + **circuit breaker** | **0.9** | 451 | **0.7 s** | **89.5** |

What this shows:
1. **Every unbudgeted retry policy turned a 30 s dip into a permanent outage** — the system stays overloaded *after the trigger is gone* (metastable failure). Backoff and jitter *alone do not fix it*: they spread retries in time but the aggregate load is the same 4.6×.
2. **Retries without a budget are worse than no retries** (∞ vs 42.7 s).
3. A **budget alone** caps amplification (1.1×) but still recovers more slowly than no retries (97 s vs 43 s) — its 10 % retry traffic is still wasted work on a saturated server.
4. The **breaker is what makes recovery fast**: it stops sending, which sheds load from the server, letting the backlog drain. Result: recovery in **0.7 s** and *better* goodput than doing nothing (89.5 % vs 70 %). `attempts_per_req < 1` because breaker-rejected requests make no attempt at all.

### F4.4 Circuit breakers: protection vs recovery speed (E22)
30 s hard outage, then cold-start at 60 % capacity for 10 s:

| client | calls reaching the dead backend | failure latency (p50) | recovery | good % |
|---|---|---|---|---|
| retries, no breaker | **35,820** | 168 ms | 2 s | 78.1 |
| breaker, open 1 s | 68 | **0 ms** | 0 s | 80.7 |
| breaker, open 5 s | 34 | 0 ms | 3 s | 77.2 |
| breaker, open 30 s | 27 | 0 ms | **21 s** | 66.3 |

A breaker reduces traffic to the failing dependency by **~500–1,000×** and fails in 0 ms instead of 168 ms. The open window is a dial: 30 s keeps the breaker open **21 s after the backend is healthy** (recovery penalty); 1 s probes quickly at the cost of ~2× more calls.

### F4.5 Cascading failure: layers multiply, worker pools protect (E23)
gateway → A (40 workers) → B (database); B slows to 40 % for 30 s.

| configuration | attempts/request (into A) | recovery | good % |
|---|---|---|---|
| retries at both layers (immediate) | 3.7 | **∞** | 8.4 |
| no inner retry, outer retries kept | 3.7 | **∞** | 8.4 |
| backoff + budget at both layers | 1.04 | 60.7 s | 63.0 |
| **breaker at A + budget** | 1.01 | **2.0 s** | **86.9** |
| **shed at A** + short timeouts | 1.3 | 3.3 s | 86.0 |

* Baseline and "no inner retry" are indistinguishable: the **outer** retry layer (3.7× into an unbounded queue) dominates the collapse; inner retries are second-order.
* A's **finite worker pool is an implicit bulkhead**: B's load multiplier stays ≈ 1.3× because at most 40 calls can be in flight. (With a generous 1 s inner timeout, inner retries never even fire — documented in the experiment.)
* Containment = **breaker + budget** or **shedding at the middle tier**.

### F4.6 Recovery time is arithmetic: backlog ÷ spare capacity (E24)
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
