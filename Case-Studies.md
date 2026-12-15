# Case Studies — Real API & Platform Failures, Publicly Acknowledged

Every case below comes from a **primary source: the company's own post-incident report** (links at the end of each case). We summarise in our own words, name what the company said it changed, and connect each incident to an experiment in this lab that reproduces the *mechanism* — not the company's system. Durations and details are as stated by the companies; verify against the source before quoting.

> **Why this matters for growth and cost.** As user bases and bandwidth grow, systems are pushed toward the edges of their limits: configuration size limits, scaling limits of managed components, quota limits, coordination limits. Almost every incident below is a *limit that nobody knew they were near* meeting a *positive-feedback loop* (retries, restarts, autoscaling, failover) that turned a small trigger into a large outage. See also [[Scaling-Economics-and-Research-Problems]].

## 0. The common anatomy

```mermaid
flowchart LR
  T["TRIGGER<br/>bad config · operator typo ·<br/>latent bug · traffic surge · network blip"] --> A["AMPLIFIER<br/>retries · restarts · autoscaling ·<br/>failover · fan-out · herd"]
  A --> S["SUSTAINING EFFECT<br/>queues full of zombie work ·<br/>cold caches · lost leases ·<br/>unbounded backlog"]
  S --> R["SLOW RECOVERY<br/>tools depend on the broken system ·<br/>global blast radius ·<br/>manual steps"]
  S -. "trigger already gone:<br/>METASTABLE" .-> S
  style T fill:#fde7c8,stroke:#e69f00
  style A fill:#f7c6c6,stroke:#d55e00
  style S fill:#f7c6c6,stroke:#d55e00
  style R fill:#dbe9f7,stroke:#0072B2
```

A systematic study of public incidents (Huang et al., OSDI 2022, *Metastable Failures in the Wild*) examined **22 metastable failures from 11 organisations**; it reports that metastable failures appeared in at least 4 of 15 major AWS outages over a decade, and that **retry policy was the most common sustaining effect (over half of cases)**. That is exactly the dynamic reproduced in our headline experiment E21 ([[Findings-Level-3-4]], F4.3).

## Summary matrix

| # | Incident | Trigger | Amplifier / sustaining effect | Lab experiments | Preventive pattern |
|---|---|---|---|---|---|
| 1 | AWS S3, Feb 2017 | operator input typo removed too much capacity | cold restart of index/placement subsystems; huge blast radius | E24, E23, E35 | rate-limit destructive actions; **cells** |
| 2 | Cloudflare, Jul 2019 | regex rule with catastrophic backtracking | CPU exhaustion on every edge node; global instant deploy | S02, E18 | CPU/cost budgets; **staged rollout** |
| 3 | GitHub, Oct 2018 | 43-second network partition | automated failover promoted a non-replicated primary → data divergence | E35, E36, E24 | guard failover automation; consensus |
| 4 | Slack, Jan 2021 | post-holiday traffic surge | managed network gateway under-scaled; autoscaling hit provisioning limits | E29, E37, A04 | load-test the *scaler*; scale ahead of known peaks |
| 5 | AWS us-east-1, Dec 2021 | automated scaling of an internal service | client behaviour + a latent back-off defect → persistent network congestion | E21, E23, A01 | **jitter + budget + breaker**; separate control & data paths |
| 6 | OpenAI, Dec 2024 | new telemetry service rollout | every node hammered the Kubernetes API; DNS discovery (control plane) expired | E23, S07 | phased rollout; **decouple data/control plane**; break-glass |
| 7 | Google Cloud, Jun 2025 | blank fields in a globally replicated quota policy | null-pointer crash loops; restart herd without jitter | E21, S07, E36 | feature flags; **randomised backoff**; staged config propagation |
| 8 | AWS DynamoDB / us-east-1, Oct 2025 | race condition in DNS automation → empty record | dependent services' lease/health machinery collapsed; long backlog drain | E24, E21, E23 | guard automation; test recovery paths |
| 9 | Cloudflare, Nov 2025 | generated bot-management file doubled in size | proxy exceeded a preallocated limit and panicked; file kept propagating | S07, S02, E36 | treat internal config like untrusted input; kill switches |
| 10 | Stripe (preventive) | — | four layered limiters & load shedders | E11, E25, E27, S02 | **cost-aware limits + priority shedding** |

---

## Case 1 — AWS S3, 28 February 2017: one mistyped input, one very large blast radius

**What happened.** While debugging slowness in the S3 billing system, an authorised engineer ran an established playbook command intended to remove a small number of servers from a subsystem. One input was entered incorrectly and a **much larger set of servers was removed**, including capacity for two critical subsystems (the *index* and *placement* subsystems). Both needed a **full restart**, which had not been exercised at that scale for years, and index recovery took longer than expected. Services that depend on S3 — and AWS's own status dashboard — were affected.

**What AWS said it changed (their post-event summary).** The capacity-removal tool was modified to **remove capacity more slowly** and to **refuse to take a subsystem below its minimum required capacity**; other operational tools were audited for similar safety checks; S3 subsystems were to be **refactored into smaller "cells"** to limit blast radius and speed recovery; and the status dashboard was changed to **no longer depend on S3** in the region.

**Lab connection.** Recovery time is arithmetic — *backlog ÷ spare capacity* ([[Findings-Level-3-4]] F4.6, E24: 30 s outage at ρ = 0.9 needs ≈ 270 s to drain, 9× the outage). Smaller cells = smaller blast radius = less to restart (E23/E35: shared components turn local faults global).

**Pattern.** *Guardrails on destructive operations* — meter them like requests:

```python
# examples/patterns.py: TokenBucket meters even administrative actions
decommission = TokenBucket(rate=1/60, burst=2)           # at most ~1 server per minute, burst of 2
if not decommission.allow() or remaining_capacity(subsystem) - n < MIN_CAPACITY:
    raise PermissionError("capacity floor / rate limit: use --force with two-person approval")
```

Source: AWS, *Summary of the Amazon S3 Service Disruption in the Northern Virginia (US-EAST-1) Region* — https://aws.amazon.com/message/41926/

---

## Case 2 — Cloudflare, 2 July 2019: a regular expression that ate every CPU

**What happened.** A new rule deployed to the Web Application Firewall contained a regular expression prone to **catastrophic backtracking**. Deployed globally in one step, it drove CPU on edge machines to saturation and caused a roughly **27-minute** global outage of traffic served through those machines. A CPU-protection mechanism that would have limited regex execution had been **removed in an earlier refactoring**.

**Remediation noted by Cloudflare.** Re-introduce protection against runaway regex CPU, move to regex engines with **linear-time guarantees**, add performance profiling to rule testing, and put WAF changes through **staged rollout** like other software releases.

**Lab connection.** This is the *algorithmic-complexity DoS* of S02, except the "attacker" was a rule: a small number of expensive operations consumed most capacity while request *counts* looked normal. S02 shows that counting requests is useless (legit success 70.7 % vs 69.5 % with a request-count limit) while **cost-based limiting restored 99.9 %**. E18 shows CPU contention turning added concurrency into lower throughput.

**Pattern.** Bound the *work* a single request may do (CPU time, memory, query depth); roll out rule/config changes progressively; keep the guardrail even when refactoring.

Source: Cloudflare, *Details of the Cloudflare outage on July 2, 2019* — https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/

---

## Case 3 — GitHub, 21 October 2018: 43 seconds of partition, 24 hours of degradation

**What happened.** Routine maintenance replaced failing network equipment, causing a **43-second loss of connectivity** between GitHub's US East Coast network hub and its primary East Coast data centre. Automated MySQL topology management (*Orchestrator*) reacted by **promoting West Coast replicas to primary**, while the original primaries held writes that had not replicated. The two sides had diverged; applications also expected low-latency local primaries and now crossed the country. GitHub chose to **preserve data integrity over fast recovery**, and service was degraded for **24 hours 11 minutes** while data was reconciled and replicas rebuilt.

**Follow-ups described.** Reviewing failover automation and topology so that automated promotion cannot silently cross regions, strengthening multi-site resilience, and improving incident communication.

**Lab connection.** Automation that acts *correctly under its own model* but wrongly under reality is the E35 lesson: naive failover without headroom took surviving regions from **100 % to 24 % good** inside the outage window. E24 shows why a short outage can have a long tail: the *backlog* (here, divergent data to reconcile) drains at spare capacity. E36 quantifies how much automation (auto-restart, ejection, N+1) buys — and the GitHub case adds the caveat that automation needs **guard-rails against irreversible actions**.

**Pattern.** Make failover decisions with **quorum/consensus**, forbid automatic cross-region promotion unless replication state is proven, rehearse the manual path.

Source: GitHub, *October 21 post-incident analysis* — https://github.blog/2018/10/30/oct21-post-incident-analysis/

---

## Case 4 — Slack, 4 January 2021: the autoscaler needed capacity the platform could not provide

**What happened.** On the first working Monday after the holidays Slack saw a sharp traffic surge. A managed AWS network gateway component (Transit Gateway) in their path became **saturated** and did not scale fast enough; as latency and errors rose, Slack's **autoscaling and provisioning machinery was itself overloaded** and hit internal limits while trying to add web capacity, so recovery was slow.

**Follow-ups described by Slack.** Load-testing the provisioning service at the scale it may need during an incident, revisiting scaling settings and limits, working with AWS on pre-scaling the gateway, and adding monitoring on network/packet-rate saturation.

**Lab connection.** E29 shows reactive scaling is "one step late" because provisioning has delay; E37 shows capacity per replica *falls* as the fleet grows (coordination), so a scaler that assumes linear gain over-promises. A04 shows an arrival-rate-based scaler can be **blind** to the real bottleneck (bit-identical to no scaler), while a backlog-aware one cut backlog 75 %.

**Pattern.** *Load-test the scaler, not just the service*; scale ahead of **known** peaks (calendar-driven pre-warming); track saturation of **managed** components with provider quotas/limits as first-class SLOs.

Source: Slack Engineering, *Slack's Outage on January 4th 2021* — https://slack.engineering/slacks-outage-on-january-4th-2021

---

## Case 5 — AWS us-east-1, 7 December 2021: clients that *should* have backed off

**What happened.** An **automated activity to scale an internal service** triggered **unexpected behaviour from a large number of clients inside the internal network**, producing **congestion on the devices connecting the internal network to the main AWS network**. AWS's report notes that the clients have well-tested request back-off behaviour, but **a latent issue prevented them from backing off adequately**, so the congestion persisted; operators' own monitoring and tooling were impaired, slowing diagnosis.

**What AWS described changing.** Fixing the client back-off defect, adjusting the network configuration and capacity around the congested devices, and improving the independence of its operational monitoring and customer-communication tooling from the path that was congested (see the report for the exact list).

**Lab connection.** This is the *sustaining effect* of E21 in the wild. Four different "polite" retry policies, including exponential back-off with full jitter, **never recovered in 30 of 30 seeds** once load was amplified 4.8×; budget alone recovered in 92 ± 2 s; **budget + circuit breaker in 0.5 ± 0.24 s**. A *latent* defect in back-off is equivalent to the "immediate ×3" row — and you only discover it during the worst incident.

**Pattern.** Don't trust back-off to be correct: add an **independent** brake (retry budget + breaker), test client behaviour under overload in staging with *fault injection*, and keep monitoring/control traffic independent of the data path.

Source: AWS, *Summary of the AWS Service Event in the Northern Virginia (US-EAST-1) Region* (Dec 2021) — https://aws.amazon.com/message/12721

---

## Case 6 — OpenAI, 11 December 2024: the monitoring tool took down the control plane

**What happened.** A new **telemetry service** was rolled out across clusters. Its configuration caused **every node to issue expensive Kubernetes API operations**; at the scale of large clusters this overwhelmed the **Kubernetes control plane (API servers)**. Because the platform's **DNS-based service discovery depended on the control plane**, cached records expired and services in the *data plane* became unreachable — even though that data plane did not itself need the control plane to serve requests. The same dependency **slowed the fix**: the tools needed to roll back required control-plane access.

**Follow-ups committed in OpenAI's write-up.** More robust **phased rollouts** with monitoring, **fault-injection** testing (to find hidden control-plane dependencies), **break-glass** access that does not depend on the failing system, **decoupling** data plane from control plane, and faster recovery mechanisms.

**Lab connection.** (1) *Observability is load*: a component added to *reduce* risk became the dominant load source — compare S04, where "legit-looking" traffic (cache-busting) moved DB load from 500 to 804 rps. (2) *Hidden dependency chains* are E23's cascade: B's slowdown propagated via blocked workers; a **breaker + budget** contained it (recovery 1.9 s, good 93.5 %) whereas the unprotected configuration never recovered. (3) Circular recovery dependencies are why [[Production-Playbook]] insists on break-glass paths.

**Pattern.** Roll out *anything that runs on every node* behind a canary, rate-limit its calls to shared control planes, and keep a recovery path with **zero dependence on what is failing**.

Source: OpenAI status, *Incident write-up (Dec 11, 2024)* — https://status.openai.com/incidents/ctrsv3lwd797/write-up

---

## Case 7 — Google Cloud, 12 June 2025: a null pointer, a global config, and a herd with no jitter

**What happened.** Google's incident report describes a **quota/policy feature in the Service Control system** that had been rolled out without a feature flag and without adequate error handling. A subsequent **policy change containing blank fields** was inserted into a regional database and — because policy data is **replicated globally within seconds** — triggered **null-pointer crashes** in binaries worldwide, creating crash loops and widespread API errors. Recovery in the most heavily loaded region was **prolonged by a herd effect**: restarting tasks **overloaded the underlying database infrastructure** because the service did **not use randomised exponential back-off**.

**Follow-ups described.** Modularising the component so failures degrade functionality rather than crash, **requiring feature-flag protection** for such changes, **randomised exponential back-off** for restarts/retries, and not replicating critical metadata globally without staged propagation and validation.

**Lab connection.** The herd is E21/S06 in miniature. S06: clients retrying exactly at the next window boundary succeed **24.6 %** of the time with a **9.5×** peak-to-mean arrival burst; with jitter **71 %**. E36: availability steps 78 → 95 → 98 → 99.6 % as automation, retries/ejection and a spare are added — but only if recovery itself is not a herd. S07: when a gatekeeping dependency fails, *fail-closed* meant **0 % availability inside the incident window**, *fail-open* leaked 1,056 unauthorised requests, and **local verification gave 100 % with ~110 leaks** — the same trade-off any policy/quota service faces.

**Pattern.** Config is code: **flag it, stage it, validate it**; every retry/restart loop gets **jitter**; design fallbacks so a crash in a policy component does not mean a crash in the request path.

Source: Google Cloud Service Health, incident of 12 June 2025 — https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW

---

## Case 8 — AWS us-east-1, 19–20 October 2025: a race condition in DNS automation, then a long recovery

**What happened.** AWS's summary attributes the trigger to a **latent race condition in the automation that manages DynamoDB's regional DNS records**: a delayed component applied an *older* plan after a *newer* one had been applied, and a cleanup step then removed the older plan's records — leaving the **regional endpoint with an empty DNS record** that the automation could not self-repair. DynamoDB errors began late on 19 October (PDT) and DNS was restored after manual intervention in roughly three hours. **Dependent systems then took much longer**: for example, EC2's internal lease-management and launch workflows had to recover from a large backlog, and network load-balancer health checks were affected, so some services were impaired for many more hours.

**What AWS said it would do.** **Disable the affected automation worldwide** until the race is fixed and safeguards are added; add protections against applying stale plans; add test suites for recovery workflows; and improve throttling mechanisms so recovering systems are not overwhelmed.

**Lab connection.** The long tail after the root cause is fixed is **E24** — drain time = backlog ÷ spare capacity (ρ = 0.9 → 271 s for a 30 s outage; temporarily 2× consumers → 24 s, **11× faster**) — and the *throttle the recovering system* advice is **E21**: unthrottled recovery traffic produced a permanent overload, while a breaker made it 0.5 s. A04 adds the pipeline version: a degraded consumer plus a rate-blind autoscaler leaves a backlog 4× larger.

**Pattern.** *Automation needs a kill switch and idempotent, version-guarded writes*; recovery paths must be **load-tested** and **rate-limited**; plan consumers for 2× catch-up capacity.

Source: AWS, *Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region* — https://aws.amazon.com/message/101925

---

## Case 9 — Cloudflare, 18 November 2025: a config file twice as big as the proxy allowed

**What happened.** A change to database permissions caused a query to return **duplicate rows**, so a *feature file* used by Cloudflare's **Bot Management** system roughly **doubled in size**. The core proxy **preallocates memory for a fixed maximum number of features**; the larger file exceeded that limit and triggered a **panic**, producing HTTP 5xx errors across the network. The file was regenerated and distributed every few minutes, so errors **flapped** as good and bad versions alternated — initially resembling an attack — until the bad generation was stopped and a known-good file was deployed (core traffic largely restored after roughly three hours).

**Follow-ups described.** Harden ingestion of internally generated configuration **as if it were untrusted input**, add **global kill switches** for features, prevent error/diagnostic reporting from consuming excessive resources during failures, and review failure modes across proxy modules.

**Lab connection.** This is the *fail-open vs fail-closed* question of S07 in its purest form: when a non-essential scoring component failed, the proxy failed **closed for all traffic**. S07 shows the third option — *degrade locally* (cached/local verification: 100 % availability inside the window). E36 shows the value of redundancy only when failures are *independent*: here a single generated artefact propagated to every node (a **correlated** failure), which no N+1 spare can fix.

**Pattern.** Validate generated artefacts against the **consumer's limits** before publishing them; ship config progressively with automatic rollback; give every optional enrichment (bots, scoring, personalisation) a **bypass** that fails open to a safe default.

Source: Cloudflare, *Cloudflare outage on November 18, 2025* — https://blog.cloudflare.com/18-november-2025-outage/

---

## Case 10 — Stripe: how a payments API *prevents* overload (a design, not an incident)

Stripe's engineering post *Scaling your API with rate limiters* describes **four layered controls**, each addressing a different failure mode:

| Layer | What it limits | Why | In our lab |
|---|---|---|---|
| **Request rate limiter** | requests/s per user (token bucket) | stop a single client flooding | E11, S01, S06 |
| **Concurrent requests limiter** | in-flight requests per user | protect against expensive endpoints, retry pile-ups | E25 (AIMD), S02 |
| **Fleet usage load shedder** | reserves part of capacity for **critical** traffic; drops non-critical when the fleet is near full | keep critical methods (e.g. creating charges) alive | E10, E11 (priority shed: critical 99.9 %), E27 |
| **Worker utilisation load shedder** | sheds traffic by class when workers are saturated, from least to most important | last line of defence | E11 (queue-length shed hits the theoretical max 66.7 %) |

Stripe also describes **dark-launching** each limiter (log what *would* be rejected before enforcing), rolling out gradually, and returning clear 429 responses with guidance so clients can back off — the same recipe as [[Production-Playbook]].

Source: Stripe, *Scaling your API with rate limiters* — https://stripe.com/blog/rate-limiters

---

## What the ten cases teach, in six rules

1. **Every loop needs a brake that does not depend on the loop's correctness** — budget + breaker, not just backoff (cases 5, 7, 8).
2. **Limits are part of the architecture** — config size, quota, scaler capacity, connection counts (cases 2, 4, 9). Know them, alert on them, test beyond them.
3. **Blast radius is a design choice** — cells, staged rollout, per-tenant bounds (cases 1, 2, 7, 9).
4. **Recovery paths must not share fate with the failure** — break-glass, status pages off the failing dependency, decoupled control planes (cases 1, 5, 6).
5. **Automation needs guard-rails and kill switches** — failover, scaling, DNS, config distribution (cases 3, 4, 8).
6. **Observe load you add yourself** — telemetry, retries, health checks, restarts are traffic too (cases 5, 6, 7).

Continue with [[Design-Patterns]] for implementations of these brakes, and [[Scaling-Economics-and-Research-Problems]] for what changes as user bases and bandwidth grow.
