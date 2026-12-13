# Contributing

## Ground rules
* **Zero runtime dependencies** for the simulator and workflows (stdlib only). Optional tools (k6, Locust) are installed *inside workflow jobs only*.
* Every experiment needs: hypothesis, expected outcome, variants, primary metrics, executable checks, and a docstring stating assumptions.
* **Try to break your own check.** A check that cannot fail is decoration. Prefer relative comparisons over magic constants.
* Identical numbers across variants are a red flag (see the SJF ≡ FIFO story in [[Validation-Report-Run-1]]).
* Keep `python -m apisim run all --scale quick --seeds 1` green (it takes about a minute on a runner).

## Workflow
1. Fork → branch → add or change an experiment in `src/apisim/experiments/`.
2. `python -m unittest discover -s tests` and `python -m apisim run YOURID --scale quick`.
3. Add the ID to a workflow list (or rely on `12-full-suite.yml`, which uses the registry).
4. Run workflow 00 on your PR; paste the report excerpt in the PR description.
5. Regenerate the catalogue: `python tools/gen_catalog.py docs/catalog`.

## Style
* Experiments: `E` numbered levels, `X` extras, `S` security, `A` agentic. Units in names (`_ms`, `_rps`, `_pct`).
* Prefer small, mechanism-isolating variants over big composite ones.
* Document *negative* results; they are valuable.

## Reporting issues
Include: experiment ID, scale, seeds, commit SHA (printed in `run.log`), and the failing check text.
