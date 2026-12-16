# Findings — Levels 1 & 2 (Fundamentals, Overload & Queue Management)

*Source: workflows 01 and 02, `scale=full` (10 seeds, 2× duration), GitHub-hosted runner. Numbers are mean ± 95 % CI. Capacity throughout = 10 workers × 20 ms = **500 rps**; SLO = 500 ms.*

---

## Level 1 — Fundamentals

### F1.1 Latency is a hockey stick, and the stick starts earlier than people think (E03)

![Hockey stick](images/F01_hockey_stick.png)

| ρ (utilisation) | mean (ms) | p99 (ms) | good % | what it means in practice |
|---|---|---|---|---|
| 0.5 | 20.2 | 92 | 100 | everything is fine |
| 0.8 | 24.0 | 99 | 100 | typical "comfortable" target |
| 0.9 | 33.4 | 127 ± 8 | 100 | tail already moving |
| 0.95 | 53.8 | 218 ± 53 | 100 | CI widens: **variance explodes before the mean does** |
| 1.00 | 483 ± 141 | 1,032 ± 210 | 55 ± 20 | marginal stability: a random walk, wildly different per seed |
| 1.20 | 19,950 | 39,421 | **1.0** | the queue grows ~linearly; nearly nothing meets the SLO |

**Real-life use:** autoscaling targets. A 70–80 % utilisation target is not conservatism — it is where the p99 stays within 4–5× the service time. At 95 % you are one noisy minute from the cliff; the widening CI is the early-warning signature.

### F1.2 Same mean, very different tails (E05, E06)

| service-time distribution (mean 20 ms, ρ = 0.8) | p50 | p99 (10 seeds, GitHub) | p99.9 (3 seeds, post-audit dev run) |
|---|---|---|---|
| constant | 20 | **38** | 49 ± 11 |
| uniform ±50 % | 22 | 43 | 53 ± 4 |
| exponential | 18 | 99 | 146 ± 7 |
| lognormal, cv = 2 | 15 | **186** | **467 ± 27** |
| Pareto α = 1.8 | 16 | 148 ± **41** | 423 ± 156 |

*(p99.9 is recorded by every run since the audit; the first GitHub run pre-dates it. With only 3 seeds the Pareto p99 CI was ±374 ms — the heavy-tail variance problem in miniature.)* The median *drops* as variability rises while the tail grows 5×: **a healthy-looking p50 says nothing about the tail**. Pareto's signature is its ±28 % seed-to-seed variance — with infinite variance you need many more samples (or longer runs) to trust any single result.

**Head-of-line blocking (E05):** at the same mean demand, 5 % of requests being 20× larger raises p99 from 99 → **348 ms** and the mean from 24 → 36 ms. **Shortest-job-first cut the mean by 25 % (36 → 27 ms) but left p99 at ~369 ms** — it helps the many by making the few wait.

**Real-life use:** a "bulk export" or "report" endpoint sharing a pool with interactive endpoints. Fix: separate pools (bulkheads) or size-aware scheduling; don't expect a smarter queue alone to fix the tail.

### F1.3 Open vs closed loop: the dashboard that lies (X01)

![Open vs closed](images/F05_open_vs_closed.png)

| generator | throughput | p99 | max queue | good % |
|---|---|---|---|---|
| open loop, 750 rps | 500.6 rps | **78,986 ms** | 59,909 | 0.4 % |
| closed loop, 750 users, 1 s think | **500.6 rps** | 650 ms | 431 | 51.5 % |

*Identical throughput, a 120× latency difference.* A closed-loop generator slows down when the system slows down ("coordinated omission"), so it *cannot* reveal overload. Real traffic from independent users, webhooks and cron jobs is open-loop.

**Real-life use:** pick the generator to match the caller. k6's `constant-arrival-rate` executor is open-model; a fixed pool of VUs looping `http.get` is closed-model. Our hybrid workflow uses the open model and measures latency from the *intended* start time.

### F1.4 A burst is limited by the slowest worker, not the average (E02)

For 1,000 simultaneous requests with 200 workers the finish time is **0.20 s, twice the naive N·S/c = 0.10 s**. When you size capacity for batch arrivals (nightly jobs, cache warm-ups, "everyone retries at :00"), add a straggler factor that grows with parallelism.


### F1.5 Equal mean rate, very different shedding: the *shape* of arrivals (X03) **[GH, 10 seeds]**
A bounded-queue server (8 workers × 20 ms, queue 64; capacity 400 rps) offered **300 rps** in six ways:

| arrival pattern | shed % |
|---|---|
| evenly spaced (k6 `constant-arrival-rate`) | **0.0** |
| Poisson | **0.0** |
| phase-locked users, spread over 1.0 s | 0.0 |
| phase-locked, 0.5 s window | 11.5 ± 0.9 |
| phase-locked, **0.25 s** window | **43.2 ± 0.4** |
| phase-locked, 0.1 s window | **62.7** |

The real Locust test (before de-synchronisation) shed **42.5 %** at the same 300 rps. Capacity models that assume Poisson miss this entirely: a queue sized for smooth traffic fails under batch arrivals (cron fleets, "everyone at :00", synchronised client retries — compare S06).

---

## Level 2 — Overload and queue management

### F2.1 A 6-second spike can cost 38 seconds of outage (E07)

![Spike recovery](images/F02_spike_recovery.png)

Spike 100 → 3,000 rps for 6 s on a 500 rps service; clients time out after 1 s.

| queue policy | recovery after spike ends | good % | timeouts % | rejected % | wasted responses |
|---|---|---|---|---|---|
| unbounded | **37.7 ± 0.5 s** | 48.5 | 50.7 | 0 | **20,984** |
| unbounded + drop-expired | 2.0 s | 57.2 | 41.8 | 0 | 2,851 |
| bounded (q = 200) | **0.5 s** | **64.2** | 0 | 35.6 | 0 |
| bounded + drop-expired | 0.5 s | 64.2 | 0 | 35.6 | 0 |

The unbounded queue builds ~15,000 requests of backlog; the server then spends ~30 s processing **zombie work** — requests whose clients left long ago — while *new* requests wait behind them. Bounding the queue converts the backlog into explicit, immediate rejections. Deadline propagation fixes the unbounded case but is **redundant once the queue is small enough that nothing can expire in it** (q = 200 ≙ 0.4 s wait < 1 s timeout).

**Real-life use:** flash sales, push-notification stampedes, a mobile app releasing a bad retry loop. *Cheap rule:* never let `queue_wait_max` exceed the client timeout.

### F2.2 Goodput collapses while throughput looks perfect (E08)

Ramp 50 → 1,000 rps. The latency knee appeared at **505 ± 10 rps** (capacity 500). In the last third of the ramp:

| policy | goodput (rps) | rejected % |
|---|---|---|
| unbounded | **0.0** | 0 |
| bounded (q = 100) | **499.9** | 24.9 |
| shed when queue-wait > 200 ms | **499.9** | 0 (24.9 shed) |

Throughput is ≈ 500 in all three. Only goodput — *useful* work — reveals that the unbounded system is doing nothing the users can use.

### F2.3 The bufferbloat cliff is Little's law (E09)

![Bufferbloat cliff](images/F03_bufferbloat_cliff.png)

Sustained 1.3× overload, client timeout 2 s:

| queue cap | good % | p99 (ms) | timeouts % | rejected % |
|---|---|---|---|---|
| 0 | 65.9 | 92 | 0 | 34.1 |
| 10 | 76.5 | 108 | 0 | 23.5 |
| 50 | **77.0** | 192 | 0 | 22.9 |
| 200 | 75.9 | 507 | 0 | 22.8 |
| **1000** | **0.7** | 1,994 | 41.3 | 22.3 |
| unbounded | 0.7 | 1,974 | 96.4 | 0 |

* The ceiling is `capacity ÷ offered = 500 / 650 = 76.9 %` — **q = 50 hits it** (77.0 %).
* The collapse happens at `queue_cap ÷ μ = 1000 / 500 = 2 s = client timeout`. Past that point every admitted request times out.
* Even a *tiny* queue (10) beats none (+10.6 points): it absorbs Poisson micro-bursts.

**Real-life use:** sizing nginx `listen` backlogs, thread-pool queues, Kafka consumer buffers, SQS visibility timeouts: **max useful queue ≈ timeout × throughput**, and in practice a fraction of that.

### F2.4 The queue discipline decides *who* suffers (E10)

![Queue discipline](images/F04_queue_discipline.png)

1.5× overload, classes: critical 10 %, normal 60 %, batch 30 %; timeout 1 s:

| discipline | critical ok % | normal ok % | batch ok % | critical p99 |
|---|---|---|---|---|
| FIFO | 0.8 | 0.8 | 0.8 | 983 ms |
| **LIFO** | **66.6** | 66.7 | 66.8 | 102 ms |
| priority | **100.0** | 7.9 | **0.0** | 95 ms |
| **FIFO + 200 ms queue timeout** | **66.7** | 66.7 | 66.8 | 289 ms |

*(GitHub workflow 02 re-run, 10 seeds. The queue-timeout variant replaced a degenerate SJF variant found in the first audit; it sheds 33.2 % and delivers the same ≈ ⅔ to every class as LIFO, without any notion of priority.)*

FIFO under overload serves the *oldest* requests — exactly those whose clients already gave up. **LIFO is implicit load shedding**: it serves fresh requests and lets stale ones rot. Priority protects what you declare important at the price of total starvation of the rest.

**Real-life use:** this is why large-scale systems adopt adaptive LIFO and CoDel-style queue-delay targets (see [[References]]), and why "just add priority" is not free: you must decide what is allowed to fail.

### F2.5 Admission control: reject early, cheaply, deliberately (E11)

1.5× overload (750 rps offered):

| policy | good % | critical ok % | batch ok % | rejected % |
|---|---|---|---|---|
| accept everything | **0.4** | 0.8 | 0.8 | 0 |
| token bucket 450 rps (429) | 60.0 | 60.2 | 60.0 | 40.0 |
| queue-length shed (503) | **66.7** | 66.6 | 66.7 | 33.2 |
| priority-aware shed | 66.7 | **99.9** | 1.2 | 33.2 |

* The queue-length shedder reaches the theoretical maximum (500/750 = 66.7 %).
* The **static** 450 rps limit wastes 10 % of capacity (60 vs 66.7) — safe but conservative; if capacity drops it would not protect (see E25).
* Priority-aware shedding gives the same total goodput but delivers it to the right requests.

### F2.6 Backpressure relocates the queue; it does not remove it (E12)

| strategy | lost % | max buffer | max source backlog | p99 |
|---|---|---|---|---|
| unbounded buffer | 0 | **59,909** | 0 | 78,986 ms |
| drop on full | **33.2** | 100 | 0 | 299 ms |
| block producer | 0 | 100 | **59,810** | 78,986 ms |

Blocking the producer loses nothing and bounds the stage's memory, but the 60 k items now wait *upstream* and end-to-end latency is identical to the unbounded buffer. Dropping gives low latency by sacrificing a third of the data. **Backpressure is a decision about *where* to wait and *who* decides to drop** — not a performance win.

**Real-life use:** streaming pipelines (see [[Findings-Agentic-and-Pipelines]] A04), message brokers, HTTP/2 flow control.

---

## Level 1–2 playbook (distilled)

1. Keep utilisation ≤ 70–80 %; watch **CI width / variance** as the leading indicator.
2. Bound every queue; keep `queue_cap ÷ throughput < timeout` (ideally ≪).
3. Measure **goodput**, not throughput.
4. Under overload prefer *explicit, early* rejection; if you must queue, prefer LIFO or a queue-delay cap over FIFO.
5. Test with **open-loop** generators.
6. Choose the discipline deliberately: *who do you want to fail?*
