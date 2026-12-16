# Validation Report — Run 2 (workflows 04, 05, 08, 09, 10, 11, 12, 13 on GitHub)

> **Update:** the Locust and workflow 11 items below were re-tested in [[Validation-Report-Run-3]] — the Locust fix worked (0 % shed at 300 rps), a second effect (single-process under-delivery) was found and corrected in the twin, and the workflow 11 `tee` fix is verified.

*Evidence base:* the second batch of artifacts and logs from the repository's Actions runs: all result artifacts (E19–E28 from workflows 04/05, A01–A05 from 09, the 49-experiment **full suite** from workflow 12, the **30-seed E21** from workflow 13), the real-load measurements (workflow 10), security probes (08), scale benchmarks (11) and the failed run log of workflow 11. Run 1 is in [[Validation-Report-Run-1]].

## 1. Scorecard

| Workflow | Outcome | Evidence |
|---|---|---|
| 12 — full suite | ✅ **49 experiments, `full` scale, 10 seeds** | **150 of 153** hypothesis checks passed; 3 failures traced to one design flaw (§3) |
| 13 — custom | ✅ E21 with **30 seeds** | 4/4 checks; metastable failure in **30 of 30** seeds for four retry policies |
| 04 / 05 / 09 | ✅ | results present for E19–E28 and A01–A05, consistent with workflow 12 |
| 08 — security probe | ✅ | vulnerable mode **7/8** weaknesses, secure mode **0/8** (identical to the local run) |
| 10 — hybrid real load | ✅ data / ⚠ one tool diverges | stdlib and k6 agree; **Locust offered a far burstier arrival pattern** (§4) |
| 11 — scale benchmark | ⚠ **jobs "failed", data valid** | benchmark completed; a `tee` path bug marked the step failed (§5) |

## 2. Cost of running everything on free runners

| | |
|---|---|
| Experiments in workflow 12 | 49 (matrix), one runner job each |
| Total runner time | **6,847 s ≈ 1.9 h** (median 79 s; 22 of 49 under 60 s) |
| Slowest | E23 1,187 s · E21 637 s · E36 615 s · E33 531 s · E29 309 s · E14 263 s |
| E21 with 30 seeds (workflow 13) | 1,887 s |
| Critical path | ≈ 20 min (E23), provided runners are available |

Public repositories get hosted-runner minutes without charge; a private repository's free allowance would be consumed in about 1.9 h per full-suite `full` run. Use `quick`/`standard` for iteration and `full` for evidence.

**Correction to a claim in Validation Run 1.** I had written that the runner executed the engine "several times faster" than my development sandbox, inferred from the smoke-suite timing. The scale benchmark disproves it for CPU-bound single-thread work: **1 M requests took 8.79 s on the runner vs 8.7 s in the sandbox.** The wiki and README have been corrected.

## 3. Three failed checks → one real design flaw: *fault-window dilution*

| Check | Result at `full` | Why |
|---|---|---|
| E26 "round-robin suffers inside the gray failure (good < 85 %)" | 90.8 % | replica is degraded for 60 s; `full` runs 300 s |
| E35 "naive failover hurts surviving regions" (> 20 pts) | 81.6 % vs 100 % (Δ 18) | outage 70 s inside a doubled run |
| S07 "fail-closed loses availability (< 80 %)" | 80.7 % | IdP incident 60 s inside a doubled run |

In all three the *ordering and mechanism were right*; the **whole-run average was diluted** because `full` scale doubles run length while the injected fault keeps its length. It is an experiment-design flaw, not a system finding.

**Fix.** `World.result(window=(t1, t2))` now records `win_ok_pct`, `win_good_pct`, `win_p99_ms` *inside the fault window*, and E26/E35/S07 assert on those (scale-invariant). Values (local, `standard`, 5 seeds):

| Experiment | whole run (GitHub, full) | **inside the window** |
|---|---|---|
| E26 round-robin good % | 90.8 | **75.1** |
| E35 naive failover — surviving regions good % | 81.6 | **24.3** (vs 100 without failover) |
| E35 naive failover — overall good % | 81.7 | **20.2** (vs 68.9 without failover) |
| S07 fail-closed availability | 80.7 | **0.0** |
| E25 no-limit good % (capacity dip) | 41.7 | **1.0** (adaptive: 57.8) |

*Lesson:* report fault experiments **inside the window** (plus recovery time); a whole-run mean is a function of how long you chose to run.

## 4. Real-load results: three tools, one server, three different answers

Mock API: 8 workers × Exp(20 ms), queue 64 → capacity ≈ 400 rps; sweep 20 → 600 rps, 20 s per step, GitHub runner.

![Digital twin vs real measurements](images/F17_digital_twin.png)

| tool | arrival process | server-confirmed 503s over the sweep | served | note |
|---|---|---|---|---|
| stdlib generator | Poisson (open loop) | 5,072 (10.4 %) | 43,595 | |
| **k6** `constant-arrival-rate` | evenly spaced (open loop) | 5,270 (10.8 %) | 43,535 | agrees with stdlib to within 1 % |
| **Locust** (`constant_throughput`) | *phase-locked users* | **22,108 (46.6 %)** | 25,305 | 31 % shed already at 200 rps offered |

Server counters rule out a client-side measurement quirk: **Locust offered the same mean load but a much burstier arrival pattern**, and a bounded queue punishes burstiness. We tested the explanation with a new experiment, **X03**: at 300 rps, evenly spaced and Poisson arrivals shed ≈ 0 %, whereas users phase-locked within a 0.25 s window shed **43 %** — Locust measured **42.5 %** at 300 rps.

![Generator burstiness](images/F18_generator_burstiness.png)

**Digital twin on real runner data (E34).** Calibrated at the lowest load only:

| tool | throughput error (max) | median p50 error (<85 % util) | shed-rate error | note |
|---|---|---|---|---|
| stdlib (Poisson twin) | **2.0 %** | 8.5 % | ≤ 0.9 pts | ✅ |
| k6, Poisson twin | 0.8 % | 5.8 % | – | but **+57 %** p50 error at ρ = 0.9 (twin over-queues) |
| k6, **arrival-aware twin** (evenly spaced) | 0.8 % | **3.5 %** | ≤ 0.4 pts | ρ = 0.9 error **+57 % → +10 %** |
| Locust | up to 107 % | n/a | 10–15 pts even with a clustered-arrival twin | the *generator*, not the server, is what changed |

The k6 correction is a confirmed hypothesis: k6's arrival process has less variance than Poisson, so there is less queueing.

**Action taken.** E34 now takes the arrival process from the measurement file; `loadgen/locustfile.py` now **randomises each user's phase and uses exponential waits** (not yet re-run on GitHub; the next workflow 10 run will show whether Locust now agrees with k6/stdlib).

## 5. Why workflow 11 "failed" — and why its data is valid

The three benchmark jobs ran `... | tee out/bench_N.console.log` **before** the directory `out/` existed. `tee` could not open its file, exited 1, and the step failed; the artifact upload (`if: always()`) and the **publish job still succeeded** and committed the results. Fix in `11-scale-benchmark.yml`: `mkdir -p` first and `set -o pipefail`. (GitHub's exported log names show `out_bench_…` because `/` is sanitised in exported file names.)

![Scale benchmark](images/F19_scale_benchmark.png)

| logical requests | wall | events/s | requests/s | peak RSS | mean error vs Erlang-C |
|---|---|---|---|---|---|
| 100 k | 0.94 s | 214 k | 107 k | 17.0 MB | +1.51 % (finite-sample) |
| 1 M | 8.79 s | 228 k | 114 k | 17.7 MB | −0.21 % |
| **10 M** | **115.7 s** | 173 k | 86 k | **17.8 MB** | **−0.11 %** |

Memory is flat (log-histogram + streamed arrivals). Speed degrades mildly at 10 M (173 k vs 228 k events/s): longer runs spend more time in garbage collection and in a larger event heap.

## 6. 30-seed confirmation of the headline result (E21)

| policy | recovery after dip | seeds never recovering |
|---|---|---|
| no retries | 42.1 ± 1.0 s | 0 / 30 |
| immediate ×3 | ∞ | **30 / 30** |
| fixed 100 ms ×3 | ∞ | **30 / 30** |
| exponential ×4 | ∞ | **30 / 30** |
| exponential + full jitter ×4 | ∞ | **30 / 30** |
| + retry budget 10 % | 92.5 ± 2.1 s | 0 / 30 |
| **+ budget + circuit breaker** | **0.5 ± 0.24 s** | 0 / 30 |

## 7. Other observations from the full-scale data

* **RL improves with training**: E32 Q-learning 45.5 % good (40 episodes) → **60.7 ± 9.1 %** (80 episodes) — still 12–14 points below tuned heuristics (72.5–74.5 %). E33's learned autoscaler is *worse and very noisy* at full scale (78.8 ± 15 % good vs reactive 95.0 ± 4.2 %).
* E31: seasonal predictors reach ≈ 10–11 % MAPE at a 30 s horizon vs 27 % naive; Holt trend extrapolation is *worse than naive* (41 %).
* E37 and X03 were added after this run; they are validated locally and will be run on GitHub by workflows 14 and 01.

## 8. Changes made as a result of Run 2

1. Fault-window metrics + scale-invariant checks (E25, E26, E35, S07).
2. Workflow 11: create `out/` before `tee`, `set -o pipefail`.
3. E34: arrival-process option; Locust generator de-synchronised.
4. New experiments **X03** (arrival burstiness) and **E37** (scaling with growth, USL, cost); workflow 14.
5. New wiki chapters: [[Case-Studies]], [[Design-Patterns]], [[Visual-Gallery]], [[Scaling-Economics-and-Research-Problems]], [[Results-Full-Scale]].
6. Retraction of the "runner is several times faster" claim.
7. Tested reference implementations of every pattern (`examples/patterns.py`, 12 tests).
