# Architecture

## 1. Big picture

```mermaid
flowchart LR
  subgraph W[Workload layer]
    OL[Open-loop arrivals<br/>Poisson / profiles] --- CL[Closed-loop users<br/>think time]
    RF[ReqFactory<br/>classes · tenants · sizes]
  end
  subgraph C[Client policy layer]
    T[Timeout] --> R[Retry<br/>fixed · exp · jitter · aligned]
    R --> B[Retry budget]
    B --> BR[Circuit breaker]
    BR --> H[Hedging]
  end
  subgraph G[Gateway / control layer]
    A[Admission<br/>token bucket · AIMD · shed]
    LB[Load balancer<br/>rr · lc · p2c · ewma · wrr]
    AS[Autoscaler<br/>reactive · predictive · backlog]
  end
  subgraph S[Service layer]
    Q[Queue<br/>fifo · lifo · prio · sjf · edf · DRR]
    P[Worker pool<br/>contention · crash · speed]
    D[(Handlers: DB · cache · fan-out · LLM)]
  end
  W --> C --> G --> S
  S --> M[(Metrics<br/>counters · log-histograms · gauges · traces)]
  M --> O[Outputs<br/>CSV · JSON · SVG · report.md · logs]
```

## 2. Simulation kernel (`engine.py`)

A deliberately small `heapq`-based event loop: `(time, seq, fn, args)`; `seq` makes ordering deterministic. One `random.Random(seed)` drives service times and policy randomness; **arrivals use their own RNG stream** so every policy variant sees the *same* arrival sequence for a given seed (common random numbers — a classic variance-reduction technique).

**Why not SimPy?** SimPy is excellent, but a purpose-built kernel is ~10× faster for this workload shape (millions of tiny events), has zero dependencies (nothing to `pip install` on a runner), and lets us store state in `__slots__` objects. Measured: **~230 k events/s and ~115 k requests/s on one core, 16 MB peak RSS for 1 M requests** (see workflow 11).

## 3. Components

| Module | Responsibility |
|---|---|
| `core.py` | `Req`, `Queue` (fifo/lifo/prio/sjf/edf/DRR), `Service` (workers, bounded queue, expiry/queue-timeout, crash/restart, contention hook, per-request failure), `LoadBalancer` |
| `resilience.py` | `Client` (timeout → retry → budget → breaker → hedge, with exactly-once final outcome accounting), `RetryPolicy`, `RetryBudget`, `Breaker` |
| `workload.py` | Piecewise-constant rate profiles (constant, spike, ramp, triangle, sine, bursts), `OpenLoop`, `ClosedLoop`, `ReqFactory` |
| `policies.py` | `TokenBucket`, `AdaptiveConcurrency` (AIMD), `gateway`, `Autoscaler`, `Pacer` |
| `metrics.py` | 2 %-accuracy log-histogram (O(1) memory), per-bin counters/gauges/reservoirs, Jain index, t-based 95 % CI, recovery-time detector, unbiased trace reservoir |
| `kit.py` | `World` wiring helper and the standard result schema shared by all experiments |
| `runner.py` / `cli.py` | variants × seeds → aggregate → write artefacts → verdicts → report |
| `report.py` | Merge runs into `results/latest`, `results/INDEX.md`, README table |
| `bench.py` | Scale benchmark (events/s, RSS, accuracy vs theory) |
| `experiments/*.py` | 50 experiments; each is a decorated function + metadata (hypothesis, expected outcome, variants, checks) |

### Key modelling decisions

* **Exactly-once outcome accounting.** Every logical request ends in exactly one of `ok`, `rejected`, `timeout`, `error`, `shed`, `breaker`, or *in flight at end of run*. Verified: conservation error = 0.0000 across all 13 first-run experiments.
* **Zombie work is first-class.** A server may keep processing a request whose client already timed out; completions nobody waits for are counted as `wasted_responses`.
* **Workers can be held during downstream calls** (handler pattern) — this is how thread-pool exhaustion, shared-DB bottlenecks and cascading failure emerge without being scripted.
* **Crash semantics.** `crash()` drops the queue and in-flight work (generation counter); `restart()` brings the pool back, optionally at reduced speed (cold start).
* **Goodput ≠ throughput.** *Goodput* = responses delivered within the SLO. The collapse of goodput while throughput stays flat is the central phenomenon of Level 2.

## 4. Real-load bench (`mock_api/`, `loadgen/`, `security/`)

```mermaid
flowchart LR
  subgraph Runner[GitHub runner VM]
    LG[k6 · Locust · stdlib generator] -->|HTTP 127.0.0.1| API[mock_api/server.py<br/>workers · service-ms · max-queue<br/>429 · 503 · 500 · vulnerable/secure]
    PR[security/probe.py] --> API
  end
  LG --> J[measurements.json]
  J --> TW[E34 digital twin<br/>calibrate at low load → predict the curve]
  PR --> F[findings: OWASP-mapped]
  TW --> RES[(results/…)]
  F --> RES
```

All traffic stays on `127.0.0.1` inside the runner. Nothing touches the internet or a third party.

## 5. CI/CD architecture (GitHub Actions)

```mermaid
sequenceDiagram
  participant U as You (workflow_dispatch)
  participant P as prepare (stamp)
  participant M as matrix jobs (1 per experiment)
  participant A as artifacts
  participant X as publish (serialised)
  U->>P: Run workflow (scale, seeds)
  P->>M: stamp
  par parallel
    M->>M: python -m apisim run EXX
  end
  M->>A: upload results-EXX
  A->>X: download all
  X->>X: assemble results/runs/STAMP_tag/EXX
  X->>X: apisim report → INDEX.md, README table, results/latest
  X->>U: commit + push (concurrency group serialises pushes)
```

* `_run-sim.yml` is a **reusable workflow**; the thin caller workflows (01–07, 09, 12, 13) only list experiment IDs.
* The `publish` job uses a **concurrency group** so two workflows finishing together cannot race on `git push`; it also retries `pull --rebase`.
* Raw logs (`run.log`, `console.log`) are committed; heavy time-series and trace samples are **gzipped** to keep the repository small.

## 6. Repository layout

```
.github/workflows/   00 CI · 01–07 sim levels · 08 security probe · 09 agentic · 10 hybrid · 11 scale · 12 all · 13 custom
src/apisim/          engine, core, resilience, workload, policies, metrics, kit, runner, report, bench, experiments/
mock_api/            real HTTP mock with injectable bottlenecks (vulnerable|secure)
loadgen/             http_load.py (stdlib) · k6_script.js · locustfile.py · run_sweep.py
security/            probe.py (defensive, OWASP-mapped)
tools/               gen_catalog.py · commit_results.sh
tests/               14 unit/statistical tests (M/M/1, M/M/c, determinism, conservation, queues, breaker, budget…)
results/             runs/<stamp>_<tag>/<EXP>/…  and  latest/<EXP>/…  and  INDEX.md
docs/ · wiki/        documentation
```
