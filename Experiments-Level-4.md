# Level 4 — Resilience & failure simulation

Failures, timeouts, retry storms, circuit breakers, cascades, recovery.

Run it: GitHub **Actions → `04-resilience-failure-simulation.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L4 --scale quick`.

## E19 — Random server failures: success rate with and without client retries

*kind:* `sim` · *variants (6):* `p1_none`, `p1_retry3`, `p5_none`, `p5_retry3`, `p20_none`, `p20_retry3`

**Hypothesis.** Independent retries convert a per-attempt failure probability p into an end-to-end failure probability p^k — as long as the extra load does not push the server into overload.

**Expected outcome.** ok% ≈ 100·(1−p) without retries and ≈ 100·(1−p³) with 3 attempts (≤1 pt error at ρ=0.5).

**Primary metrics:** `ok_pct`, `theory_ok_pct`, `attempts_per_req`

## E20 — Client timeouts vs server behaviour: false failures, zombie work and deadline propagation

*kind:* `sim` · *variants (7):* `t40ms`, `t80ms`, `t160ms`, `t640ms`, `t2000ms`, `overload_t500ms_no_deadline_prop`, `overload_t500ms_deadline_prop`

**Hypothesis.** Too-short timeouts create false failures *and* wasted server work; long timeouts hold resources. Deadline propagation (server drops expired work) only helps when zombies come from queue wait, i.e. under overload — not when they come from slow in-service tails.

**Expected outcome.** (a) at ρ=0.85 timeout_pct falls monotonically as the timeout grows; deadline propagation barely helps (zombies are mid-service). (b) at ρ=1.05 deadline propagation prevents congestive collapse: goodput stays near capacity instead of ~0.

**Primary metrics:** `timeout_pct`, `wasted_responses`, `good_rps`, `good_pct`

## E21 — Retry amplification & metastable failure: 30 s capacity dip at ρ=0.8 (headline experiment)

*kind:* `sim` · *variants (7):* `none`, `immediate_x3`, `fixed100ms_x3`, `exp_x4`, `expjitter_x4`, `expjitter_x4+budget10%`, `expjitter+budget+breaker`

**Hypothesis.** Aggressive retries during a transient capacity dip multiply offered load, create zombie work and can leave the system overloaded *after* the trigger is gone (metastable failure). Backoff + jitter helps; retry budgets and circuit breakers prevent amplification.

**Expected outcome.** immediate retries: highest attempts/request and worst (possibly infinite) recovery; no-retry recovers by draining; budget(+breaker) variants bound amplification (≤≈1.1×) and recover quickest.

**Design / assumptions.** Naive server: unbounded FIFO queue, no deadline propagation (worst realistic case). Capacity 500→250 rps for t∈[20,50).

**Primary metrics:** `attempts_per_req`, `peak_attempts_rps`, `recovery_s`, `good_pct`

## E22 — Circuit breakers during a 30 s hard outage and a cold-start restart

*kind:* `sim` · *variants (4):* `no_breaker_retry3`, `breaker_open1s`, `breaker_open5s`, `breaker_open30s`

**Hypothesis.** A breaker fails fast (protecting clients and the backend) and its half-open probing re-admits traffic gradually; its open-duration is a trade-off between protection and recovery speed.

**Expected outcome.** With a breaker: far fewer calls reach the dead backend, failures return in ~0 ms; an overly long open window delays recovery after the backend is healthy again.

**Primary metrics:** `backend_calls_in_outage`, `fail_p50_ms`, `recovery_s`, `good_pct`

## E23 — Cascading failure across gateway → service A → database B, and mitigations

*kind:* `sim` · *variants (5):* `baseline_retries_both_layers`, `no_inner_retry`, `backoff_budget_both`, `breaker_at_A+budget`, `shed_at_A+short_timeouts`

**Hypothesis.** A slow leaf (B) blocks A's workers, A's queue grows, callers time out and retry: a local slowdown becomes a system-wide outage. The *outer* retry layer (gateway → A, unbounded queue) dominates the collapse; A's finite worker pool acts as a bulkhead for B. Budgets, breakers and load-shedding at A contain the blast radius.

**Expected outcome.** baseline: ~3.5× attempts per request and no recovery after B heals; inner retries are second-order (|Δgood%|<5 pts vs no-inner-retry); budget+breaker or shedding at A recover in seconds with good%>75.

**Design / assumptions.** Note (finding): A's 40 blocked workers cap concurrent calls into B, so B's queue stays short and a *generous* inner timeout
    (1 s) never fires — a worker pool is an implicit bulkhead. Layered retries bite when the inner timeout (here 80 ms, 4× B's healthy latency)
    is tight relative to B's stressed latency, which is common in real configs.

**Primary metrics:** `attempts_per_req`, `b_load_multiplier`, `recovery_s`, `good_pct`

## E24 — Outage recovery: backlog draining time vs utilisation, and elastic catch-up

*kind:* `sim` · *variants (4):* `rho_0.5`, `rho_0.7`, `rho_0.9`, `rho_0.9_catchup_2x`

**Hypothesis.** After a consumer outage of length T the backlog λT drains at rate (μ−λ): drain time = λT/(μ−λ) blows up as ρ→1; temporarily doubling consumers shortens it dramatically.

**Expected outcome.** Simulated drain time within ~25% of λT/(μ−λ) for ρ=0.5/0.7/0.9; the 2× catch-up variant drains >2× faster than ρ=0.9 baseline.

**Primary metrics:** `drain_s`, `theory_drain_s`, `max_queue`

