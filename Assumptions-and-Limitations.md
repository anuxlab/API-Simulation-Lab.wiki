# Assumptions and Limitations

## Modelling assumptions

| Area | Assumption | Consequence |
|---|---|---|
| Time | Continuous simulated time; no clock skew | Distributed-clock effects are not modelled |
| Arrivals | Poisson (or deterministic) within piecewise-constant rate segments | Self-similar / bursty-at-all-scales traffic needs the `bursts()` profile or a trace |
| Service times | i.i.d. from a chosen distribution (const, uniform, exp, lognormal, Pareto, bimodal) | No correlation between consecutive requests, no data-dependent cost (except via `req.cost`) |
| Network | Zero latency within a service; fixed RTT where explicitly added (E35: 40 ms) | Packet loss, congestion control, TLS handshakes, DNS are out of scope |
| CPU contention | A heuristic stretch factor (E18) rather than a scheduler model | Directionally right, not quantitatively |
| Workers | Hold a worker slot for the whole handler (incl. downstream wait) | Models blocking thread-pool servers; async servers behave like a very large pool (S03 `async_frontend`) |
| Failures | Crash = lose queue + in-flight; restart optionally at reduced speed | No partial failures except explicit `speed`/`fail_p`/`fail_fn` |
| Clients | Independent; retry state per request | Shared client-side state (pools, sockets) not modelled |
| Security | Attackers are parametric traffic sources with success probabilities | No exploit simulation; defensive comparison only |
| LLM providers | Token-bucket RPM/TPM; lognormal generation time ∝ size | Real providers have concurrency, burst and model-specific limits |
| RL | Tabular Q-learning with coarse state | A *baseline*, not a state-of-the-art controller |

## What the simulator can and cannot tell you

**Good for:** relative comparisons of policies; finding *thresholds* (knee, cliff); understanding mechanisms; regression-testing intuition; teaching; generating hypotheses to test on the real system.

**Not good for:** absolute capacity numbers of *your* system (calibrate with E34-style measurement first); kernel/GC/JIT effects; microsecond-level behaviour; anything depending on real network behaviour.

## Known simplifications by experiment (selected)

* **E02** — the formula N·S/c uses means only; the straggler effect makes real makespan up to 2× larger at high worker counts (an *observation*, not a bug — see [[Validation-Report-Run-1]]).
* **E12** — backpressure moves the queue upstream; it does not lower end-to-end latency (modelled and asserted).
* **E15** — hedged calls share one outcome token: an early *error* on one copy can resolve the attempt while another copy is still in flight.
* **E23** — worker pools act as implicit bulkheads; generous inner timeouts never fire (documented in the experiment).
* **E32/E33** — evaluation uses held-out spike schedules, but the state discretisation is hand-chosen.
* **S01** — IP reputation needs ~30 s to learn; very short runs understate the layered defence (duration is floored for this reason).
* **A02** — token costs and stuck-task probabilities are illustrative parameters, not measurements of any product.

## GitHub-runner assumptions

* Free hosted runners: Linux, shared CPU, no GPU; job limit 6 h; 20 concurrent jobs on the free plan (matrix runs queue beyond that).
* The simulator is single-threaded and deterministic, so runner CPU speed affects *wall time* only. The hybrid experiments (workflow 10) *are* sensitive to runner noise; E34 therefore reports error percentages and uses tolerant thresholds.
* Repository growth: a full run of 13 experiments produced 5.9 MB before the gzip fix (87 % CSV/JSONL). Plan retention accordingly ([[Workflows-and-Commands]]).
