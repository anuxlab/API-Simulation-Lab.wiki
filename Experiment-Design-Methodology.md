# Experiment Design & Methodology

## The anatomy of an experiment

```python
@experiment("E21", level=4, title="Retry amplification & metastable failure …",
            hypothesis="Aggressive retries during a transient dip multiply load …",
            expected="immediate retries: worst recovery; budget+breaker: ≤1.1× amplification …",
            variants=lambda ctx: [{"name": "none"}, {"name": "immediate_x3"}, …],
            primary=("attempts_per_req", "recovery_s", "good_pct"),
            verify=lambda agg: [chk("budget caps amplification ≤1.15×", …), …])
def e21(variant, seed, ctx) -> Result: …
```

Each experiment declares **what it believes** (hypothesis), **what should happen** (expected outcome), **what is compared** (variants), **what is measured** (primary metrics) and **how to falsify it** (`verify`). The runner executes `variants × seeds`, aggregates, evaluates the checks and writes the verdicts into `summary.json` and `report.md` (✅/❌). A failing check is a *result*, not an error: it means either the hypothesis or the model is wrong, and both are worth knowing.

## Statistical practice

| Practice | How |
|---|---|
| Multiple independent seeds | `quick` = 2 · `standard` = 5 · `full` = 10 (override with `--seeds`, e.g. 30 via workflow 13) |
| Confidence intervals | Mean ± t-based 95 % CI across seeds, shown in every table |
| Common random numbers | Arrival stream depends only on the seed → policy variants face identical traffic |
| No averages-only reporting | p50 / p95 / p99 / **p99.9**, plus goodput, rejection, timeout, wasted work |
| Fault experiments are measured **inside the fault window** | `win_*` metrics are independent of run length; whole-run means are diluted at `full` scale (E26/E35/S07 checks failed on GitHub for exactly this reason — [[Validation-Report-Run-2]]) |
| Match the generator's arrival process | Poisson vs evenly-spaced vs phase-locked arrivals shed 0 %, 0 % and 43 % at the same mean rate (X03); the digital twin takes the arrival process from the measurement file |
| Infinite results are data | `recovery_s = ∞` means *metastable* (never recovered), reported as "∞ (never)" |
| Heavy tails need more seeds | Pareto α=1.8 has infinite variance: CI of ±25 % at 10 seeds (E05/E06) |

## Metrics glossary (what the columns mean)

* **offered_rps** — logical requests the workload generates.
* **attempts_per_req** — server-bound attempts ÷ logical requests: **retry amplification**.
* **ok_pct** — share of logical requests that eventually succeeded.
* **good_pct / good_rps** — successes *within the SLO* (default 500 ms end-to-end): **goodput**.
* **rejected / timeout / error / shed / breaker %** — final-outcome breakdown.
* **wasted_responses** — completions delivered after the client gave up (**zombie work**).
* **recovery_s** — seconds after a fault/spike ends until p99 ≤ SLO for 3 consecutive bins.
* **max_queue / util_pct / worker_seconds** — saturation and cost proxies.

## Scales

| Scale | Seeds | Duration × | Purpose |
|---|---|---|---|
| `quick` | 2 | 0.35 (floors apply) | CI smoke, development |
| `standard` | 5 | 1 | normal evidence |
| `full` | 10 | 2 | publication-grade tables (used in the first GitHub validation) |

> Note: some experiments floor their duration (e.g. E21 ≥ 170 s) because *recovery* is an absolute-time phenomenon — a spike's backlog takes the same wall time to drain regardless of scale.

## Experimental design patterns used

1. **Parameter sweep** — E03 (ρ), E09 (queue size), E18 (pool size), E30 (config grid).
2. **A/B/n policy comparison** — E10, E11, E13, E14, E26, E27.
3. **Fault injection with recovery measurement** — E07, E21, E22, E23, E24, E35, E36.
4. **Mechanism isolation** — E16 (bounded app queues isolate the DB plateau from queue collapse).
5. **Theory cross-check** — E01–E03, E19, E24 (closed-form baselines).
6. **Honest negative results** — E32/E33: a learned controller is reported even when it loses to a heuristic.
7. **Sim-to-real validation** — E34 (digital twin).

## Threats to validity (and what we do about them)

| Threat | Mitigation |
|---|---|
| Model ≠ reality | E34 compares against a real server; the model is only claimed valid where E34 supports it |
| Hypothesis written *after* seeing results | Hypotheses + checks live in code and are version-controlled; audit fixes are recorded ([[Validation-Report-Run-1]]) |
| Cherry-picked seeds | All seeds reported; raw per-seed CSV committed |
| Degenerate variants (e.g. SJF with equal sizes ≡ FIFO) | Caught in the first audit; identical numbers across variants are treated as a red flag |
| Metric artefacts | e.g. bin-quantised makespan (fixed), shed notices counted as "wasted work" (fixed) — see the validation report |
| Runner variance (noisy neighbours) | Simulation is deterministic given seed; only hybrid experiments (10) are sensitive — they use ratios and tolerances |

## How to add an experiment

1. Create a function with `@experiment(...)` in `src/apisim/experiments/`.
2. Build the system with `World`, drive it with `w.open(...)`/`w.closed(...)`, return `w.result(...)`.
3. Write `verify` checks that encode your hypothesis (use relative comparisons, not magic constants where possible).
4. Run `python -m apisim run YOURID --scale quick`; inspect `report.md`; **try to make your own check fail**.
5. Add the ID to a workflow file's list.
