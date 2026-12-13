# References

## Reliability, overload and cascading failure
1. Beyer, Jones, Petoff, Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems.* O'Reilly, 2016 — ch. 21 *Handling Overload*, ch. 22 *Addressing Cascading Failures*. https://sre.google/sre-book/table-of-contents/
2. Bronson, Aghayev, Charapko, Zhu. "Metastable Failures in Distributed Systems." *HotOS 2021*.
3. Huang, Cano, Ma, Pekhimenko et al. "Metastable Failures in the Wild." *OSDI 2022*.
4. Maurer. "Fail at Scale." *ACM Queue* 13(8), 2015 (adaptive LIFO, controlled delay, load shedding at Facebook).
5. Nichols, Jacobson. "Controlling Queue Delay." *ACM Queue* 10(5), 2012 (CoDel).
6. Brooker. "Timeouts, retries, and backoff with jitter." Amazon Builders' Library; and "Exponential Backoff and Jitter," AWS Architecture Blog (2015).
7. Nygard. *Release It!* (2nd ed.), Pragmatic Bookshelf, 2018 — circuit breakers, bulkheads, timeouts.
8. Dean, Barroso. "The Tail at Scale." *Communications of the ACM* 56(2), 2013 (hedged requests, tail amplification).
9. Netflix Technology Blog / `Netflix/concurrency-limits` — adaptive concurrency limits (AIMD/Vegas/gradient).
10. Twitter Finagle documentation — *Retries* and `RetryBudget`.

## Queueing, performance and measurement
11. Little. "A Proof for the Queuing Formula L = λW." *Operations Research* 9(3), 1961.
12. Kleinrock. *Queueing Systems, Vol. 1: Theory.* Wiley, 1975 (M/M/1, M/M/c, Erlang C).
13. Harchol-Balter. *Performance Modeling and Design of Computer Systems.* Cambridge University Press, 2013.
14. Mitzenmacher. "The Power of Two Choices in Randomized Load Balancing." *IEEE TPDS* 12(10), 2001.
15. Schroeder, Wierman, Harchol-Balter. "Open Versus Closed: A Cautionary Tale." *NSDI 2006*.
16. Tene. "How NOT to Measure Latency" (talk; coordinated omission), 2015.
17. Jain, Chiu, Hawe. "A Quantitative Measure of Fairness and Discrimination for Resource Allocation in Shared Computer Systems." DEC-TR-301, 1984.
18. Law, Kelton. *Simulation Modeling and Analysis.* McGraw-Hill (common random numbers, output analysis).

## Forecasting and learning
19. Holt. "Forecasting seasonals and trends by exponentially weighted moving averages." *International Journal of Forecasting* 20(1), 2004 (reprint of 1957 report).
20. Hyndman, Athanasopoulos. *Forecasting: Principles and Practice* (3rd ed.), OTexts. https://otexts.com/fpp3/
21. Sutton, Barto. *Reinforcement Learning: An Introduction* (2nd ed.), MIT Press, 2018 (Q-learning).

## Security
22. OWASP. *API Security Top 10 — 2023.* https://owasp.org/API-Security/
23. OWASP. *Credential Stuffing Prevention Cheat Sheet*; *Denial of Service Cheat Sheet*.

## Data pipelines and agentic systems
24. Uber Engineering. "Building Reliable Reprocessing and Dead Letter Queues with Apache Kafka," 2018.
25. Apache Kafka documentation — consumer groups, offsets, back-pressure.
26. LLM provider documentation on **rate limits** (requests-per-minute, tokens-per-minute, `429`/`Retry-After`) — consult your provider's current limits.

## Simulation and test tooling
27. SimPy — discrete-event simulation in Python. https://simpy.readthedocs.io/
28. Grafana k6 — *constant-arrival-rate executor* and open vs closed models. https://grafana.com/docs/k6/latest/
29. Locust — distributed load testing. https://docs.locust.io/
30. ns-3 https://www.nsnam.org/ and OMNeT++ https://omnetpp.org/ — packet-level simulators (out of scope here, cited for contrast).
31. Agrawal et al. "Vidur: A Large-Scale Simulation Framework for LLM Inference." *MLSys 2024*; Alibaba *SimAI* — examples of high-fidelity infrastructure simulators that motivated the "simulate, don't just load-test" approach.
32. GitHub Docs — *Workflow syntax*, *Reusing workflows*, *Usage limits for Actions*. https://docs.github.com/en/actions

> Note: titles and venues are given from the authors' perspective of well-established works; verify details (volumes, URLs, current limits) against the primary source before citing formally.
