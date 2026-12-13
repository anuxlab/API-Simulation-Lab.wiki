# Level 2 — Overload & queue management

Spikes, goodput collapse, bufferbloat, disciplines, admission control, backpressure.

Run it: GitHub **Actions → `02-overload-queues.yml` → Run workflow**, or locally `PYTHONPATH=src python -m apisim run L2 --scale quick`.

## E07 — Sudden traffic spike (100 → 3,000 rps for 6 s) — queue policy comparison

*kind:* `sim` · *variants (4):* `unbounded`, `bounded_q200`, `bounded_q200_drop_expired`, `unbounded_drop_expired`

**Hypothesis.** Without bounds, a short spike leaves a backlog of zombie work (requests whose clients already timed out) that extends the outage long after the spike; bounding the queue and dropping expired work shortens recovery.

**Expected outcome.** unbounded recovery ≫ bounded; drop-expired recovers fastest; token-bucket gateway keeps goodput highest during the spike.

**Design / assumptions.** Clients time out after 1 s. 'Zombie work' = server still processes a request after its client gave up.

**Primary metrics:** `recovery_s`, `good_pct`, `wasted_responses`

## E08 — Gradual overload (ramp 50 → 1,000 rps): find the knee, observe goodput collapse

*kind:* `sim` · *variants (3):* `unbounded`, `bounded_q100`, `shed_wait_200ms`

**Hypothesis.** Throughput saturates at capacity but *goodput* (responses inside the SLO) collapses beyond the knee if queues are unbounded; bounding queueing delay preserves goodput at the cost of explicit rejections.

**Expected outcome.** Knee ≈ 500 rps for all; unbounded goodput → ~0 at the end of the ramp; bounded/shedding keeps ≈ capacity.

**Primary metrics:** `knee_rps`, `good_rps`, `rejected_pct`

## E09 — Queue saturation: bounded vs unbounded queue size at sustained 1.3× overload

*kind:* `sim` · *variants (6):* `q_0`, `q_10`, `q_50`, `q_200`, `q_1000`, `q_None`

**Hypothesis.** Small queues reject early but keep latency inside the SLO; large queues convert rejections into timeouts and wasted work (bufferbloat).

**Expected outcome.** good_pct peaks at small/moderate caps (≈ capacity/offered = 77%), a cliff appears when queue_cap/μ reaches the client timeout (Little's law), and unbounded is the worst; p99 rises with cap.

**Primary metrics:** `good_pct`, `p99_ms`, `timeout_pct`, `rejected_pct`

## E10 — Queue discipline under overload: FIFO vs LIFO vs priority vs FIFO-with-queue-timeout

*kind:* `sim` · *variants (4):* `fifo`, `lifo`, `prio`, `fifo_queue_timeout_200ms`

**Hypothesis.** Under sustained overload the discipline decides *who* suffers: priority queues protect critical traffic, LIFO protects the freshest requests, FIFO is the worst of both worlds.

**Expected outcome.** priority gives critical ≈100% success (and starves batch); FIFO collapses for everyone (<2%); LIFO and a queue-delay cap both rescue ~2/3 of ALL traffic without any notion of priority, because they stop serving requests whose clients have already given up.

**Primary metrics:** `critical_p99_ms`, `critical_ok_pct`, `batch_ok_pct`

## E11 — Admission control: 429 rate limiting vs 503 load-shedding vs priority-aware shedding

*kind:* `sim` · *variants (4):* `accept_all`, `token_bucket_450rps_429`, `queue_len_shed_503`, `priority_shed`

**Hypothesis.** Rejecting excess work early (cheaply) preserves goodput; priority-aware shedding additionally protects critical requests.

**Expected outcome.** All admission policies beat 'accept everything'; priority-aware shedding gives the best critical success rate.

**Primary metrics:** `good_pct`, `critical_ok_pct`, `rejected_pct`

## E12 — Backpressure: unbounded buffer vs drop-on-full vs blocking the producer

*kind:* `sim` · *variants (3):* `unbounded_buffer`, `drop_on_full`, `block_producer`

**Hypothesis.** Backpressure converts silent loss/latency inside the system into explicit lag at the source: nothing is lost, buffer memory stays bounded.

**Expected outcome.** unbounded: queue (memory) grows without bound; drop: loses ≈ (λ−μ)/λ of items; block: 0 loss, bounded buffer, producer lag grows.

**Design / assumptions.** A pipeline stage with buffer cap 100. Latency is measured end-to-end from the moment the item was *produced*.

**Primary metrics:** `lost_pct`, `max_queue`, `max_source_backlog`, `p99_ms`

