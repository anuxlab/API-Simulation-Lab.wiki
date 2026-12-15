# Level 9 — Scaling & economics

User growth, coordination overhead (USL), cost per good request.

Run it: GitHub **Actions → `12-full-suite.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L9 --scale quick`.

## E37 — Scaling with user growth: USL coordination overhead and the cost per GOOD request (compute + egress)

*kind:* `sim` · *variants (18):* `shared_state_x1`, `shared_state_x2`, `shared_state_x4`, `shared_state_x8`, `shared_state_x16`, `shared_state_x32`, `sharded_x1`, `sharded_x2`, `sharded_x4`, `sharded_x8`, `sharded_x16`, `sharded_x32`, `shared_nothing_cached_x1`, `shared_nothing_cached_x2`, `shared_nothing_cached_x4`, `shared_nothing_cached_x8`, `shared_nothing_cached_x16`, `shared_nothing_cached_x32`

**Hypothesis.** Provisioning replicas linearly with users (target ρ=0.7 from NOMINAL capacity) works only if capacity is linear. With coordination overhead the effective capacity per replica falls as the fleet grows (USL), so every architecture has a growth ceiling — shared-state hits it near 16× and collapses at 32× even though the autoscaler did exactly what it was told; sharding moves the ceiling out; shared-nothing moves it beyond the range tested. Cost per *good* request explodes where goodput collapses; at typical payload sizes egress dominates compute.

**Expected outcome.** ceilings ordered shared_state (16×–32×) < sharded (32×) < shared-nothing (>32×); USL efficiency ≈97% → ≈32% for shared-state; compute per good request explodes where goodput collapses; egress/compute ratio ≫ 1 at 20 KB.

**Design / assumptions.** N = ceil(load / (0.7 × 500)) replicas of 10 workers × Exp(20 ms). Service time on every replica is stretched by the USL factor for fleet size N.
    Cost = replica-hours + egress. Payload 20 KB (also reported at 2 KB and 200 KB).

**Primary metrics:** `good_pct`, `usl_efficiency_pct`, `replicas`, `compute_per_M_good_usd`

