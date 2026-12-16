# API Simulation Lab — Wiki

> **Simulate overload. Break it safely. Learn how to fix it.**
> A zero-dependency discrete-event simulator plus a hybrid real-load test-bench, designed to run entirely on **free GitHub Actions runners**.

## What is this?

Modern systems are hammered by automation: cron fleets, ETL pipelines, webhooks, and increasingly **AI agents** that call APIs in tight loops, fan out to dozens of tools and retry aggressively. The failure modes — overload, retry storms, cascading failure, goodput collapse, quota exhaustion, abuse — are well known but hard to *feel* until you have caused one.

API Simulation Lab lets you cause them on purpose, cheaply and reproducibly:

| Layer | What it is | Where it runs |
|---|---|---|
| **Simulator** (`src/apisim`) | Discrete-event engine (stdlib only) modelling queues, workers, retries, breakers, limiters, caches, balancers, autoscalers | Anywhere Python 3.9+ runs; 1M logical requests ≈ 9 s |
| **Experiment suite** | **52 experiments** (51 simulation + 1 digital-twin) in 9 levels, each with a hypothesis, 2–7 variants, N seeds, 95 % CIs and *executable* hypothesis checks | Workflows 01–07, 09, 12, 13 |
| **Hybrid bench** | A real mock API (with injectable bottlenecks and planted vulnerabilities) driven by **k6, Locust and a stdlib generator** — then compared with the simulator (digital twin) | Workflows 08, 10 |
| **Scale bench** | 100 k / 1 M / 10 M logical requests: speed, memory, accuracy vs queueing theory | Workflow 11 |

Every workflow commits its **raw logs, CSVs, plots and a summary back to the repository**.

## Start here

1. **See it:** [[Visual-Gallery]] — 24 figures and flowcharts of real API bottlenecks, from the GitHub runs
2. **Learn from the industry:** [[Case-Studies]] — 10 publicly documented incidents (AWS, Cloudflare, Google, GitHub, Slack, OpenAI, Stripe) with their fixes and the lab experiment that reproduces each mechanism
3. **Apply it:** [[Design-Patterns]] — tested code for 12 overload-safety patterns + an HTTP/API contract checklist · [[Production-Playbook]]
4. **Scale it:** [[Scaling-Economics-and-Research-Problems]] — growth ceilings (USL), bandwidth cost, 12 open research problems
5. **Trust it:** [[Validation-Report-Run-1]] · [[Validation-Report-Run-2]] · [[Validation-Report-Run-3]] · [[Results-Full-Scale]] (every experiment, auto-generated)
6. **Understand it:** [[Goals-and-Objectives]] · [[Architecture]] · [[Experiment-Design-Methodology]] · [[Assumptions-and-Limitations]] · [[Workflows-and-Commands]]
7. **Findings:** [[Findings-Level-1-2]] · [[Findings-Level-3-4]] · [[Findings-Level-5-6]] · [[Findings-Security-and-Abuse]] · [[Findings-Agentic-and-Pipelines]] · [[Hybrid-Real-Load-and-Digital-Twin]] · [[Innovative-Learnings]]

## Headline results (GitHub runners, `full` scale, 10 seeds unless noted)

![Retry storm](images/F06c_retry_summary.png)

* After a **6-second** spike, an unbounded queue leaves goodput at **zero for ~38 s**; a bounded queue recovers in **0.5 s** (E07).
* **Retries without a budget + breaker never recover: 30 of 30 seeds** for four retry policies, including exponential backoff with full jitter (E21). Budget + breaker: **0.5 ± 0.24 s**.
* A queue's cliff is **queue size ÷ service rate ≥ client timeout** (Little's law): q=200 → 76 % good, q=1000 → **0.7 %** (E09).
* **Failover without headroom** takes healthy regions from **100 % → 24 % good** inside the outage window (E35).
* **Same server, same mean load, three load generators → 10 %, 11 % and 47 % shed** (stdlib, k6, original Locust): arrival *burstiness* decides shedding (X03 reproduces it: 43 %). Fixing Locust exposed a second effect — single-process **under-delivery** (89 % at 600 rps).
* **Every architecture has a growth ceiling** (USL): shared-state collapses at 32× growth; at 20 KB payloads **egress is 12× the compute bill** (E37).
* The simulator matches M/M/c theory to **0.2–1.5 %**, predicts a real server's throughput within **0.9–1.7 %** with **all three** load generators (stdlib, k6, Locust), is **bit-identical across independent GitHub runs (99.8 % of 1,111 metric means)**, and simulates **10 M requests in 116–120 s at 18 MB**.

See [[Innovative-Learnings]] and [[Case-Studies]] for the rest.
