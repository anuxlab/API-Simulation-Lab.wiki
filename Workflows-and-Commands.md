# Workflows and Commands

All workflows are **manual** (`workflow_dispatch`) except CI (00), which also runs on pull requests. Open **Actions → pick a workflow → Run workflow**.

> One-time repo setting: **Settings → Actions → General → Workflow permissions → "Read and write permissions"**, otherwise the commit-back step cannot push.

## The workflow catalogue

| # | File | What it runs | Matrix | Typical wall time* | Commits back |
|---|---|---|---|---|---|
| 00 | `00-ci-validate.yml` | 14 unit/statistical tests + smoke run of every simulation experiment (quick, 1 seed) | – | **~10 s** tests+13 exps measured; ~1 min for all 50 | no |
| 01 | `01-fundamentals.yml` | **E01–E06, X01, X03** fundamentals (incl. arrival burstiness) | 8 | ≤ 75 s at `full` | ✅ |
| 02 | `02-overload-queues.yml` | **E07–E12** overload, queues, admission, backpressure | 6 | ≤ 150 s at `full` | ✅ |
| 03 | `03-distributed-architecture.yml` | **E13–E18, X02** LB, fan-out, shared DB, cache, stampede, pools | 7 | minutes | ✅ |
| 04 | `04-resilience-failure-simulation.yml` | **E19–E24** failures, timeouts, retry storms, breakers, cascades, recovery | 6 | minutes (E21/E23 heaviest) | ✅ |
| 05 | `05-research-optimization.yml` | **E25–E30** adaptive limits, gray failure, EDF, fairness, autoscaling, Pareto | 6 | minutes | ✅ |
| 06 | `06-intelligent-systems.yml` | **E31–E33, E35, E36** forecasting, Q-learning, multi-region, self-healing | 5 | minutes (RL trains per seed) | ✅ |
| 07 | `07-security-abuse-simulation.yml` | **S01–S07** abuse/DoS scenarios | 7 | minutes | ✅ |
| 08 | `08-security-probe-real.yml` | Defensive probe of the **real mock API**: vulnerable vs secure | 2 | < 2 min | ✅ |
| 09 | `09-agentic-and-pipelines.yml` | **A01–A05** LLM quotas, loops, fan-out, ETL, bulk fetch | 5 | minutes | ✅ |
| 10 | `10-hybrid-real-load.yml` | Real load via **stdlib / k6 / Locust** → digital-twin **E34** | 3 | ~(rates × duration) ≈ 3–5 min | ✅ |
| 11 | `11-scale-benchmark.yml` | **100 k / 1 M / 10 M** logical requests | 3 | **measured (2 runs):** 10 M = 116–120 s, 18 MB; 1 M = 6–9 s | ✅ |
| 12 | `12-full-suite.yml` | **All 51 simulation experiments** in one matrix | 51 | **measured:** 49 experiments = 6,847 s ≈ 1.9 runner-hours; critical path E23 ≈ 20 min | ✅ |
| 13 | `13-custom-experiments.yml` | **Your choice** of IDs/levels, seeds (e.g. 30), scale | n | E21 × 30 seeds = 1,887 s | ✅ |
| 14 | `14-scaling-economics.yml` | **E37** growth, USL ceilings, cost per good request | 1 | **measured:** 1,028 s at `full`, 10 seeds | ✅ |
| – | `_run-sim.yml` | reusable engine behind 01–07, 09, 12, 13 | – | – | – |

\* Measured on GitHub-hosted runners (Ubuntu 26.04, Azure eastus2, Python 3.12). Runner speed for CPU-bound single-thread work ≈ the 1-vCPU development sandbox (1 M requests: 8.8 s vs 8.7 s). Full per-experiment timings: [[Validation-Report-Run-2]].

### Inputs common to the simulation workflows

| Input | Meaning |
|---|---|
| `scale` | `quick` (2 seeds, short) · `standard` (5 seeds) · `full` (10 seeds, 2× duration) |
| `seeds` | Override seeds per variant (e.g. `30` for very tight CIs) |
| `commit` | Whether to commit outputs back to the repo (artifacts are always uploaded, 30-day retention) |

## What each run produces

Per experiment, under `results/runs/<UTC stamp>_<tag>/<EXP>/` (and a copy of the lightweight files under `results/latest/<EXP>/`):

| File | Content |
|---|---|
| `report.md` | Hypothesis, expected outcome, design, result table (mean ± 95 % CI), **✅/❌ hypothesis checks**, plots |
| `summary.json` / `summary.csv` | Aggregates per variant and metric |
| `raw_per_seed.csv` | One row per (variant, seed) — the raw data |
| `timeseries_seed1.csv.gz` | Per-second series (offered, ok, p99, queue, util, workers …) for seed 1 |
| `trace_sample.jsonl.gz` | Unbiased reservoir sample of per-request traces (id, tenant, attempts, outcome, latency) |
| `run.log` / `console.log` | **Raw logs**: every variant × seed with wall time and key metrics, plus verdict lines |
| `config.json` | Variants, scale, seeds, commit SHA, Python and platform |
| `*.svg` | `ts_*.svg` time-series overlays, `bar_*.svg` mean ± CI bars (render natively on GitHub) |

`results/INDEX.md` and the table between `<!-- RESULTS:START -->` / `<!-- RESULTS:END -->` in the README are regenerated on every publish.

## Local commands

```bash
# no dependencies beyond Python ≥ 3.9
git clone https://github.com/<you>/API-Simulation-Lab && cd API-Simulation-Lab
export PYTHONPATH=src

python -m apisim list                                   # all experiments
python -m apisim run E21 --scale quick --seeds 2        # one experiment
python -m apisim run L4 --scale standard                # a whole level
python -m apisim run E21 E23 S01 --seeds 30 --scale full --out results/runs/mine
python -m apisim run all --scale quick --seeds 1        # smoke everything (≈ 1 min on a runner)
python -m apisim bench --requests 1000000               # scale benchmark
python -m apisim report                                  # rebuild results/INDEX.md and the README table
python -m unittest discover -s tests -v                  # 14 tests
python tools/gen_catalog.py docs/catalog                 # regenerate the catalogue from the registry
```

### Real-load bench, locally

```bash
python mock_api/server.py --port 8080 --workers 8 --service-ms 20 --max-queue 64 &
python loadgen/run_sweep.py --tool stdlib --rates 20,200,360,600 --duration 10 --out data/hybrid_measurements.json
APISIM_HYBRID_DATA=data/hybrid_measurements.json python -m apisim run E34 --scale standard

# k6 (open model) and Locust, same server:
k6 run -e RPS=200 -e DURATION=20s loadgen/k6_script.js
locust -f loadgen/locustfile.py --headless -u 200 -r 200 -t 20s --host http://127.0.0.1:8080

# defensive probe (vulnerable mode exists only for this):
python mock_api/server.py --port 8081 --secure 0 &  python security/probe.py --url http://127.0.0.1:8081 --mode vulnerable --out /tmp/p
```

## Retention and repository hygiene

* A 13-experiment `full` run was **5.9 MB** before gzip; time-series CSV and traces were 87 % of it. They are now gzipped and trace samples are capped at 150 per variant.
* `results/latest/` contains only light files; `results/runs/` is append-only history.
* To prune old runs: `git rm -r results/runs/<old stamps>` (history remains in git; consider `git filter-repo` only if the repo grows past a few hundred MB).

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Publish job: `remote: Permission denied` | Enable *Read and write permissions* for workflows (see top). |
| `push rejected` | Two publishes raced — handled by `concurrency: publish-results` and rebase-retry; re-run the publish job. |
| Workflow 12 is slow to start | 51 jobs vs 20 concurrent runners on the free plan — they queue; it is expected. |
| Matrix job marked failed but artifacts/results exist | A `... \| tee dir/file` before `dir` exists (this was workflow 11's Run-2 bug, now fixed): create the directory and use `set -o pipefail`. |
| E34 shows "skipped" | No measurement file: run workflow 10 first (or `run_sweep.py` locally). |
| Locust sheds/undershoots vs k6/stdlib | Phase-locked users (old file) or single-process saturation: compare `ok_rps ÷ (1 − err%)` with the nominal rate; use the de-synchronised `locustfile.py` and `--processes` for ≥ 400 rps. E34 calibrates to the delivered load. |
| Hybrid numbers vary run to run | Shared-CPU noise on hosted runners; compare error percentages, not absolute latencies. |
| `recovery_s = ∞ (never)` | Not a bug: the system stayed overloaded after the fault ended (metastable). |
