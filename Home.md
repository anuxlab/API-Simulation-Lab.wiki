# API Chaos Lab — Wiki

> **Simulate overload. Break it safely. Learn how to fix it.**
> A zero-dependency discrete-event simulator plus a hybrid real-load test-bench, designed to run entirely on **free GitHub Actions runners**.

## What is this?

Modern systems are hammered by automation: cron fleets, ETL pipelines, webhooks, and increasingly **AI agents** that call APIs in tight loops, fan out to dozens of tools and retry aggressively. The failure modes — overload, retry storms, cascading failure, goodput collapse, quota exhaustion, abuse — are well known but hard to *feel* until you have caused one.

API Chaos Lab lets you cause them on purpose, cheaply and reproducibly:

| Layer | What it is | Where it runs |
|---|---|---|
| **Simulator** (`src/apisim`) | Discrete-event engine (stdlib only) modelling queues, workers, retries, breakers, limiters, caches, balancers, autoscalers | Anywhere Python 3.9+ runs; 1M logical requests ≈ 9 s |
| **Experiment suite** | **50 experiments** (49 simulation + 1 digital-twin) in 8 levels, each with a hypothesis, 2–7 variants, N seeds, 95 % CIs and *executable* hypothesis checks | Workflows 01–07, 09, 12, 13 |
| **Hybrid bench** | A real mock API (with injectable bottlenecks and planted vulnerabilities) driven by **k6, Locust and a stdlib generator** — then compared with the simulator (digital twin) | Workflows 08, 10 |
| **Scale bench** | 100 k / 1 M / 10 M logical requests: speed, memory, accuracy vs queueing theory | Workflow 11 |

Every workflow commits its **raw logs, CSVs, plots and a summary back to the repository**.

## Start here

1. [[Goals-and-Objectives]] — why this exists and what questions it answers
2. [[Architecture]] — how the pieces fit together
3. [[Experiment-Design-Methodology]] — how we keep it scientific
4. [[Workflows-and-Commands]] — click-by-click and command-line usage
5. [[Validation-Report-Run-1]] — **an audit of the first real GitHub run** (31/31 checks, simulator within 0.2–1.5 % of Erlang-C, and the bugs the audit caught)
6. Findings: [[Findings-Level-1-2]] · [[Findings-Level-3-4]] · [[Findings-Level-5-6]] · [[Findings-Security-and-Abuse]] · [[Findings-Agentic-and-Pipelines]]
7. [[Hybrid-Real-Load-and-Digital-Twin]] — simulator vs a real server
8. [[Innovative-Learnings]] — 14 counter-intuitive lessons
9. [[Production-Playbook]] — turning results into configuration and runbooks

## Headline results (validated on a GitHub-hosted runner)

* After a **6-second** spike, an unbounded queue leaves goodput at **zero for ~38 s**; a bounded queue recovers in **0.5 s** (E07).
* A queue's cliff is **queue size ÷ service rate ≥ client timeout** (Little's law): q=200 → 76 % good, q=1000 → **0.7 %** (E09).
* **LIFO or a 200 ms queue timeout rescues ~66 % of traffic** under 1.5× overload where FIFO delivers **<1 %** (E10).
* A closed-loop load generator and an open-loop one show **identical throughput (500.6 rps)** while latency differs **120×** (X01) — the coordinated-omission trap.
* The simulator reproduces M/M/c theory to **0.2–1.5 %** over ρ = 0.2–0.95 (E03), and predicted a real server's p50 within **11.5 %**, p95 within **8 %**, throughput within **2 %** (E34).

See [[Innovative-Learnings]] for the rest.
