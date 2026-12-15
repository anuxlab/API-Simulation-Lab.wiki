# Design & Coding Patterns for Overload-Safe APIs

Each pattern states **the problem**, **the mechanism**, **the evidence from this lab**, **the code** (from `examples/patterns.py`, stdlib-only, unit-tested by `tests/test_patterns.py`) and **when not to use it**. Pair with [[Case-Studies]] (where the pattern would have helped) and [[Production-Playbook]] (starting values).

```mermaid
flowchart TD
  Q{{"What are you seeing?"}} --> A["Latency cliff / queues growing"]
  Q --> B["Incident outlasts its trigger"]
  Q --> C["One tenant / bot hurts others"]
  Q --> D["Scaling doesn't add throughput"]
  Q --> E["Agents / pipelines misbehave"]
  A --> A1["Bounded queue · deadlines · load shedding · AIMD limiter"]
  B --> B1["Retry budget + breaker + jitter · kill switch · staged rollout"]
  C --> C1["Cost-based limits · DRR fair queue · per-tenant bounds · layered defence"]
  D --> D1["Find shared bottleneck · cache + single-flight · shard · cut payload"]
  E --> E1["Pacer · AgentGuard · quorum fan-out · DLQ · backlog-aware scaling"]
```

---

## P1. Bounded queue + bulkhead (E09, E16, E23)

**Problem.** An unbounded queue converts overload into latency, then into timeouts and zombie work. **Mechanism.** At most *W* run, at most *Q* wait, the rest are rejected immediately. **Sizing rule (Little's law).** `Q ≲ 0.25 × timeout × throughput`; beyond `timeout × throughput` *every* request times out.

![Bufferbloat cliff](images/F03_bufferbloat_cliff.png)

**Evidence.** E09: q=200 → 75.9 % good; q=1000 → 0.7 %. A queue of 10 beats 0 by +10.6 points (micro-burst absorption).

```python
class Bulkhead:
    def __init__(self, workers, queue):
        self.sem, self.queue, self.waiting, self.lock = threading.Semaphore(workers), queue, 0, threading.Lock()
    def run(self, fn, timeout=None):
        with self.lock:
            if self.waiting >= self.queue: raise Rejected("queue full")      # → HTTP 503 + Retry-After
            self.waiting += 1
        got = self.sem.acquire(timeout=timeout)
        with self.lock: self.waiting -= 1
        if not got: raise Rejected("queue wait exceeded timeout")
        try: return fn()
        finally: self.sem.release()
```
*Not for:* work that must never be dropped — put it behind a durable queue with a DLQ (P9) instead.

---

## P2. Retry with exponential backoff, **full jitter**, **budget** and **deadline** (E19–E23, A01, A05)

**Problem.** Retries multiply load exactly when the server is weakest. **Mechanism.** Limit attempts, spread them with jitter, cap them at ~10 % of traffic, and never exceed the caller's deadline.

```mermaid
flowchart TD
  S([request failed or timed out]) --> R{retryable error?<br/>attempts left?}
  R -- no --> F([fail fast])
  R -- yes --> D{deadline remaining<br/>> backoff?}
  D -- no --> F
  D -- yes --> B{retry budget<br/>has a token?}
  B -- no --> F
  B -- yes --> K{circuit breaker<br/>allows?}
  K -- no --> F
  K -- yes --> W["sleep uniform(0, min(cap, base·2^n))"] --> T([try again])
```

**Evidence (E21, 30 seeds).** Backoff+jitter alone: 4.8× amplification and **∞ recovery in 30/30 seeds**; + budget: 92.5 ± 2.1 s; + budget + breaker: **0.5 ± 0.24 s**.

![Retry storm summary](images/F06c_retry_summary.png)

```python
def backoff_delay(attempt, base=0.1, cap=10.0, rng=random):
    return rng.uniform(0.0, min(cap, base * 2 ** (attempt - 1)))        # FULL jitter

class RetryBudget:                                  # allow retries ≈ 10 % of first attempts
    def __init__(self, ratio=0.1, max_tokens=100.0, initial=10.0): ...
    def on_request(self):  self.tokens = min(self.max, self.tokens + self.ratio)
    def try_retry(self):   ...                      # consume 1 token or refuse

result = call_with_retries(lambda timeout: http_get(url, timeout=timeout),
                           max_attempts=3, budget=budget, breaker=breaker,
                           deadline=Deadline(2.0), retryable=lambda e: isinstance(e, (TimeoutError, ConnectionError)))
```
*Not for:* non-idempotent calls without an **idempotency key** (see API contract below).

---

## P3. Circuit breaker (E21–E23)

**Mechanism.** Closed → *open* when the error ratio over a window exceeds a threshold → *half-open* after a cool-down, probing with a few requests → closed again on success.

```mermaid
stateDiagram-v2
  [*] --> Closed
  Closed --> Open: error ratio ≥ 50 % over ≥ 20 calls
  Open --> HalfOpen: after open_s (1–5 s)
  HalfOpen --> Closed: probe succeeds
  HalfOpen --> Open: probe fails
```

**Evidence (E22).** 35,758 calls reached a dead backend without a breaker vs 26–67 with one (500–1,400× fewer), failures return in 0 ms instead of 167 ms. **Trade-off:** `open_s = 30` kept the circuit open 21.5 s after the backend recovered.

![Circuit breaker](images/F07_circuit_breaker.png)

```python
breaker = CircuitBreaker(window=50, min_calls=20, threshold=0.5, open_s=5.0, probes=3)
if not breaker.allow(): return fallback()          # fail fast; protect the dependency
try: r = call(); breaker.record(True)
except Exception: breaker.record(False); raise
```

---

## P4. Adaptive concurrency limit (AIMD) (E25)

**Problem.** A static limit is right for exactly one capacity. **Mechanism.** `limit += 1/limit` per fast success; `limit *= 0.9` (at most once per cooldown) on slow/failed responses.

**Evidence (E25).** During a 50 % capacity dip: no limit 1.0 % good, static-450 1.0 %, static-250 45.7 %, **adaptive 57.8 %** (whole run 92.8 % vs 41.7 %).

![Adaptive limit](images/F13_adaptive_limit.png)

```python
lim = AdaptiveConcurrencyLimiter(initial=20, latency_target=0.1)
if not lim.try_acquire(): return http_503(retry_after=1)
t0 = time.monotonic()
try:   resp = handle(); lim.release(time.monotonic() - t0, ok=True)
except Exception: lim.release(time.monotonic() - t0, ok=False); raise
```

---

## P5. Load shedding by priority and utilisation (E10, E11, E27; Stripe)

**Mechanism.** Reject early and cheaply; protect critical traffic; prefer **LIFO or a queue-delay cap** to FIFO under overload.

![Queue discipline](images/F04_queue_discipline.png)

**Evidence.** Under 1.5× overload FIFO serves < 2 % of *every* class; LIFO or a 200 ms queue timeout serves ≈ 66 % of every class; strict priority serves critical 100 % (batch 0 %). A queue-length shedder reaches the theoretical maximum (66.7 %).

```python
shed = LoadShedder(start=0.8)                      # drop probability ramps 0→1 from 80 % to 100 % utilisation
if not shed.admit(utilisation=pool.busy / pool.size, critical=req.is_critical):
    return http_503(retry_after=1 + random.random())
```
*Not for:* correctness-critical writes without client retry + idempotency.

---

## P6. Cost-based rate limiting (E11, S02, A01)

**Problem.** Counting requests ignores that one request can cost 40× another (GraphQL depth, regex, report generation, LLM tokens). **Mechanism.** Meter *cost units* and reject over-complex requests outright.

**Evidence (S02).** Attacker = 2 % of requests, 44 % of the load: request-count limit 70.7 % legit success (no help); **cost limit 99.9 %**; plus a complexity cap 100 %.

```python
bucket = TokenBucket(rate=40, burst=40)            # 40 cost-units per second per client
cost = estimate_cost(query)                         # depth × breadth, tokens, rows, bytes …
if cost > MAX_COST or not bucket.allow(cost):
    return http_429(retry_after=bucket.retry_after(cost))
```

---

## P7. Single-flight and stale-while-revalidate (X02)

**Problem.** A hot cache key expires; hundreds of identical expensive queries hit the backend at once.

```mermaid
sequenceDiagram
  participant C1 as Client 1
  participant C2 as Client 2..N
  participant S as SingleFlight
  participant DB as Backend
  C1->>S: get(key) (miss)
  S->>DB: ONE query
  C2->>S: get(key) (miss, in flight)
  Note over C2,S: waiters block on the same call
  DB-->>S: value
  S-->>C1: value
  S-->>C2: value (shared)
```

**Evidence (X02, constant 200 ms query).** DB peak 96 rps (none) → 1 rps; p99 407 → 102 ms (single-flight) → 1 ms (SWR: serve stale, refresh in background).

```python
sf = SingleFlight()
value = cache.get(key) or sf.do(key, lambda: load_from_db(key))
```
Also: **canonicalise cache keys** (ignore unknown query parameters) — S04: DB load 804 → 98 rps.

---

## P8. Pace, don't hammer: a client-side pacer for quota-limited APIs (A01, A05)

**Problem.** Agent fleets and bulk jobs retry 429s immediately; the provider's limit bounds throughput anyway, but naive retries burn **28.5 calls per completed task (98 % are 429s)**; backoff cuts that to 2.8 but triples p99.

```python
pacer = LLMPacer(rps=10, tps=20_000, margin=0.9)    # shape to BOTH requests/s and tokens/s
pacer.wait(est_tokens=prompt_tokens + max_tokens)    # delays instead of failing
resp = client.chat(...)                              # honour Retry-After if a 429 still arrives
```
*Tuning:* the 90 % margin left ≈ 24 % of the quota unused in A01 — measure and raise it.

---

## P9. Dead-letter queue + backlog-aware scaling (A04)

```mermaid
flowchart LR
  P[Producers] --> Q[(Main queue)] --> C{Consumer}
  C -- ok --> OK[(Sink)]
  C -- fail, attempt < N --> Q
  C -- fail, attempt = N --> D[(Dead-letter queue)] --> H[Human / replay tool]
  Q -. "queue age & depth" .-> AS[Autoscaler]
  AS -. "add consumers" .-> C
```

**Evidence.** Retry-in-place: 2.0 % processed (10 poison messages pin 10 consumers; backlog 141 k). Requeue-forever: 98.8 % processed but 1.5 attempts/message. **DLQ after 3**: 99.5 % processed, 0.5 % parked. **Backlog-aware** autoscaling: backlog peak 9,090 → 2,250 and p99 28.7 → 6.6 s; **arrival-rate** autoscaling: bit-identical to static (blind to a slow sink).

```python
consume(messages, handle=process, dlq=dead_letters, max_attempts=3)
```

![Agentic and pipelines](images/F16_agentic.png)

---

## P10. Agent guard: steps, tokens, wall-clock, **repetition** (A02)

```python
guard = AgentGuard(max_steps=200, max_tokens=400_000, max_seconds=900, repeat_limit=8)
while True:
    action = agent.plan()
    reason = guard.check(action_signature=(action.tool, hash(action.args)), tokens_used=agent.last_tokens)
    if reason: return abort(reason)                  # "repetition_loop" | "max_steps" | "token_budget" | "wall_clock"
    agent.execute(action)
```
**Evidence (A02).** 3 % stuck tasks burn 32 % of tokens (worst task 867 k tokens ≈ 50× typical). Step caps / budgets: waste 17–18 %, success −2.3 pts. **Repetition detection: waste 3 %, success unchanged.** Combine: semantic detector for waste, hard caps for the worst case.

---

## P11. Quorum fan-out with deadline and hedging (E15, A03)

**Evidence.** Wait-for-all across 20 tool calls (5 % failing each): step success 31.6 %, p99 13.9 s. **Quorum 16/20:** 97.1 % success, p99 4.1 s. Hedging after 30 ms cut p99 65 % at +6 % calls (E15).

![Fan-out and LB](images/F10_lb_and_fanout.png)

```python
results = gather(calls, quorum=16, deadline=Deadline(5.0), hedge_after=0.03)
```

---

## P12. Fairness: DRR queue + per-tenant bounds (E28)

**Evidence.** FIFO's Jain index: **0.996** while **17 %** of well-behaved tenants' requests fail; DRR gives them 99.97 % and the noisy tenant the remainder (same total throughput); static quotas waste capacity (240 vs 497 rps). Report *per-class success*, not only an index.

![Fairness, autoscaling, Pareto](images/F14_fairness_autoscale_pareto.png)

---

# HTTP/API contract checklist (what clients need from you)

| Situation | Response | Required headers / behaviour |
|---|---|---|
| Client over its rate/cost quota | **429 Too Many Requests** | `Retry-After` (seconds or date), rate-limit state headers; **add server-side jitter** to the value you return (S06) |
| Server overloaded / shedding / dependency down | **503 Service Unavailable** | `Retry-After`; fail in milliseconds; do not queue past the client's timeout |
| Request too large / too complex | **413** / **422** | stable error code; never a stack trace (P01 probe: `verbose_error_leak`) |
| Retried unsafe operation | accept `Idempotency-Key` | store key → result for ≥ 24 h; return the stored result on replay |
| Long work | **202 Accepted** + status URL | `Location`, poll interval hint; avoids holding workers (P1) |
| Deadline known | propagate `X-Request-Deadline` / gRPC deadline | server **drops expired work** (E20: 7.4× goodput under overload) |
| Bulk reads | cursor pagination + large `limit` | bigger pages beat parallelism under a request quota (A05: 7× faster, 0 × 429) |
| Payload size | field selection, compression, conditional GET (`ETag`) | egress ≈ 12× compute at 20 KB payloads (E37) |

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 2
RateLimit-Policy: "burst";q=100;w=1
RateLimit: "burst";r=0;t=2
Content-Type: application/problem+json

{"type":"https://api.example.com/problems/rate-limit","title":"Rate limit exceeded","status":429,"detail":"Cost budget 40 units/s exhausted","retry_after_seconds":2.4}
```
```yaml
# OpenAPI 3: make overload part of the contract
responses:
  "200": {description: OK}
  "429":
    description: Quota exhausted
    headers: {Retry-After: {schema: {type: integer}, description: "seconds; clients MUST add jitter"}}
  "503":
    description: Shedding load
    headers: {Retry-After: {schema: {type: integer}}}
```

---

# Anti-patterns observed in the lab

| Anti-pattern | Observed effect | Experiment |
|---|---|---|
| Unbounded queue + client timeouts | goodput 0 for 38 s after a 6 s spike | E07 |
| Immediate / fixed / backoff-only retries | permanent overload in 30/30 seeds | E21 |
| Retry at the same boundary (naive `Retry-After`) | 24.6 % success, 9.5× burst | S06 |
| Static limit above the offered load | never engages (identical to no limit) | E25 |
| Round-robin across unequal replicas | 50 % good while capacity is 80 % used | E14 |
| Failover without headroom | healthy regions 100 % → 24 % inside the window | E35 |
| Lockout as the only credential-stuffing defence | 77 % of legit logins rejected | S01 |
| Rate-based autoscaler for a slow dependency | identical to static | A04 |
| In-place retry of poison messages | 2 % processed | A04 |
| Fail-closed on every optional dependency | 0 % availability in the incident window | S07 |
