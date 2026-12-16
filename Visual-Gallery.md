# Visual Gallery — API Bottlenecks and Failures at a Glance

All plots are generated from the **GitHub-runner results** (`full` scale, 10 seeds; workflow 12) by `tools/make_figures.py`; the arrival-process and digital-twin figures use the real k6/Locust/stdlib measurements of workflow 10. Each entry: *what you see → why it happens → what to do*.

## 1. The queueing foundation

![Hockey stick](images/F01_hockey_stick.png)
**Latency is a hockey stick.** The simulator tracks Erlang-C within 0.2–1.5 % (left); past ρ = 1 goodput collapses (right). *Do:* autoscale at ρ ≈ 0.7; watch variance, which widens before the mean moves.

![Bufferbloat cliff](images/F03_bufferbloat_cliff.png)
**Queue size has a cliff.** At q = 1000 the wait (2 s) equals the client timeout and goodput drops from 76 % to 0.7 %. *Do:* bound queues by *time*: `queue ≲ 0.25 × timeout × throughput`.

![Open vs closed](images/F05_open_vs_closed.png)
**Your load generator can hide an outage.** Same throughput, 120× different p99. *Do:* use open-model arrival (k6 `constant-arrival-rate`).

## 2. Spikes, disciplines, backpressure

![Spike recovery](images/F02_spike_recovery.png)
**A 6-second spike → 38 s of zero goodput** with an unbounded queue (zombie work). *Do:* bounded queue, drop expired work.

![Queue discipline](images/F04_queue_discipline.png)
**The discipline chooses who fails.** FIFO fails everyone; LIFO and queue-delay caps save ~⅔; priority saves critical traffic and starves the rest.

```mermaid
flowchart LR
  subgraph Overload["1.5× overload"]
    F["FIFO → <2 % of every class"]
    L["LIFO / queue-timeout → ≈66 % of every class"]
    P["Priority → critical 100 %, batch 0 %"]
  end
```

## 3. Retries, breakers, cascades — the metastable family

![Retry attempts](images/F06a_retry_attempts.png)
![Retry goodput](images/F06b_retry_goodput.png)
**Positive feedback.** After a 30-second capacity dip, retry policies amplify load 3.9–4.8× and the system never recovers (30/30 seeds) — even with exponential backoff and full jitter.

```mermaid
flowchart LR
  D["capacity dip"] --> TO["timeouts"] --> RT["retries"] --> LD["more load"] --> Q["queue fills with zombie work"] --> TO
  X["trigger removed"] -. "loop keeps running:<br/>METASTABLE" .-> Q
  B["budget + breaker"] -- "cuts the loop" --> RT
  style B fill:#cdeccd,stroke:#009E73
```

![Retry summary](images/F06c_retry_summary.png)
![Circuit breaker](images/F07_circuit_breaker.png)
![Cascade](images/F08_cascade_containment.png)
**Containment.** Breaker + budget recover in 0.5–1.9 s where unprotected configurations never recover; shedding at the middle tier works equally well (3.5 s).

## 4. Distributed architecture

![LB and fan-out](images/F10_lb_and_fanout.png)
**Power-of-two-choices ≈ least-connections (2× better p99 than round-robin); fan-out amplifies the tail; hedging cuts p99 by 65 % for +6 % calls.**

![DB, cache, pool](images/F11_db_cache_pool.png)
**Scale-out stops at the shared database; a 200-entry cache flips 0.7 % → 100 %; worker pools have a peak.**

![Failover](images/F09_failover.png)
**Failover without headroom spreads the outage.** Inside the outage window healthy regions fall from 100 % to 24 % good.

```mermaid
flowchart TD
  R1["Region 1 down"] --> T["its 350 rps move to survivors"]
  T --> S["survivors: 70 % + 35 % = 105 % utilisation"]
  S --> Q["queues grow without bound"] --> H["healthy regions fail too"]
  T -. "with +40 % headroom or shedding" .-> OK["survivors stay <85 % → region-1 users 89 % good"]
  style H fill:#f7c6c6,stroke:#d55e00
  style OK fill:#cdeccd,stroke:#009E73
```

## 5. Recovery, adaptation, fairness, cost

![Drain time](images/F12_drain_time.png)
**Recovery is arithmetic:** backlog ÷ spare capacity (theory and simulation agree to within 3 %); temporarily doubling consumers recovers 11× faster.

![Adaptive limit](images/F13_adaptive_limit.png)
![Fairness, autoscale, Pareto](images/F14_fairness_autoscale_pareto.png)
**Adaptive limits, honest fairness and the Pareto front.** FIFO's fairness index reads 0.996 while 17 % of good tenants fail.

![Forecasting](images/F22_forecasting.png)

## 6. Security and abuse

![Security](images/F15_security.png)
**Judge every defence by what it does to legitimate users.** Lockout rejects 77 % of legitimate logins; request-count limits do nothing against expensive queries; local token verification keeps availability *and* limits leakage.

```mermaid
flowchart TD
  A["Abusive traffic"] --> Q{"Dominant resource?"}
  Q -- "requests" --> RL["per-token / per-account / reputation limits<br/>(not per-IP alone)"]
  Q -- "cost per request" --> CL["cost-based limits + complexity caps"]
  Q -- "connections" --> TO["read timeouts · per-IP caps · async front-end"]
  Q -- "cache misses" --> CK["canonical cache keys · miss budgets"]
  Q -- "object access" --> AZ["object-level authorisation + enumeration detector"]
```

## 7. Agentic AI and data pipelines

![Agentic](images/F16_agentic.png)
**Pace, budget, quorum, DLQ, backlog-aware scaling.** Naive agents make 28.5 calls per task against a quota; repetition detection removes ~90 % of runaway-token waste with no loss of success; a rate-based autoscaler is blind to a slow sink.

```mermaid
flowchart LR
  AG["Agent / pipeline"] --> G{"Guards"}
  G --> P["Pacer (RPM + TPM)"] --> API["LLM / tool API"]
  G --> B["Budgets: steps · tokens · time · spend"]
  G --> R["Repetition detector"]
  API -- "429 + Retry-After" --> P
  API --> F{"fan-out?"} -- "quorum + deadline + hedge" --> AG
```

## 8. Reality check: the simulator vs real servers

![Digital twin](images/F17_digital_twin.png)
![Generator burstiness](images/F18_generator_burstiness.png)
**Same server, same mean load, different generators.** k6 and a Poisson generator agree; Locust's phase-locked users shed 46 % (server-confirmed); the simulator reproduces it (X03: 43 % at a 0.25 s clustering window); after de-synchronisation Locust agrees again, but a single process under-delivers load at ≥ 460 rps (middle panel). With the right arrival model and the *delivered* load, the digital twin validates for all three tools.

![Scale benchmark](images/F19_scale_benchmark.png)
*Two independent GitHub runs: 10 M requests in 116–120 s; 1 M varies 6–9 s with runner hardware; memory flat at 18 MB.*

## 9. Growth economics

![USL scaling](images/F20_scaling_usl.png)
![Cost split](images/F21_cost_bandwidth.png)
**Every architecture has a growth ceiling; bandwidth dominates the bill** — see [[Scaling-Economics-and-Research-Problems]].

## 10. Symptom → experiment → fix

```mermaid
flowchart TD
  S1["p99 up, p50 fine"] --> E1["E05/E06 · isolate heavy requests, bulkheads"]
  S2["latency cliff at X rps"] --> E2["E03/E09 · ρ ≤ 0.7, bounded queue"]
  S3["incident outlasts trigger"] --> E3["E21/E23 · budget + breaker, kill switch"]
  S4["more pods, same throughput"] --> E4["E16/E37 · shared bottleneck, USL ceiling"]
  S5["one tenant/bot hurts all"] --> E5["E28/S01/S02 · fair queue, cost limits"]
  S6["agents spam 429 / big bill"] --> E6["A01/A02 · pacer, repetition guard"]
  S7["lag never clears"] --> E7["A04/E24 · DLQ, backlog-aware scaling"]
  S8["failover hurt healthy regions"] --> E8["E35 · headroom or shed"]
```
