# Choose depth and estimate only what matters

## Signals that change the design

Assess dimensions separately; do not combine them into a made-up numerical score.

- **Correctness:** Can a wrong result lose money, expose another user's data, oversell stock, or break a contractual rule? Analyze the invariant even at low traffic.
- **Workload:** Are there large files, bursts, hot records, slow queries, or long tasks? Use the relevant workload, not total registered users.
- **Availability and recovery:** What stops working when a component fails? How long can recovery take, and how much recent data can be lost?
- **Distribution:** Does work cross processes, services, external vendors, or regions? Each boundary can time out or finish without the caller knowing.
- **Delivery and operation:** Who deploys, observes, repairs, and pays for the system? A small team is a reason to reduce operational burden.
- **Change risk:** Will old and new versions coexist? Is there existing data or a public contract to preserve?
- **Control overhead:** Which required authentication, authorization, encryption, validation, audit, scanning, or abuse controls add CPU, storage, database, network, or external-dependency cost? What happens when they are saturated or unavailable?

A single strong signal can justify deep analysis of one flow. None automatically requires microservices. Existing complexity does not justify expanding it.

## Estimates

Calculate only when the answer affects a choice. Label every input with its source and units. Show ranges if inputs are uncertain.

- Average requests/second = requests/day / 86,400.
- Peak requests/second = average requests/second × an explicit assumed or measured peak factor.
- Approximate in-flight work = arrival rate × average time spent in the system, under a stable workload. This does not establish capacity or tail latency.
- Raw storage = records/day × bytes/record × retention days. Add indexes, replicas, backups, and overhead separately.
- Transfer rate = responses/second × average response bytes. Consider uploads separately.
- A first worker estimate = arrival rate × average task duration / target utilization per single-task worker. Validate against bursts and duration variation.

Example: 100,000 requests/day is about 1.16 requests/second on average. An assumed 20× burst is about 23 requests/second. These figures alone do not justify distributed services: a request doing costly computation differs from a cached lookup.

Use p95 or p99 latency targets when tail latency matters. State the measurement window and workload. Do not size for peaks using average demand alone.

Measure required controls in the end-to-end path. Include cache misses, key or policy refresh, abusive input, authentication-provider latency, logging backpressure, and scanning queues where relevant. Optimize placement, reuse, bounded concurrency, queries, indexes, and asynchronous work before proposing a weaker control.

## Evolution conditions

Write conditions tied to observed limits, not arbitrary user counts:
- Investigate query plans and indexes when database time dominates endpoint latency.
- Consider additional application instances when measured capacity or availability requirements justify them; first identify local state.
- Consider a queue when work must survive the request lifetime or absorb a known burst, with a defined completion delay.
- Consider separating a module when independent scaling, ownership, or isolation provides a concrete benefit exceeding the operating cost.
- Consider partitioning when measured data or write limits exceed a simpler store's practical capacity after relevant optimization.

A condition is a reason to investigate, not an automatic infrastructure change.
