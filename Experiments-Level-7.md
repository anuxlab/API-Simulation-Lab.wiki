# Level 7 — Security & abuse scenarios

Credential stuffing, complexity DoS, slowloris, cache-busting, enumeration, retry herds, fail-open.

Run it: GitHub **Actions → `07-security-abuse-simulation.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L7 --scale quick`.

## S01 — Credential stuffing on /login: per-IP limits vs account lockout vs layered defence

*kind:* `sim` · *variants (5):* `none`, `per_ip_1rps`, `account_lockout`, `global_90rps`, `layered`

**Hypothesis.** A botnet that rotates >300 IPs at <1 req/s each slips under per-IP limits; account lockout stops the attack but locks out *legitimate* users (lockout-DoS); layered defence (IP reputation + soft lockout that spares trusted devices) protects both availability and accounts.

**Expected outcome.** none/per_ip: legit users starved by the flood; lockout: attack blocked but legit lockouts high; layered: lowest compromised accounts AND highest legit success.

**Design / assumptions.** Login = 100 ms hashing, 8 workers (80 rps). Legit 30 rps (8% typos, from 100 trusted IPs). Bot 300 rps over 400 IPs (0.75 rps/IP), hit-rate 0.3%.

**Primary metrics:** `legit_ok_pct`, `bot_processed_rps`, `compromised_accounts`, `legit_locked_pct`

## S02 — Algorithmic-complexity DoS (expensive GraphQL-style queries): request-count vs cost-based limiting

*kind:* `sim` · *variants (4):* `none`, `rps_limit_25_per_client`, `cost_limit_40_units_per_client`, `cost_limit+max_complexity_10`

**Hypothesis.** A client sending few but very expensive requests is invisible to request-rate limits; limiting by *cost units* (and rejecting over-complex queries) protects other tenants.

**Expected outcome.** request-count limit: legit still starved; cost-based limit + max-complexity cap: legit ≈100%.

**Design / assumptions.** Capacity 500 cost-units/s. 20 legit clients × 20 rps × cost 1 = 400 u/s. Attacker: 8 rps × cost 40 = 320 u/s (only 2% of requests, 44% of load).

**Primary metrics:** `legit_ok_pct`, `legit_p99_ms`, `attacker_cost_share_pct`

## S03 — Slowloris-style connection exhaustion: header timeouts, per-IP caps, async front-ends

*kind:* `sim` · *variants (5):* `no_defence`, `read_timeout_5s`, `read_timeout_1s`, `per_ip_conn_cap_5`, `async_frontend_10k_slots`

**Hypothesis.** A handful of slow clients can pin a fixed pool of connection slots; short server-side read timeouts, per-IP connection caps or an event-driven front-end with a large slot budget neutralise it.

**Expected outcome.** no defence: legit starved; each defence restores legit >95%; timeout shortens attacker slot occupancy.

**Design / assumptions.** 200 connection slots. Legit: 100 rps × 20 ms. Attacker: 20 new conns/s from 30 IPs, each held ~30 s.

**Primary metrics:** `legit_ok_pct`, `legit_p99_ms`, `util_pct`

## S04 — Cache-busting attack (random query params): cache-key normalisation and miss-rate limiting

*kind:* `sim` · *variants (4):* `no_protection`, `normalise_cache_keys`, `limit_misses_per_client_20rps`, `both`

**Hypothesis.** Appending unique junk parameters defeats the cache and routes attacker traffic to the database; canonicalising cache keys (ignore unknown params) or limiting uncached requests per client removes the amplification.

**Expected outcome.** none: DB saturated, legit hit hard; normalise_keys: attacker collapses to one cached key; miss-limit: bounds DB load.

**Primary metrics:** `legit_ok_pct`, `db_rps`, `legit_p99_ms`

## S05 — Object-ID enumeration (BOLA/IDOR) — defence-in-depth vs root-cause fix

*kind:* `analytic` · *variants (4):* `no_controls`, `rate_limit_20rps_per_token`, `sequential_id_detector_blocks_after_25`, `object_level_authz`

**Hypothesis.** Rate limits and anomaly detection only *slow* an enumeration attack (records leak until detection); only the root-cause authorisation check reduces leakage to zero.

**Expected outcome.** exposed records: none ≫ rate_limit > sequential_detector ≫ object_authz (=0).

**Design / assumptions.** Attacker holds one valid token and walks /api/items/{id} sequentially at 200 req/s for 120 s. 80% of ids exist, none belong to the attacker.

**Primary metrics:** `records_exposed`, `attacker_requests`, `detect_time_s`

## S06 — Rate-limit window herd: naive Retry-After alignment vs jittered Retry-After

*kind:* `sim` · *variants (3):* `retry_aligned_to_window`, `retry_aligned+jitter`, `retry_expjit`

**Hypothesis.** When every throttled client retries exactly at the next window boundary, rejected load re-arrives as a synchronized burst, wasting the new window's quota on stale requests; adding jitter to Retry-After spreads it out.

**Expected outcome.** aligned retries: higher peak-to-mean attempt rate and lower success than jittered; both worse than ideal.

**Design / assumptions.** Fixed-window limiter: 300 requests per 1 s window. Offered 420 rps Poisson; clients retry up to 6 times.

**Primary metrics:** `ok_pct`, `peak_to_mean_attempts`, `p99_ms`

## S07 — AuthN dependency outage: fail-closed vs fail-open vs local token verification

*kind:* `sim` · *variants (3):* `fail_closed`, `fail_open`, `local_jwt_verification`

**Hypothesis.** When the identity provider degrades, fail-closed protects security but destroys availability; fail-open keeps the lights on but accepts unauthenticated calls; verifying signed tokens locally (cached keys) gives both — at the cost of revocation lag.

**Expected outcome.** fail_closed: legit availability collapses during the IdP incident; fail_open: unauthorised requests accepted; local_jwt: ≈100% availability and only revoked-token leakage.

**Primary metrics:** `win_ok_pct`, `legit_ok_pct`, `unauthorised_accepted`, `p99_ms`

