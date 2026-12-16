# Hybrid Real-Load Bench and the Digital Twin

A simulator that produces attractive graphs but cannot predict a real service has little scientific value. This chapter describes how we **close the loop**: drive a *real* HTTP service with *real* load generators on the runner, then ask whether the calibrated simulator predicts what happened.

## 1. The real service: `mock_api/server.py`

Stdlib-only `ThreadingHTTPServer` with a **capacity model that matches the simulator's**:

* `workers` concurrent slots (semaphore); each request holds a slot for ~Exp(`service-ms`);
* at most `max-queue` requests may wait; beyond that → immediate **503**;
* so capacity ≈ `workers / service_ms` (default 8 / 20 ms = **400 rps**).

Other endpoints give real, injectable failure modes: `/api/flaky?p=` (random 500s), `/api/limited` (token bucket → **429 + Retry-After**), `/api/echo` (body-size handling), `/api/login` (brute-force behaviour), `/api/items/<id>` (object access), `/api/boom` (error handling), `/metrics`.

It runs in two modes: **`--secure 0`** (deliberately vulnerable, exists only so the probe has something to find) and **`--secure 1`**. It binds to `127.0.0.1` only.

## 2. The load generators

| Tool | Model | Script | Notes |
|---|---|---|---|
| **stdlib generator** | open loop, Poisson arrivals, latency from *intended* start | `loadgen/http_load.py` | zero dependencies; **validated on GitHub** (below) |
| **k6** | `constant-arrival-rate` executor (open model) | `loadgen/k6_script.js` | installed in the workflow by `grafana/setup-k6-action`; summary parsed from `--summary-export` |
| **Locust** | `constant_throughput` users | `loadgen/locustfile.py` | `pip install locust`; parsed from `--csv` stats |

`loadgen/run_sweep.py` runs a rate sweep with one tool and writes `measurements_<tool>.json`:

```json
{"tool":"stdlib","config":{"workers":8,"service_ms":20,"max_queue":64},"overhead_ms":1.9,
 "points":[{"rps":20,"ok_rps":20.3,"err_pct":0,"mean_ms":…,"p50_ms":17.8,"p95_ms":68.6,"p99_ms":85.0}, …]}
```

`overhead_ms` is the **calibration**: measured mean latency at the lowest load minus the configured service time (HTTP/GIL/scheduler overhead). It is the *only* parameter fitted to the real data.

## 3. The digital twin (E34)

For each measured rate the simulator runs the same system (8 workers, Exp(20 ms), queue cap 64, same offered rate), adds `overhead_ms` to its latencies and compares:

* `p50_err_pct`, `p95_err_pct` — latency prediction error,
* `ok_rps_err_pct` — throughput prediction error,
* `util_est` — ρ at that point (errors near saturation are expected to grow).

Acceptance (encoded as checks): median |p50 error| ≤ 35 % below 85 % utilisation; throughput error ≤ 12 % everywhere.

## 4. Measured on GitHub runners (workflow 10, second run)

Sweep 20 → 600 rps, 20 s per step, 8 workers × Exp(20 ms), queue 64 (capacity ≈ 400 rps). The twin is calibrated **only** at the lowest load, and fed the load the server *actually received* (`sent = ok_rps ÷ (1 − err%)`).

![Digital twin vs real](images/F17_digital_twin.png)

**stdlib generator (Poisson arrivals)**

| offered rps | delivered % | util | measured p50 | twin p50 | err % | measured p95 | twin p95 | err % | measured ok rps | twin ok rps | shed meas / twin % |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 20 | 103 | 0.05 | 13.4 | 13.9 | +3.9 | 61.4 | 61.4 | +0.1 | 20.6 | 20.7 | 0.0 / 0.0 |
| 100 | 99 | 0.25 | 15.0 | 13.8 | -7.9 | 62.5 | 59.9 | -4.0 | 99.4 | 100.1 | 0.0 / 0.0 |
| 200 | 100 | 0.50 | 14.5 | 14.2 | -2.2 | 64.0 | 60.9 | -4.8 | 199.3 | 199.7 | 0.0 / 0.0 |
| 300 | 100 | 0.75 | 18.9 | 17.7 | -6.1 | 70.8 | 66.2 | -6.6 | 298.8 | 298.5 | 0.0 / 0.0 |
| 360 | 99 | 0.89 | 26.9 | 29.8 | +10.6 | 84.3 | 97.1 | +15.2 | 357.6 | 357.6 | 0.0 / 0.0 |
| 400 | 100 | 1.00 | 85.0 | 94.3 | +11.1 | 184.0 | 187.5 | +1.9 | 395.8 | 392.8 | 0.9 / 1.5 |
| 460 | 100 | 1.15 | 165.2 | 161.9 | -2.0 | 224.1 | 218.7 | -2.4 | 397.9 | 399.0 | 13.5 / 13.0 |
| 600 | 100 | 1.50 | 171.6 | 171.8 | +0.1 | 226.8 | 226.7 | -0.0 | 405.9 | 399.1 | 32.2 / 33.2 |

**k6 `constant-arrival-rate` (evenly spaced arrivals)**

| offered rps | delivered % | util | measured p50 | twin p50 | err % | measured p95 | twin p95 | err % | measured ok rps | twin ok rps | shed meas / twin % |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 20 | 100 | 0.05 | 15.0 | 14.4 | -4.4 | 55.2 | 61.7 | +11.6 | 20.1 | 20.0 | 0.0 / 0.0 |
| 100 | 100 | 0.25 | 14.5 | 14.3 | -1.3 | 56.8 | 60.5 | +6.4 | 100.0 | 100.0 | 0.0 / 0.0 |
| 200 | 100 | 0.50 | 14.2 | 14.4 | +1.6 | 59.8 | 61.2 | +2.4 | 200.0 | 199.9 | 0.0 / 0.0 |
| 300 | 100 | 0.75 | 14.7 | 15.5 | +5.3 | 59.7 | 61.9 | +3.6 | 300.1 | 299.9 | 0.0 / 0.0 |
| 360 | 100 | 0.90 | 22.9 | 22.2 | -2.9 | 74.7 | 73.0 | -2.2 | 360.1 | 359.9 | 0.0 / 0.0 |
| 400 | 100 | 1.00 | 62.6 | 97.1 | +55.2 | 155.6 | 186.6 | +19.9 | 399.9 | 396.3 | 0.0 / 0.7 |
| 460 | 100 | 1.15 | 165.1 | 169.0 | +2.3 | 224.7 | 224.5 | -0.1 | 400.2 | 399.1 | 13.0 / 13.0 |
| 600 | 100 | 1.50 | 157.6 | 175.1 | +11.1 | 225.4 | 228.1 | +1.2 | 400.2 | 399.1 | 33.3 / 33.3 |

**Locust, de-synchronised (random phase, exponential waits)**

| offered rps | delivered % | util | measured p50 | twin p50 | err % | measured p95 | twin p95 | err % | measured ok rps | twin ok rps | shed meas / twin % |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 20 | 94 | 0.05 | 16.0 | 15.8 | -1.5 | 63.0 | 63.6 | +1.0 | 18.9 | 19.0 | 0.0 / 0.0 |
| 100 | 100 | 0.25 | 16.0 | 15.8 | -1.2 | 66.0 | 61.9 | -6.2 | 100.5 | 101.0 | 0.0 / 0.0 |
| 200 | 97 | 0.49 | 17.0 | 16.1 | -5.1 | 68.0 | 62.6 | -7.9 | 194.6 | 195.3 | 0.0 / 0.0 |
| 300 | 98 | 0.74 | 21.0 | 19.5 | -7.1 | 87.0 | 67.6 | -22.3 | 295.3 | 295.0 | 0.0 / 0.0 |
| 360 | 97 | 0.87 | 26.0 | 28.0 | +7.7 | 110.0 | 88.7 | -19.4 | 346.4 | 348.2 | 0.6 / 0.0 |
| 400 | 96 | 0.96 | 44.0 | 61.0 | +38.7 | 140.0 | 162.0 | +15.7 | 380.6 | 383.3 | 1.0 / 0.3 |
| 460 | 89 | 1.02 | 130.0 | 125.7 | -3.3 | 210.0 | 200.1 | -4.7 | 394.1 | 396.2 | 3.8 / 3.1 |
| 600 | 89 | 1.33 | 160.0 | 171.8 | +7.4 | 230.0 | 226.0 | -1.7 | 395.5 | 399.1 | 25.7 / 24.9 |

| tool | throughput error (max) | shed-rate error (max) | median p50 error (<85 % util) |
|---|---|---|---|
| stdlib | 1.7 % | 1.0 pt | 6.1 % |
| k6 | 0.9 % | 0.7 pt | 4.4 % |
| Locust (fixed) | 0.9 % | 0.8 pt | 5.1 % |

**All three load generators validate the twin.** Remaining outliers sit at ρ ≈ 1.0 (e.g. k6 at 400 rps: measured p50 62.6 ms vs twin 97 ms) where any queueing model is hypersensitive. Two modelling lessons came out of this data:
1. **Match the generator's arrival process.** k6's evenly spaced arrivals queue less than Poisson; with the right arrival model the k6 p50 error at ρ = 0.9 fell from +57 % to ≈ +10 %.
2. **Calibrate to the load that was delivered, not requested.**

### 4.1 Locust: two separate effects
![Generator burstiness](images/F18_generator_burstiness.png)

* **Phase-locking (fixed).** Original `constant_throughput` users shed **42.5 %** at 300 rps while stdlib and k6 shed 0 %; server counters over the sweep: stdlib 10.4 %, k6 10.8 %, Locust **46.6 %**. The simulator reproduces this: users phase-locked within a 0.25 s window shed **43.25 %** at 300 rps (X03, GitHub). After randomising phases and using exponential waits Locust sheds **0 %** at 300 rps.
* **Under-delivery (open).** A single Locust process delivers only **89 %** of the nominal 460–600 rps on a shared runner. The twin corrects for it; the real fix is more generator capacity (`--processes`).

**Rule of thumb:** before trusting any load-test result, verify *on the server side* that the arrival pattern **and** the delivered rate match what you intended.

## 5. Why p50 error is largest at low load

At 20 rps the p50 is ~18 ms: the model predicts `ln 2 × 20 ms + 1.9 ms overhead ≈ 15.7 ms` but reality has a few ms of extra *fixed* cost (connection setup, thread start, `time.sleep` granularity). It is an additive constant that matters little once queueing dominates — exactly why the error shrinks near saturation.

## 6. Using it on *your* service

1. Measure a few load levels with k6 or Locust (open model!).
2. Fit `workers` (concurrency limit), `service_ms` (low-load mean) and `max_queue`; compute `overhead_ms`.
3. Put the numbers in `data/hybrid_measurements.json` and run `python -m apisim run E34`.
4. If errors are small up to ~85 % utilisation, use the simulator to explore *policies* (retries, limits, shedding, autoscaling) that would be dangerous or expensive to try in production.
5. If errors are large, your service has an unmodelled bottleneck — which is itself the finding (look for a shared lock, DB pool, GC, noisy neighbour).

## 7. Safety notes

* All load is generated **inside the runner against 127.0.0.1**.
* Never point these tools at third-party or production systems you do not own and have written permission to test (see [[Security-Ethics-and-Safe-Use]]).
