# Findings — Security & Abuse (Level 7 + real probe)

> **Provenance.** Simulation tables were re-verified against the **GitHub-runner `full` scale (10 seeds)** results of workflow 12; values that moved materially are updated below, the rest agree with the earlier development run within ±8 points. Probe results are from the GitHub runner (workflow 08): **vulnerable mode 7/8 weaknesses found, secure mode 0/8.** All scenarios are **defensive** and run against simulated or local-mock services only — see [[Security-Ethics-and-Safe-Use]]; full tables: [[Results-Full-Scale]].

![Security summary](images/F15_security.png)

The theme: **a defence is only good if legitimate users survive it.** Every table reports *legitimate-user success* next to attacker suppression.

---

## S01 — Credential stuffing on `/login` **[GH, 10 seeds, 360 s]**
Login = 100 ms hashing × 8 workers (80 rps). Legit users: 30 rps (8 % typos, 100 trusted IPs). Botnet: 300 rps across 400 IPs (0.75 rps/IP), 0.3 % hit rate.

| defence | legit success | bot attempts admitted/s | bot attempts *verified*/s | accounts compromised | legit logins rejected by lockout |
|---|---|---|---|---|---|
| none | 24.3 % | 300 | 72.7 | 78.0 ± 5.1 | 0 % |
| per-IP limit 1 rps | 24.8 % | **292** | 72.5 | 79.0 ± 5.5 | 0 % |
| account lockout (5 fails → 60 s) | **14.8 %** | 80 | 44.7 | 48.7 ± 4.1 | **77.1 %** |
| global limit 90 rps | 24.3 % | 82 | 72.7 | 78.4 ± 5.4 | 0 % |
| **layered** (IP reputation + per-IP bucket + *soft* lockout sparing trusted devices) | **93.9 %** | 44 | 10.8 | **11.4 ± 2.4** | 0 % |

* **Per-IP limits are bypassed** by a botnet that stays under the per-IP rate (292 of 300 rps admitted).
* **Lockout is a denial-of-service vector:** **77 % of legitimate login attempts are rejected** and legit success *falls* to 15 %.
* A **global limit** throttles the bots but equally starves legitimate users (24 %).
* **Layered** defence gives the best legit success (94 %) **and** 6.8× fewer compromises (11 vs 78).

*Measurement note:* an early implementation counted *admitted* attempts as "processed", over-stating the undefended compromise count 4×. We now count only attempts the login service actually completed.

## S02 — Algorithmic-complexity DoS (expensive GraphQL-style queries)
20 legit clients × 20 rps (cost 1) + one attacker at **8 rps × cost 40** — 2 % of requests but **44 % of the load**; capacity 500 cost-units/s.

| defence | legit success | legit p99 (ms) |
|---|---|---|
| none | 69.5 % | 698 |
| **request-count limit** 25/s per client | 70.7 % | 687 *(no help)* |
| **cost-based limit** 40 units/s per client | 99.9 % | 180 |
| cost limit + max-complexity cap (reject cost > 10) | **100 %** | **100** |

The attacker is *under* the request limit by 3× — invisible to rate counting. Meter **cost, not count**, and reject over-complex queries outright. *Real life:* GraphQL depth/complexity limits, regex/ReDoS-prone endpoints, report generators, search with wildcards.

## S03 — Slowloris-style connection exhaustion
200 connection slots; legit 100 rps; attacker opens 20 connections/s from 30 IPs, each held ~30 s.

| defence | legit success | slot utilisation |
|---|---|---|
| none | **6.0 %** | 98 % |
| read timeout 5 s | 100 % | 50 % |
| read timeout 1 s | 100 % | 11 % |
| per-IP connection cap 5 | 100 % | 70 % |
| event-driven front-end (10 k slots) | 100 % | 5 % |

Twenty cheap, slow connections per second starve a blocking server; **any** of four standard mitigations removes the problem. The cheapest is a short header/body read timeout.

## S04 — Cache-busting scraper (random query parameters)
Legit 400 rps (Zipf keys) + scraper 650 rps with unique keys; DB capacity 500 rps.

| defence | legit success | DB load (rps) | legit p99 (ms) |
|---|---|---|---|
| none | 85.2 % | **804** | 275 |
| **normalise cache keys** (ignore unknown params) | **100 %** | **98** | 67 |
| limit cache-misses per client (20/s) | 100 % | 123 | 68 |
| both | 100 % | 98 | 67 |

One configuration line (canonical cache keys) removes **88 % of DB load**. *Real life:* CDN/WAF "query-string ignore" rules; per-client *miss* budgets.

## S05 — Object-ID enumeration (BOLA/IDOR): mitigation vs root cause
One valid token walks `/items/{id}` sequentially at 200 rps for 120 s (80 % of ids exist; none are the attacker's).

| control | records exposed |
|---|---|
| none | **19,401** |
| rate limit 20 rps/token | 1,955 (10× fewer, still leaking) |
| sequential-ID detector (block after 25) | **17** (caught in 0.2 s) |
| **object-level authorisation** | **0** |

Rate limits and anomaly detectors only change *how fast* data leaks; **only the authorisation check removes the leak** — and it is the only control that works against a *slow* attacker. Detect *and* fix.

## S06 — Window-boundary retry herd
Fixed-window limiter (300 req/s); 420 rps offered; clients retry up to 6 times.

| retry timing | success | peak ÷ mean attempt rate (100 ms bins) | p99 (ms) |
|---|---|---|---|
| retry exactly at next window (naive `Retry-After`) | **24.6 %** | **9.5×** | 6,043 |
| aligned + jitter | 71.3 % | 1.6× | 8,803 |
| exponential backoff + full jitter | **71.3 %** | **1.5×** | **4,402** |

Returning clients arrive *together* at the window edge and eat the new quota, starving fresh requests. Success triples with jitter. **Methodology note:** with 1-second metric bins aligned to the 1-second window the burst was invisible; we switched this experiment to 100 ms bins.

## S07 — Identity-provider outage: fail-closed vs fail-open vs local verification
IdP becomes 50× slower for 60 s; 5 % of traffic carries invalid tokens.

| policy | legit availability | unauthorised requests accepted | p99 (ms) |
|---|---|---|---|
| fail-closed | **0 % inside the incident window** (80.7 % whole run, diluted) | 0 | 51 |
| fail-open | 100 % | **1,056** | 104 |
| **local signed-token verification (cached keys)** | **100 %** | 110 (revoked-token lag) | **5** |

The false choice between "secure but down" and "up but open" dissolves with **local verification of signed tokens** — at the price of revocation lag, which you tune with short token lifetimes.

---

## Real probe of the mock API (workflow 08)
`security/probe.py` against `mock_api` (local): **vulnerable mode — 7 of 8 checks flag a weakness; secure mode — 0 of 8.** Checks are mapped to the OWASP API Security Top 10 (2023); see the table in [[Security-Ethics-and-Safe-Use]].

## Security playbook (distilled)
1. **Meter cost, not count.** 2. **Never rely on per-IP limits alone**; add per-account, per-token and reputation signals. 3. **Lockouts are attack surface** — spare trusted devices, prefer throttling. 4. Normalise cache keys; budget cache misses. 5. Short read timeouts + per-IP connection caps (or an async front-end). 6. Detect enumeration *and* fix authorisation. 7. Jitter every `Retry-After`. 8. Verify tokens locally; never make auth availability a single point of failure.
