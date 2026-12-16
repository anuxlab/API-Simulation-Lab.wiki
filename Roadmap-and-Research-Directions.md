# Roadmap and Research Directions

## Status

| Pillar | Status |
|---|---|
| Engine + metrics + runner | ✅ validated vs theory on GitHub (0.2–1.5 %); **bit-identical across independent runs (99.8 %)**; 10 M requests in 116–120 s |
| Levels 1–8 (49 experiments) | ✅ `full` scale, 10 seeds: 150/153 checks (3 failures = fault-window dilution, fixed) |
| X03 (arrival burstiness), E37 (USL growth/cost) | ✅ first GitHub runs: X03 4/4, E37 6/6 |
| E21 with 30 seeds | ✅ metastable failure in 30/30 seeds for 4 retry policies |
| Hybrid bench (mock API, stdlib, k6, Locust, probe) | ✅ twin validates for **all three** load generators after the Locust de-synchronisation and delivered-load calibration |
| Workflow 11 | ✅ `tee` bug fixed and verified |

## Near-term
* **Locust with `--processes`** to remove generator saturation at ≥ 460 rps; E37 at 30 seeds.
* **E34 with all three tools**, 20 s steps; add a second calibration (different `workers`/`service-ms`) and test generalisation *without* recalibration.
* **Trace-driven workloads:** replay a real request log (arrival times, sizes) instead of Poisson.
* **Retention tooling:** `tools/prune_runs.py` keeping the last N runs per tag.

## Research questions worth pursuing
1. **Learned controllers that beat tuned heuristics.** Tabular Q-learning reaches ≈ 66 % of a tuned heuristic's goodput on held-out spike schedules (E32). Open: reward shaping, function approximation, model-based RL on the simulator itself, safe-RL constraints (never exceed X % rejection).
2. **Backlog-aware autoscaling signals.** A04 shows arrival-rate scalers are blind to degraded dependencies. What is the best cheap signal — queue age, utilisation, concurrency, or a learned combination?
3. **Metastability detection.** Can we detect the *approach* to a metastable state (e.g. attempts/request trend, queue-age derivative) early enough to act? E21 provides labelled trajectories.
4. **Fairness × goodput.** DRR + per-tenant bounds approach max-min fairness (E28); what is the price in total goodput under heterogeneous costs?
5. **Agent-aware limits.** LLM quotas are two-dimensional (RPM, TPM) and calls are variable-cost; design pacers that provably respect both while maximising completed *tasks* (A01).
6. **Semantic loop detection.** A02 shows blunt caps hurt legitimate long tasks while repeat-detection does not; quantify precision/recall of loop detectors on real traces.
7. **Failover headroom economics.** E35: how much spare capacity makes failover safe, as a function of region count and correlated-failure probability?

## Possible extensions
* Packet-level fidelity via ns-3/OMNeT++ for selected experiments (kept out of the core to stay dependency-free).
* A Ray/`multiprocessing` runner for very large parameter sweeps.
* gRPC/GraphQL cost models and streaming responses.
* Cost model in dollars (cloud + LLM tokens) so Pareto searches (E30) optimise money, not worker-seconds.
* A small web dashboard over `results/` (GitHub Pages).
