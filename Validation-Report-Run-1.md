# Validation Report — Run 1 (first real GitHub execution)

*Evidence base:* workflow logs and results uploaded from the first manual runs of workflows **00, 01 and 02** on GitHub-hosted runners. This page records what was checked, what held, what the audit found wrong with *our own* experiments, and what was changed as a result.

## 1. Environment (from the run logs)

| Item | Value |
|---|---|
| Repository | `anuxlab/API-Simulation-Lab` (branch `main`) |
| Runner | GitHub-hosted, label `ubuntu-latest` → image **ubuntu-26.04** (20261129.15.1), Azure *eastus2* |
| Kernel / Python | Linux 7.0.0-1020-azure · **Python 3.12.16** |
| Workflow 00 | 14 unit/statistical tests in **4.8 s**; smoke of 13 experiments, **31 checks passed / 0 failed**, ~9 s total |
| Workflows 01 & 02 | `scale=full` → **10 seeds**, 2× duration; commits `31163fb14936` (01) and `7da9aa075acf` (02) |
| Result | **13 experiments, 31 / 31 hypothesis checks passed** |

~~Takeaway for planning: the runner executes the engine several times faster than a 1-vCPU development sandbox.~~ **Retracted:** the Run-2 scale benchmark showed the runner and the sandbox are equally fast for single-thread CPU-bound work (1 M requests: 8.79 s vs 8.7 s) — see [[Validation-Report-Run-2]] §2.

## 2. Does the simulator match theory? (E01–E03)

**E03 — mean latency vs the Erlang-C (M/M/c) closed form**, c = 10 workers, μ = 50/s per worker, 10 seeds:

| ρ | simulated mean (ms) | theory (ms) | ratio |
|---|---|---|---|
| 0.20 | 20.0 ± 0.1 | 20.0 | 0.999 |
| 0.50 | 20.2 ± 0.1 | 20.1 | 1.001 |
| 0.80 | 24.0 ± 0.2 | 24.1 | 0.998 |
| 0.90 | 33.4 ± 1.0 | 33.4 | 1.001 |
| 0.95 | 53.8 ± 5.6 | 53.0 | 1.015 |
| 1.00 | 483 ± 141 | ∞ | – (random-walk regime, wide CI as expected) |
| 1.20 | 19,950 ± 356 | ∞ | – (unstable: queue grows ≈ linearly) |

Measured utilisation equalled ρ (20.0, 50.1, 79.9, 89.9, 94.9, 99.6, 100 %). Throughput saturated at 498.8–500.6 rps = capacity.

**E01** — const service: 50.0 rps, p50 20.2 ms (the 0.2 ms is the 1 % log-histogram bucket width); exponential service: p50 = 13.8 ms (= ln 2 × 20) and p99 = 91.9 ms (= ln 100 × 20). Single-client queue length: 0.

**E02** — makespan of a 1,000-request burst: c = 1 → 19.99 s (theory 20.00); c = 10 → 2.03 s (2.00); c = 50 → 0.47 s (0.40); **c = 200 → 0.20 s (0.10)**. The divergence at high c is the **straggler effect**: N·S/c uses means; the finish time is set by the *slowest of c workers each doing ~N/c random jobs*. This became a documented finding and a new check (see §5).

**Verdict:** engine fidelity is within **0.2–1.5 %** of closed-form queueing theory wherever the theory exists.

## 3. Integrity audit of the committed artefacts

| Check | Result |
|---|---|
| Rows in `raw_per_seed.csv` = variants × seeds | ✅ for all 13 experiments |
| Request conservation (`ok + rejected + timeout + error + shed + breaker + in-flight = 100 %`) | ✅ max error **0.0000** |
| SVGs well-formed XML | ✅ 0 invalid of all plots |
| Time-series and traces present and non-empty | ✅ |
| Seed-to-seed CIs sensible | ✅ (wide only where heavy tails or ρ→1 predict it) |

## 4. What the audit found wrong with our own work

A passing check proves little if the check is weak. Reading the numbers (not just ✅) surfaced these issues, all fixed:

| # | Finding in the real data | Diagnosis | Fix |
|---|---|---|---|
| 1 | **E10 `sjf` was bit-identical to `fifo`** (critical p99 983 ± 9 for both) | All requests had equal size, so SJF degenerates to FIFO — a meaningless variant | Replaced by *FIFO + 200 ms queue timeout*; SJF stays in E05 where sizes vary |
| 2 | E06: our *Expected outcome* said Pareto(1.8) has the worst p99; measured p99: lognormal(cv 2) **186 ms** > Pareto **148 ± 41 ms** | Pareto's p99 is *not* extreme; its danger is infinite variance (CI ±28 %) and the far tail | Expectation rewritten; **p99.9** added to all results |
| 3 | E02 theory mismatch at c = 200 (2×) | Straggler effect (means-only formula) | New scalars `makespan_theory_s`, `straggler_factor` + check |
| 4 | E05 check "SJF lowers p50" passed on 13 ± 1 vs 12 ± 0 — **fragile** | The robust effect is on the *mean* (36 → 27 ms, −25 %) while p99 is unchanged | Checks now assert mean-latency gain and tail non-improvement |
| 5 | Trace samples contained only the first ~200 requests of each run | Warm-up bias: ρ = 1.2 runs showed healthy early latency | Replaced by **reservoir sampling** over the whole run |
| 6 | 5.9 MB per 13-experiment run; 87 % CSV + JSONL | Uncompressed per-second series and traces | Gzip; 150 traces per variant; `latest/` keeps light files only |
| 7 | Plot defects seen when rendering the real SVGs: overlapping marker labels ("spikespike onoff"), truncated legends, identical series hiding each other | Cosmetic but misleading | Staggered markers, wider legends, dash patterns per series |
| 8 | E07: `bounded_q200` and `bounded_q200_drop_expired` were identical | Not a bug: with queue wait ≤ 0.4 s < 1 s timeout nothing ever expires | Recorded as a **finding** with an explicit check |

Checks grew from **31 → 40** for Levels 1–2 because each finding became a permanent regression test.

## 5. New insights captured from the data

* **E09 / Little's law cliff.** q = 200 → 75.9 % good (p99 507 ms); q = 1000 → **0.7 %** good because queue wait = 1000/500 = 2 s = the client timeout. The cliff is exactly where `queue_cap ÷ service_rate ≥ timeout`. A queue of 0 loses 10 points vs a queue of 10 (statistical multiplexing absorbs Poisson micro-bursts).
* **E10.** FIFO collapses to 0.8 % for *every* class; LIFO delivers 66.6 % to every class without any notion of priority; strict priority gives critical 100 % but normal 7.9 % and batch 0 %.
* **E12.** `block_producer` and `unbounded_buffer` have *identical* p99 (78,986 ms): backpressure relocates the queue (59,810 items upstream) — it protects memory, not latency.
* **X01.** Open and closed loop report the **same throughput (500.6 rps)** but p99 78,986 ms vs 650 ms. Dashboards that only plot throughput cannot tell a healthy closed-loop test from a dead system.

## 6. Reproducing this report (automated)

```bash
python tools/audit_results.py results/runs     # row counts, conservation, SVG validity, verdicts, E03 vs Erlang-C
```

Manual one-liner:

```bash
# from the committed results (or the artifacts you downloaded)
python - <<'PY'
import json,glob
for p in sorted(glob.glob("results/runs/*/*/summary.json")):
    s=json.load(open(p)); print(s["experiment"], s["scale"], s["seeds"], f'{sum(v["pass"] for v in s["verdicts"])}/{len(s["verdicts"])}')
PY
```

## 7. Open items after Run 1

* Levels 3–8 and workflows 03–13 have not yet been executed on GitHub — their first runs are the next validation step; development runs are summarised in [[Findings-Level-3-4]] and following pages.
* Hybrid experiment E34 has been validated locally (stdlib generator vs mock API); the k6 and Locust legs of workflow 10 are untested until the first Actions run.
