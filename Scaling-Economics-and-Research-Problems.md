# Scaling, Bandwidth Cost and Open Research Problems

More users means more requests, more bytes, more tokens — and a bill that grows with all three. The engineering goal is not "handle N times the load" but **"deliver N times the *good* requests at a sub-linear cost, while staying inside the limits we haven't discovered yet."** This chapter combines the lab's evidence (E37, E29, E16–E18, A01–A05) with a catalogue of open problems.

## 1. Four curves that decide whether growth is survivable

```mermaid
flowchart LR
  U["Users ×G"] --> L["Load ×G<br/>(requests/s)"]
  U --> B["Bytes ×G<br/>(egress)"]
  U --> T["Tokens ×G<br/>(LLM/agents)"]
  L --> CAP["Capacity C(N)<br/>sub-linear: USL"]
  CAP --> GOOD["Good requests<br/>(inside SLO)"]
  GOOD --> COST["Cost per GOOD request =<br/>(compute + egress + tokens) ÷ good"]
  B --> COST
  T --> COST
  CAP -. "ceiling at N* = √((1−σ)/κ)" .-> CEIL(["growth ceiling"])
```

1. **Demand** grows ~linearly with users (plus bursts).
2. **Capacity** grows *sub-linearly*: Gunther's **Universal Scalability Law** `C(N) = N / (1 + σ(N−1) + κN(N−1))` — σ = contention (serial fraction), κ = coherency (crosstalk). With κ > 0 capacity *peaks* at `N* = √((1−σ)/κ)` and then **falls**.
3. **Bytes** (egress) grow with users × payload; often the largest line item.
4. **Waste** (retries, zombie work, runaway agents) grows *super*-linearly during incidents.

## 2. Evidence from the lab

### 2.1 Every architecture has a growth ceiling (E37)
Replicas are provisioned linearly from the *nominal* capacity (target ρ = 0.7) as users grow ×1 → ×32; service time is stretched by the USL factor for the fleet size.

![USL scaling ceilings](images/F20_scaling_usl.png)

| design | σ, κ | ×16 good % | ×32 good % | USL efficiency at ×32 | compute $/M good @×32 |
|---|---|---|---|---|---|
| shared state (global locks / strongly consistent store) | 0.03, 0.0008 | **79.2** | **1.0** | **32 %** | **$13.77** |
| sharded state | 0.02, 0.00005 | 99.9 | 78.6 | 56 % | $0.174 |
| shared-nothing + cache | 0.01, 0 | 100 | **99.9** | 74 % | **$0.137** |

*(GitHub runner, `full` scale, 10 seeds, 6/6 checks; workflow 14.)*

The autoscaler did exactly what it was told — and the system still collapsed, because **the nominal capacity model was wrong at scale**. Shared-state hit its ceiling near 16× while the dashboard showed "37 healthy replicas, ρ = 0.7 by plan".

### 2.2 Bandwidth, not CPU, dominates the bill
Cost per million *good* requests for the sharded design at 4× growth (5 replicas at $0.17/h, egress at $0.09/GB — **illustrative list prices**; substitute your own):

![Cost split: compute vs egress](images/F21_cost_bandwidth.png)

| response size | compute | egress | total |
|---|---|---|---|
| 2 KB | $0.15 | $0.18 | **$0.33** |
| **20 KB** | $0.15 | **$1.84** | **$1.99** (egress = 12.5× compute) |
| 200 KB | $0.15 | $18.4 | **$18.6** |

Cutting the payload 10× (field selection, compression, delta/conditional responses, CDN) reduced the bill **6×**; adding servers would not have changed it. And when goodput collapses the unit cost explodes: shared-state at 32× costs **$98.8 per million good requests** (compute $13.77 + egress), **≈ 50× the healthy design's $1.98**.

### 2.3 Provisioning delay makes scaling "late"; prediction pays ~10 %
E29: reactive and predictive autoscalers deliver ≥ 94 % goodput for ≈ 50 % of peak provisioning cost; the predictive one costs +10 % and cuts p99 by a quarter. E31: trend extrapolation is *worse than naive* beyond short horizons — use **seasonal** predictors matched to the provisioning delay.

### 2.4 Other limits you meet while growing
| Limit | Symptom | Lab evidence |
|---|---|---|
| shared DB / pool | replicas ×8, throughput ×1 | E16: 160→321→497→498 rps; DB ×2 → 800 |
| worker pool vs cores | throughput peaks then falls | E18: 827 rps at 64 workers, 667 at 128 |
| quota of an upstream API | agents burn calls, not progress | A01: 28.5 calls/task; A05: 7× faster with bigger pages |
| hot keys | stampede at expiry | X02: 96 → 1 DB rps with single-flight |
| managed-component scaling | gateway saturates before autoscaler reacts | [[Case-Studies]] #4 (Slack) |
| config/size limits | one file exceeds a preallocated bound | [[Case-Studies]] #9 (Cloudflare) |

## 3. A practical scaling workflow

```mermaid
flowchart TD
  M["1 · Measure throughput at N = 1,2,4,8,16 replicas<br/>(open-model load: k6 constant-arrival-rate)"] --> F["2 · Fit USL → σ, κ, N*"]
  F --> C{"N* above the replica count<br/>you need in 12 months?"}
  C -- yes --> P["3 · Provision with the FITTED capacity,<br/>not nominal; alert at 70 % of fitted ceiling"]
  C -- no --> R["3' · Move the ceiling: reduce κ (shard, cache,<br/>async, eventual consistency) · reduce σ (remove locks)"]
  R --> M
  P --> E["4 · Cut unit cost: payload size, cache hit ratio,<br/>retries ≤ budget, agent step/token budgets"]
  E --> S["5 · Test the failure of growth: 2× spike, dependency slow,<br/>failover with headroom, recovery drain (E24)"]
  S --> G["6 · Report cost per GOOD request and goodput, not CPU %"]
```

Fit your own curve with the tested helper:

```python
from apisim.queueing import usl_fit, usl_capacity
ns = [1, 2, 4, 8, 12, 16]                 # replicas (or concurrency)
xs = [510, 980, 1850, 3300, 4300, 4900]   # measured goodput (req/s) from your k6 sweep
lam, sigma, kappa, n_star = usl_fit(ns, xs)
print(f"σ={sigma:.3f} κ={kappa:.5f} → peak at N*≈{n_star:.0f}; efficiency at 16: {usl_capacity(16, sigma, kappa)/16*100:.0f}%")
```

## 4. Open research problems

Each problem lists *why it is hard*, *what the lab already provides*, and *a measurable evaluation*.

### R1. Metastability: detect the approach, not the aftermath
**Problem.** Retry/queue feedback loops sustain overload after the trigger ends (E21: 30/30 seeds). Can we detect, minutes earlier, that the system has *entered a vulnerable regime*? **Hard because** the signals (attempts/request, queue age, goodput/throughput ratio) look normal until the tipping point. **Lab:** labelled trajectories from E21/E23; time-series CSVs. **Evaluate:** lead time before goodput collapse at ≤ 1 false alarm per week-equivalent. *Related:* Bronson et al. (HotOS '21), Huang et al. (OSDI '22).

### R2. Provably safe retry/backoff protocols
**Problem.** Backoff with jitter does not prevent metastability by itself (E21); budgets and breakers do, but their parameters are tuned by hand. Can a **coordination-free** client policy guarantee bounded amplification for any server behaviour? **Lab:** E19–E23, S06, A01. **Evaluate:** worst-case amplification vs recovery time over adversarial dips; formal models in TLA+/P.

### R3. Cost-aware admission control
**Problem.** Today we shed by priority; we should shed by *marginal value per unit cost* (compute + egress + tokens). A 200 KB response and a 2 KB response are not the same "request" (E37: 100× cost difference). **Lab:** S02 (cost metering), E11, E27. **Evaluate:** goodput-value per dollar under a budget, vs priority-only shedding.

### R4. Learned controllers that beat tuned heuristics — safely
**Problem.** Our tabular Q-learning admission controller reaches 60.7 % good after 80 episodes vs 72.5–74.5 % for heuristics (E32), and the learned autoscaler is noisy (E33: ±15 %). **Hard because** rewards are delayed, state is partial, exploration is dangerous in production. **Approaches:** function approximation, **model-based RL on the simulator** (digital twin), **constrained/safe RL** (never exceed X % rejection), imitation of AIMD with a learned correction. **Evaluate:** goodput and p99 on *held-out* spike schedules; regret vs the best heuristic; training-sample efficiency.

### R5. Backlog- and dependency-aware autoscaling signals
**Problem.** Arrival-rate scalers are blind to slow dependencies (A04: bit-identical to static); backlog-aware scalers helped (−75 % backlog). What is the minimal, robust signal (queue age, concurrency, saturation, gradient of latency) and how should scale-up avoid overloading a **shared** dependency (Slack 2021)? **Evaluate:** SLO attainment × cost across dependency-slowdown scenarios.

### R6. Arrival-process-aware capacity planning
**Problem.** At *equal mean rate* a bounded queue sheds 0 % (even spacing), ≈ 0 % (Poisson) or **43 %** (phase-locked users) (X03; real Locust vs k6 on the same server). Capacity models usually assume Poisson. **Research:** estimate *burstiness* (index of dispersion, batch size) from traces, and size queues/limits for it; digital twins that fit the arrival process (E34).

### R7. Fairness for multi-dimensional, variable-cost workloads (LLM serving)
**Problem.** LLM requests have heterogeneous input/output token costs and share GPU memory; Jain-style indices can hide harm (E28: index 0.996 with 17 % loss). **Related:** fairness in LLM serving via virtual token counters (Sheng et al., OSDI '24); continuous batching (Orca, OSDI '22); PagedAttention (vLLM, SOSP '23); chunked prefill (Sarathi-Serve, OSDI '24). **Open:** admission and rate limiting *at the API layer* that account for tokens, cache reuse and queueing jointly.

### R8. Agent-aware APIs and quotas
**Problem.** Agents loop, fan out and retry (A01–A03): 28.5 calls/task against a quota; 3 % stuck tasks burn 32 % of tokens (A02). **Open:** server-side *task budgets* (a quota per task, not per key), machine-readable backpressure (`Retry-After`, `RateLimit` header fields), agent-protocol standards for cooperative pacing; precision/recall of **semantic loop detectors** on real traces.

### R9. Failover and capacity headroom economics
**Problem.** Naive failover without headroom turns a regional failure into a global one (E35: healthy regions 100 % → 24 %). Headroom costs money. **Open:** the cheapest headroom/shedding policy for a given availability target as a function of region count, correlated-failure probability and traffic criticality mix.

### R10. Automation safety: guard-rails for self-healing systems
**Problem.** Many large incidents were *caused or prolonged by automation* (DNS plan enactors, failover orchestrators, config distributors — [[Case-Studies]] #3, #8, #9). **Open:** formal verification and *runtime guards* (version-guarded writes, blast-radius limits, rate-limited destructive actions) that are cheap enough to be universal; automated **failure-injection experiments** (Basiri et al., ICSE-SEIP 2019) integrated with CI.

### R11. Continuous digital twins
**Problem.** E34 shows a twin calibrated at low load predicts throughput within ≈ 2 % and latency within ≈ 10 % *when the arrival process is modelled correctly*; it failed for Locust because the generator itself changed the load. **Open:** online calibration, drift detection, uncertainty quantification, and using the twin to **pre-validate policy changes** (retry budgets, limits) before rollout.

### R12. Sustainable scaling
**Problem.** Bandwidth and compute have energy and carbon cost; waste (retries, zombie work) is pure overhead. **Open:** carbon-aware routing and scheduling subject to SLOs; reporting *energy per good request* alongside cost.

## 5. Suggested experiments to extend the lab
| Idea | Builds on |
|---|---|
| USL fitting from workflow-10-style sweeps at N = 1…16 *real* replicas (multi-container) | E37, `usl_fit` |
| Trace-driven arrival processes (replay real logs; fit batch size / dispersion) | X03, E34 |
| Token-aware admission (cost = f(input, output tokens)) with fairness metric | S02, A01, E28 |
| Metastability early-warning classifier on E21/E23 trajectories | R1 |
| Cost-in-dollars Pareto search (extends E30) | E30, E37 |
| Failover headroom optimiser | E35 |

## 6. References for this chapter
* Gunther, N. *Guerrilla Capacity Planning* (Springer, 2007) — Universal Scalability Law.
* McSherry, Isard, Murray. "Scalability! But at what COST?" *HotOS 2015* — beware scaling that merely hides overhead.
* Bronson et al., "Metastable Failures in Distributed Systems," *HotOS 2021*; Huang et al., "Metastable Failures in the Wild," *OSDI 2022* (22 failures from 11 organisations; retry policy the most common sustaining effect).
* Sheng et al., "Fairness in Serving Large Language Models," *OSDI 2024*; Yu et al., "Orca," *OSDI 2022*; Kwon et al., "Efficient Memory Management for LLM Serving with PagedAttention," *SOSP 2023*; Agrawal et al., "Sarathi-Serve," *OSDI 2024*.
* Basiri et al., "Automating Chaos Experiments in Production," *ICSE-SEIP 2019* (Netflix).
* Harchol-Balter, *Performance Modeling and Design of Computer Systems* (2013); Dean & Barroso, "The Tail at Scale," *CACM* 2013.
* Brooker, "Timeouts, retries, and backoff with jitter," Amazon Builders' Library.
* IETF HTTPAPI WG, *RateLimit header fields for HTTP* (Internet-Draft) and RFC 9110 (`Retry-After`, 429/503 semantics).

> Citations are given from memory of well-established works; verify venue/volume details before formal use.
