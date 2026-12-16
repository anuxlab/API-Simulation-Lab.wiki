# Validation Report — Run 3 (re-runs of workflows 01, 02, 10, 11 and the first run of 14)

*Evidence base:* the artifacts of the third batch of GitHub runs plus the repository's committed `results/` tree: workflow **01** re-run (E01–E06, X01 and the new **X03**), workflow **02** re-run (E07–E12), workflow **10** re-run with the de-synchronised Locust file, workflow **11** re-run after the `tee` fix, workflow **14** (first run of **E37**), and the workflow 08 probe re-run. Earlier reports: [[Validation-Report-Run-1]], [[Validation-Report-Run-2]].

## 1. Scorecard

| Workflow | Outcome | Evidence |
|---|---|---|
| 11 — scale benchmark | ✅ **fixed** | all three jobs green; each artifact now contains `console.log`; 10 M requests = 119.5 s, 18.0 MB |
| 10 — hybrid real load | ✅ | de-synchronised Locust works (0 % shed at 300 rps, was 42.5 %); twin validates for **all three** tools after one more fix (§2) |
| 01 — fundamentals + **X03** | ✅ | X03: 4/4 checks; E01–E06, X01 bit-identical to Run 1 (§4) |
| 02 — overload (re-run) | ✅ | E10 queue-timeout variant: 66.7 / 66.7 / 66.8 % per class |
| 14 — E37 (first GitHub run) | ✅ | 10 seeds, 1,028 s wall; ceilings ordered as predicted (§3) |
| 08 — probe | ✅ | vulnerable 7/8, secure 0/8 — identical in both GitHub runs (Dec 13 and Dec 15) |

## 2. Locust re-test: the fix worked — and exposed a second, independent effect

**Result of the de-synchronisation** (`loadgen/locustfile.py`: random phase per user, exponential waits):

![Burstiness before/after](images/F18_generator_burstiness.png)

| offered rps | Locust before (phase-locked) | Locust after | stdlib | k6 |
|---|---|---|---|---|
| 200 | 31.0 % shed | **0.0 %** | 0.0 % | 0.0 % |
| 300 | **42.5 %** | **0.0 %** | 0.0 % | 0.0 % |
| 460 | 52.0 % | 3.8 % | 13.5 % | 13.0 % |
| 600 | 59.0 % | 25.7 % | 32.2 % | 33.2 % |

The phase-locking is gone: at 300 rps the server no longer sheds anything. But Locust now sheds *less* than the other two tools at ≥ 460 rps. Inverting `err% = failures ÷ sent` gives the load each tool actually delivered, `sent = ok_rps ÷ (1 − err%)`:

| nominal rps | stdlib | k6 | **Locust** |
|---|---|---|---|
| 300 | 99.7 % | 100 % | 98.4 % |
| 400 | 99.8 % | 100 % | 96.1 % |
| 460 | 99.9 % | 100 % | **89.0 %** |
| 600 | 99.8 % | 100 % | **88.7 %** |

**A single-process Locust under-delivers load at high rates on a shared runner** (it competes with the mock server for CPU, and a gevent loop saturates). Server counters agree: Locust delivered ≈ 94 % of the nominal total over the sweep. *Lesson: a load test reports the load you intended only if you verify the load the server received* — measure it server-side or from `sent`.

**Second fix, in the twin.** E34 now calibrates the simulator to the *delivered* load (`sent`, or `achieved_rps` if the tool records it) instead of the nominal one, and `run_sweep.py` labels Locust's arrivals as Poisson. Results on the re-run data (5 seeds):

| tool | throughput error (max) | shed-rate error (max) | median p50 error (<85 % utilisation) | achieved load |
|---|---|---|---|---|
| stdlib | 1.7 % | 1.0 pt | 6.1 % | 99–103 % |
| k6 | 0.9 % | 0.7 pt | 4.4 % | 100 % |
| **Locust (fixed)** | **0.9 %** | **0.8 pt** | **5.1 %** | 89–100 % |

**All three load generators now validate the digital twin on GitHub-runner data**, including the one that earlier failed it by up to 107 %. The remaining outliers sit at ρ ≈ 1.0, where any queueing model is hypersensitive (k6, 400 rps: measured p50 62.6 ms vs twin 97 ms).

## 3. E37 on GitHub: every architecture has a ceiling (10 seeds, `full`)

![Scaling ceilings](images/F20_scaling_usl.png)

| design | ×16 good % | ×32 good % | USL efficiency at ×32 | compute $ per million good @ ×32 |
|---|---|---|---|---|
| shared state | **79.2** | **1.0** | 32 % | **$13.77** |
| sharded | 99.9 | 78.6 | 56 % | $0.174 |
| shared-nothing + cache | 100 | 99.9 | 74 % | **$0.137** |

6/6 checks passed. At `full` scale (2× longer runs) the collapsed shared-state design is *worse* than in my local `standard` run (1.0 % vs 1.9 % good, $13.77 vs $7.34 per million) because a longer run spends longer in collapse — another reminder that collapse metrics depend on run length (see the fault-window lesson in [[Validation-Report-Run-2]]). Bandwidth: at 20 KB payloads egress is 12.5× compute (sharded, ×4); the whole bill per million good requests is $0.33 / $1.99 / $18.58 at 2 / 20 / 200 KB.

## 4. Reproducibility across independent GitHub runs

Comparing Run 1 (Dec 12–13) with the re-runs (Dec 15) for E01–E09, E11, E12, X01 — same code path and seeds, different runner VMs:

> **1,109 of 1,111 (variant, metric) means are bit-identical (99.8 %).**

The only two differences were E08's `knee_rps` (504.81 → 504.61 rps). Cause: the trace reservoir sampler I added after Run 1 **shared an RNG stream** with the per-bin latency reservoirs, so merely *recording traces* nudged the p99 bins slightly. Fixed by giving traces an independent stream; E08 now reproduces **504.8125 exactly** (the Run 1 value), and a regression test (`test_results_do_not_depend_on_trace_limit`) asserts that results are bit-identical with and without trace sampling. *Logging settings must never change results.*

X03 gives the same check across platforms: the GitHub numbers (43.25 %, 11.54 %, 62.74 %) equal those from my sandbox to the last digit.

## 5. Benchmark variability

| logical requests | run A wall | run B wall | note |
|---|---|---|---|
| 100 k | 0.94 s | 0.82 s | |
| 1 M | 8.79 s | **6.05 s** | −31 % between runs (different runner CPU) |
| 10 M | 115.7 s | 119.5 s | ±3 % |
| peak RSS | 17.8 MB | 18.0 MB | flat |

Both runs used the same commit (`b8875c351691`), so the variation is **runner hardware**, not code: quote a range (≈ 6–9 s per million requests, 116–120 s per 10 M), not one number. Accuracy vs Erlang-C is identical in both runs (−0.21 %, −0.11 %).

## 6. Changes made as a result of Run 3

1. E34 calibrates to the delivered load; Locust arrivals labelled Poisson (`run_sweep.py`).
2. Trace sampling now has its own RNG (results independent of logging) + regression test (28 tests total).
3. Figures F17–F21 regenerated from the new GitHub data; F18 now shows the Locust before/after and the under-delivery curve.
4. Project renamed **API Simulation Lab** (repository slug, workflow `04-resilience-failure-simulation.yml`, docs, logo).
5. Wiki/README updated with the authoritative numbers; STATUS.md rewritten.

## 7. Still open

* Locust at ≥ 460 rps: run with several worker processes (`--processes`) to remove generator saturation, then re-test the twin without needing the delivered-load correction.
* X03 and E37 have each run once on GitHub; E37 at 30 seeds would tighten the collapse-region CIs.
* Learned controllers (E32/E33) remain below tuned heuristics — see [[Scaling-Economics-and-Research-Problems]] R4.
