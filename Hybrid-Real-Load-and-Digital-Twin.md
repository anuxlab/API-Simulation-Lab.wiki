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
| **stdlib generator** | open loop, Poisson arrivals, latency from *intended* start | `loadgen/http_load.py` | zero dependencies; **validated** (below) |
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

## 4. First measured result (local, stdlib generator, 6 s per step)

| offered rps | meas p50 | sim p50 | err % | meas p95 | sim p95 | err % | meas ok rps | sim ok rps | err % |
|---|---|---|---|---|---|---|---|---|---|
| 20 | 17.8 | 15.7 | −11.5 | 68.6 | 63.0 | −8.1 | 20.3 | 20.1 | −1.0 |
| 200 | 15.3 | 16.1 | +5.2 | 62.5 | 62.8 | +0.4 | 196.5 | 200.3 | +2.0 |
| 360 | 29.9 | 33.0 | +10.4 | 104.4 | 102.1 | −2.2 | 360.2 | 360.0 | 0.0 |
| **600 (saturated)** | 173.5 | 173.7 | **+0.1** | 236.3 | 227.7 | −3.6 | 407.2 | 399.1 | −2.0 |

* Throughput predicted within **2 %** at every point, including saturation (real server: 407 rps; theory: 400).
* p50 within **11.5 %**, p95 within **8.1 %**; at saturation p50 within **0.1 %**.
* The real server shed **31.7 %** of the 600 rps as 503s — the simulator's bounded queue predicted the same capacity ceiling.

> **Caveat (be honest about the evidence).** This is one tool, short steps (6 s), a local 1-vCPU sandbox, one calibration. It demonstrates the method works; the *authoritative* evidence will be the committed output of workflow 10 on GitHub runners with 20 s steps and three tools. Treat the table above as a smoke-level validation.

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
