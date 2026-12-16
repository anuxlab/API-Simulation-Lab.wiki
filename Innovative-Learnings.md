# Innovative Learnings — 14 Counter-Intuitive Lessons

Each lesson is backed by an executable experiment (ID in brackets). Items marked ✅ were measured on GitHub runners at `full` scale; the rest come from development runs (3 seeds) pending the first workflow 03–09 executions.

### 1. ✅ Queue *size* has a cliff, and Little's law predicts where [E09]
`queue_cap ÷ throughput ≥ client timeout` ⇒ every admitted request times out. q = 200 → 76 % good; q = 1000 → **0.7 %**. Size queues by *time*, not by count.

### 2. ✅ FIFO is the worst discipline under overload; LIFO is accidental load shedding [E10]
FIFO serves the oldest — exactly the requests whose clients left. LIFO (or a 200 ms queue timeout) rescues **66 %** of every class with no priority logic; FIFO delivers < 2 %.

### 3. ✅ A short spike can cost ten times its length [E07]
6 s of 6× overload → 38 s of zero goodput with an unbounded queue (zombie work). Bounded queues: 0.5 s.

### 4. ✅ Your load generator can hide the outage [X01]
Open vs closed loop: identical throughput (500.6 rps), latency differs **120×**. Use open-model generators; report latency from the *intended* start time.

### 5. ✅ Backpressure moves the queue; it doesn't shrink it [E12]
Blocking the producer = zero loss and bounded memory, **same end-to-end latency** as an unbounded buffer. It's a decision about *where* to wait and *who* drops.

### 6. Backoff + jitter does not stop a metastable failure; breakers do [E21]
Four different "polite" retry policies all stayed overloaded **forever** after a 30 s dip (4.6× amplification). Budget alone: 97 s recovery. **Budget + breaker: 0.7 s**, and better goodput than no retries at all.

### 7. Failover without headroom is worse than no failover [E35]
Survivors at 70 % + 35 % = 105 % ⇒ the whole fleet collapses (61 % vs 87 % overall). Headroom (+40 %) or shedding: 96–98 %.

### 8. Arrival-rate autoscalers are blind to slow dependencies [A04]
"Workers = rate × service time" assumes the service time is constant. A degraded sink leaves arrival rate unchanged, so the scaler does *nothing* (bit-identical to static). Add a backlog/queue-age signal: −75 % backlog.

### 9. Static limits protect against the wrong capacity [E25]
A 450 rps limit above a 430 rps load never engages — the dip it was meant to survive sails through (22.5 % good). A 250 rps limit rejects 42 % forever. **AIMD: 85.7 %.**

### 10. Fairness indices can hide harm [E28]
FIFO: Jain = 0.996 ("fair") while **17 % of well-behaved tenants' requests fail**. Report per-class success and use DRR with per-tenant bounds.

### 11. Lockouts are an attack surface [S01]
Account lockout "stops" credential stuffing by locking 73 % of legitimate logins. Layered, reputation-based defence: 87 % legit success and 3× fewer compromised accounts.

### 12. Count cost, not requests [S02]
An attacker at 2 % of requests produced 44 % of the load; request-count limits changed nothing (70.7 % vs 69.5 %), cost-based limits restored 99.9 %.

### 13. Selfish retry is individually optimal and collectively catastrophic [A05, A01]
Hammering a quota finishes a bulk fetch *sooner* (19 s vs 22 s) at **42 attempts per page**; against an LLM quota naive agents make **28 calls per task (98 % 429s)**. Politeness must be engineered (pacers, budgets) because it is not incentive-compatible.

### 14. Blunt guards punish the innocent; semantic guards don't [A02]
Step caps/token budgets bound runaway agents but kill legitimate long tasks (−2.3 pts success) and still waste 17 % of tokens. **Repeat-detection: 3 % waste, 0 pts lost.**

---

### Bonus methodology lessons (about experiments themselves)
* **Identical numbers across variants are a bug until proven otherwise** (SJF ≡ FIFO in the first E10).
* **A model can hide the phenomenon you study:** an exponential backend makes cache stampedes self-limit (X02); a 500-deep queue turns a pool-sizing study into a bufferbloat study (E18).
* **Accounting points matter:** counting admitted vs completed attempts changed a security result 4× (S01); 1-second bins cannot see a sub-second burst (S06).
* **Honest negatives are results:** tabular RL lost to heuristics (E32, E33); Holt extrapolation lost to *naive* at long horizons (E31).
* **Verify the load you actually delivered:** Locust (fixed) sent only 89 % of the nominal 460–600 rps; a test reports what you intended only if the server confirms it (Run 3).
* **Logging must never change results:** recording traces shared an RNG stream with latency sampling and moved a knee by 0.2 rps until fixed — now regression-tested (Run 3).
* **Reproducibility is checkable:** 1,109 of 1,111 metric means were bit-identical across independent GitHub runs two days apart.
* **Theory is a unit test:** M/M/c, Little's law, λT/(μ−λ) drain time and 1−pᵏ retry success all matched within 0.2–3 %.
