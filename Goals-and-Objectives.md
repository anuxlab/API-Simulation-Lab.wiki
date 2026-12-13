# Goals and Objectives

## Vision

Build an **open, reproducible, free-to-run laboratory** for studying how API-driven systems behave under overload, failure, abuse and automation — and for comparing the *policies* (queueing, admission, retries, routing, scaling, shedding) that keep them healthy.

The unit of value is **not** "we simulated ten million requests". It is: *"under this workload, policy A gives p99 = X and goodput = Y, policy B collapses — here is why, here is the evidence, here is the config."*

## Why now: automation changes the traffic

| Trend | Effect on API load | Failure mode it amplifies |
|---|---|---|
| Cron/ETL fleets and bulk exports | Synchronised, bursty, high-volume pulls | Quota exhaustion, thundering herds ([[Findings-Agentic-and-Pipelines]] A05) |
| Webhooks and event-driven glue | Retries from many senders | Retry storms, duplicate delivery |
| **AI agents** calling LLM and tool APIs | Tight loops, parallel fan-out, aggressive retries, unbounded step counts | 429 storms, denial-of-wallet, tail-latency amplification (A01–A03) |
| Data pipelines (Kafka, queues, streaming ETL) | Backlogs, poison messages, sink slowdowns | Head-of-line blocking, lag explosions (A04) |
| Microservice sprawl | Deep call graphs and layered retries | Cascading failure, metastable states (E21–E23) |
| Bots and scraping | Cheap, distributed, adaptive | Credential stuffing, cache busting, enumeration (S01–S07) |

## Goals

| ID | Goal | Delivered by |
|---|---|---|
| G1 | Reproducible synthetic workloads (open/closed loop, spikes, ramps, heavy tails, multi-tenant) | `workload.py`, Level 1 |
| G2 | Full request-lifecycle model: admit → queue → serve → time out → retry → give up | `core.py`, `resilience.py` |
| G3 | Identify saturation points and failure thresholds | Level 2 (E03, E08, E09) |
| G4 | Resource models: workers, queues, DB pools, caches, contention | Level 3 |
| G5 | Compare scheduling / admission / balancing policies on equal footing | Levels 2, 3, 5 |
| G6 | Resilience engineering: retry amplification, breakers, cascades, recovery | Level 4 |
| G7 | Distributed realism: replicas, regions, dependencies | Levels 3, 6 |
| G8 | Intelligent control: forecasting, adaptive limits, learned controllers — **with honest baselines** | Levels 5, 6 |
| G9 | Security & abuse scenarios with *defensive* comparisons | Level 7, workflow 08 |
| G10 | Agentic AI and data-pipeline scenarios | Level 8 |
| G11 | **Validate the simulator against reality** (digital twin) | E34, workflow 10 |
| G12 | Run everything on **free GitHub runners** and commit results back | All workflows |

## Research questions

* **RQ1** — Can adaptive admission control outperform conventional static rate limiting when capacity changes? *(E25: yes — AIMD beats static limits tuned to either state.)*
* **RQ2** — Which counter-measures stop a metastable failure, and which merely delay it? *(E21, E23.)*
* **RQ3** — How accurately can a lightweight DES predict a real service's latency/throughput curve? *(E34: p50 ≤ 11.5 %, throughput ≤ 2 % in the first local calibration.)*
* **RQ4** — When does a learned controller beat a tuned heuristic? *(E32/E33: not yet, with a tiny tabular agent — reported honestly.)*
* **RQ5** — What do agentic workloads (loops, fan-out, LLM quotas) require that classic API capacity planning ignores? *(Level 8.)*

## Non-goals

* Not a replacement for load-testing your real production stack (use k6/Locust there — we provide scripts).
* Not a network-level simulator (see ns-3, OMNeT++ for packets); we model *request*-level behaviour.
* Not an attack toolkit. Offensive scenarios are modelled as workloads against *simulated or local mock* services only — see [[Security-Ethics-and-Safe-Use]].

## Success criteria

1. Every experiment states a hypothesis and **machine-checks** it on every run.
2. The engine reproduces queueing theory within a few percent (it does: [[Validation-Report-Run-1]]).
3. Results are reproducible from `(experiment, seed, scale, commit)`.
4. Anyone can fork the repo, press a button in the Actions tab, and get raw logs + plots committed back.
