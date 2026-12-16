# Level 6 — Frontier: intelligent systems

Forecasting, Q-learning controllers, digital twin, multi-region, self-healing.

Run it: GitHub **Actions → `06-intelligent-systems.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L6 --scale quick`.

## E31 — Workload forecasting: which predictor for a seasonal + trending + bursty request rate?

*kind:* `analytic` · *variants (7):* `naive`, `moving_avg_10`, `ewma`, `holt`, `seasonal_naive`, `seasonal+residual`, `seasonal_median3`

**Hypothesis.** On workloads with strong seasonality, seasonal predictors dominate at long horizons while simple smoothers win at h=1; ignoring seasonality is costly exactly when the horizon is comparable to the provisioning delay.

**Expected outcome.** MAPE(h=30): all seasonal predictors ≈2× better than non-seasonal; trend extrapolation (Holt) is WORSE than naive at long horizons; a robust median over the last 3 cycles beats a single-cycle copy because it does not echo past bursts; at h=1 simple smoothing is competitive.

**Primary metrics:** `mape_h1`, `mape_h30`, `under_pred_pct_h30`

## E32 — Learned admission control (tabular Q-learning) vs hand-tuned policies on random spike workloads

*kind:* `learning` · *variants (5):* `accept_all`, `queue_threshold_60`, `token_bucket_450`, `aimd_concurrency`, `q_learning`

**Hypothesis.** A tiny RL agent observing (queue length, arrival rate) can learn to shed load before queues blow up, approaching hand-tuned heuristics without being told the capacity.

**Expected outcome.** Q-learning ≫ accept-all and reaches ≥60% of the best tuned heuristic's goodput on held-out spike schedules. Honest expectation: a tiny tabular agent does NOT yet match a well-tuned threshold/AIMD (open research item: reward design, function approximation, more training).

**Primary metrics:** `good_pct`, `rejected_pct`, `p99_ms`

## E33 — Learned autoscaling (tabular Q-learning) vs reactive / predictive / static provisioning

*kind:* `learning` · *variants (5):* `static_8`, `static_24`, `reactive`, `predictive_holt`, `q_learning`

**Hypothesis.** A learned scaler can trade SLO attainment against cost from experience; it should beat under-provisioning and cost less than peak provisioning.

**Expected outcome.** RL good% > static_8 and RL cost < static_24; compared with reactive/predictive it is competitive but not guaranteed better (reported honestly).

**Primary metrics:** `good_pct`, `worker_seconds`, `p99_ms`

## E34 — Digital-twin validation: calibrated simulator vs a real mock API under real load (k6 / Locust / stdlib generator)

*kind:* `hybrid` · *variants (1):* `no_data_skipped`

**Hypothesis.** A queueing model with calibrated service time, worker count and queue bound predicts the latency/throughput curve of a real service within engineering tolerance — until the real system's unmodelled effects (GIL, scheduler, network) dominate.

**Expected outcome.** Throughput within ~12% everywhere; p50 within ~35% below 85% utilisation; larger errors near saturation are expected and are themselves a result.

**Primary metrics:** `p50_ms`, `meas_p50_ms`, `p50_err_pct`, `ok_rps_err_pct`, `achieved_load_pct`

## E35 — Multi-region failover: regional outage, spill-over cascades and headroom

*kind:* `sim` · *variants (4):* `no_failover`, `failover_no_headroom`, `failover_headroom_+40%`, `failover_load_shed`

**Hypothesis.** Counter-intuitive: naive failover without headroom is WORSE overall than no failover (survivors run at 105% load, queues grow, everything times out); headroom (+40%) or shedding rescues region-1 users while protecting the others. Metrics are taken inside the outage window so results do not depend on run length.

**Expected outcome.** inside the outage window: no_failover → region-1 users ≈0–25% good, others 100%; naive failover → region-1 AND survivors degrade together; headroom/shed → region-1 >85% with survivors >95%.

**Primary metrics:** `win_r1_good_pct`, `win_other_good_pct`, `win_good_pct`, `p99_ms`

## E36 — Self-healing: random instance crashes with health-check ejection, auto-restart and N+1 redundancy

*kind:* `sim` · *variants (4):* `manual_recovery_60s`, `auto_restart_no_retry`, `auto_restart+retry+ejection`, `auto+retry+ejection+spare(N+1)`

**Hypothesis.** Availability depends on detection delay, restart time and spare capacity; automation (health checks + restart + retries) beats manual recovery, and one spare replica is what keeps the SLO when an instance is down.

**Expected outcome.** good%: manual < auto-restart without retries < auto+retries+ejection < auto+retries+N+1.

**Primary metrics:** `good_pct`, `ok_pct`, `p99_ms`

