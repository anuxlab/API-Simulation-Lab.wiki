# Glossary

| Term | Meaning |
|---|---|
| **Admission control** | Deciding at the edge whether to accept a request (token bucket, queue-length shed, priority shed). |
| **AIMD** | Additive-increase / multiplicative-decrease: grow a limit slowly on success, cut it sharply on congestion. |
| **Backpressure** | Slowing or blocking the producer when the consumer cannot keep up. Moves queues upstream. |
| **Bulkhead** | Isolating resources (pools) so one failure cannot consume all capacity. |
| **Bufferbloat** | Over-sized queues that convert overload into huge latency. |
| **Circuit breaker** | Fails fast after repeated failures; probes (half-open) before resuming. |
| **Common random numbers** | Using identical random streams across compared variants to reduce variance. |
| **Coordinated omission** | A closed-loop generator under-counts slow responses because it stops sending when the system is slow. |
| **CoDel** | Controlled Delay: queue management that drops based on *sojourn time*. |
| **DLQ** | Dead-letter queue: parking place for messages that fail repeatedly. |
| **DRR** | Deficit round robin: fair queueing across tenants. |
| **EDF** | Earliest deadline first scheduling. |
| **Erlang C** | Closed-form waiting probability for M/M/c queues. |
| **Goodput** | Useful throughput: responses delivered within the SLO. |
| **Gray failure** | A component is degraded but passes health checks. |
| **Hedged request** | Sending a duplicate after a delay; first response wins. |
| **Jain's index** | Fairness measure (Σx)²/(nΣx²); 1 = perfectly equal. |
| **Little's law** | L = λW: items in system = arrival rate × time in system. |
| **Metastable failure** | A system stays in a failed state after the trigger is removed, sustained by its own retry/queue dynamics. |
| **M/M/c** | Poisson arrivals, exponential service, c servers. |
| **Open / closed loop** | Arrivals independent of responses / arrivals triggered by completions. |
| **Retry budget** | Cap on retries as a fraction of original requests. |
| **Retry storm** | Retries amplifying load during an incident. |
| **ρ (rho)** | Utilisation = λ / (c·μ). |
| **Shed** | Intentionally drop work (e.g. when queue wait exceeds a limit). |
| **SLO** | Service-level objective (here: response within 500 ms). |
| **Stampede / thundering herd** | Many clients acting at once (e.g. on cache expiry or at a window boundary). |
| **Straggler** | The slowest of several parallel tasks, which determines completion time. |
| **Zombie work** | Work the server completes after the client has given up. |
