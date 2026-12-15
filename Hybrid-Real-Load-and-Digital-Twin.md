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

## 4. Measured on GitHub runners (workflow 10)

Sweep 20 → 600 rps, 20 s per step, 8 workers × Exp(20 ms), queue 64 (capacity ≈ 400 rps). The twin is calibrated **only** at the lowest load.

![Digital twin vs real](images/F17_digital_twin.png)

**stdlib generator (Poisson arrivals) vs twin**

| offered rps | util | measured p50 | twin p50 | err % | measured p95 | twin p95 | err % | measured ok rps | twin ok rps | shed meas / twin % |
|---|---|---|---|---|---|---|---|---|---|---|
| 20 | 0.05 | 15.4 | 15.4 | -0.4 | 63.7 | 62.7 | -1.5 | 20.6 | 20.1 | 0.0 / 0.0 |
| 100 | 0.25 | 14.1 | 15.4 | +8.5 | 62.1 | 61.5 | -1.0 | 99.4 | 100.6 | 0.0 / 0.0 |
| 200 | 0.50 | 15.0 | 15.7 | +4.7 | 60.5 | 62.4 | +3.2 | 199.3 | 200.3 | 0.0 / 0.0 |
| 300 | 0.75 | 16.5 | 19.4 | +17.7 | 63.6 | 67.7 | +6.4 | 298.8 | 299.7 | 0.0 / 0.0 |
| 360 | 0.90 | 27.2 | 32.6 | +20.0 | 82.0 | 101.7 | +24.1 | 357.6 | 360.0 | 0.0 / 0.0 |
| 400 | 1.00 | 95.4 | 97.7 | +2.4 | 179.1 | 189.7 | +5.9 | 395.8 | 393.2 | 0.8 / 1.6 |
| 460 | 1.15 | 158.2 | 163.4 | +3.3 | 224.7 | 219.4 | -2.4 | 403.9 | 399.0 | 12.1 / 13.0 |
| 600 | 1.50 | 171.8 | 173.3 | +0.9 | 228.6 | 227.3 | -0.6 | 404.4 | 399.1 | 32.5 / 33.4 |

**k6 `constant-arrival-rate` (evenly spaced arrivals) vs arrival-aware twin**

| offered rps | util | measured p50 | twin p50 | err % | measured p95 | twin p95 | err % | measured ok rps | twin ok rps | shed meas / twin % |
|---|---|---|---|---|---|---|---|---|---|---|
| 20 | 0.05 | 14.7 | 14.4 | -1.7 | 60.4 | 62.0 | +2.6 | 20.1 | 20.0 | 0.0 / 0.0 |
| 100 | 0.25 | 13.9 | 14.4 | +3.9 | 60.1 | 60.5 | +0.8 | 100.0 | 100.0 | 0.0 / 0.0 |
| 200 | 0.50 | 14.0 | 14.5 | +3.5 | 61.0 | 61.3 | +0.5 | 200.1 | 199.9 | 0.0 / 0.0 |
| 300 | 0.75 | 15.4 | 15.7 | +2.1 | 62.4 | 62.0 | -0.7 | 300.1 | 299.9 | 0.0 / 0.0 |
| 360 | 0.90 | 20.2 | 22.3 | +10.3 | 67.3 | 73.1 | +8.6 | 360.1 | 359.9 | 0.0 / 0.0 |
| 400 | 1.00 | 106.3 | 96.8 | -8.9 | 193.8 | 186.7 | -3.7 | 396.4 | 396.3 | 0.9 / 0.7 |
| 460 | 1.15 | 164.2 | 169.0 | +2.9 | 224.1 | 224.6 | +0.2 | 401.9 | 399.1 | 12.6 / 13.0 |
| 600 | 1.50 | 157.8 | 175.1 | +11.0 | 226.8 | 229.1 | +1.0 | 398.3 | 399.1 | 33.6 / 33.3 |

* Throughput predicted within **2.0 %** (stdlib) and **0.8 %** (k6) at *every* point, including saturation; shed fractions within 1 point.
* The first twin assumed Poisson arrivals for k6 too and **over-predicted p50 by 57 % at ρ = 0.9**; k6's arrivals are evenly spaced (less variance → less queueing). With the arrival process taken from the measurement file the ρ = 0.9 error fell to **≈ 10 %** and the median p50 error to **3.5 %**. *The model has to match the generator's arrival process, not only the server.*

### 4.1 Locust: the generator, not the server, changed
Server-confirmed 503 counts over the sweep (same nominal mean load): **stdlib 10.4 %, k6 10.8 %, Locust 46.6 %.** Locust's per-user `constant_throughput` pacing leaves virtual users phase-locked, so requests arrive in clusters and a bounded queue overflows. The twin with a clustered-arrival model (0.25 s window) reproduces **43 % shed at 300 rps vs 42.5 % measured**, but cannot fit all rates with one window (the effective clustering window grows with the number of users) — so Locust is **not** a valid twin target until its arrivals are de-synchronised.

![Generator burstiness](images/F18_generator_burstiness.png)

`loadgen/locustfile.py` now randomises each user's phase and draws exponential waits (Poisson per user); the next workflow 10 run will show whether it now agrees with k6 and stdlib. **Rule of thumb:** before trusting any load-test result, check on the *server side* that the arrival pattern matches what you intended (requests-per-100 ms histogram).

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
