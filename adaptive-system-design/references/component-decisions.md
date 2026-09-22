# Component decisions

Use the sections relevant to the task. These are decision prompts, not a list of required components.

## Application boundaries

Keep cohesive business operations together when they share transactions and deployment needs. Use modules to separate responsibilities before introducing network boundaries. Separate services when independent ownership, deployment, fault isolation, or scaling has a concrete benefit. Then define contract ownership, data ownership, and cross-service failure handling.

For an existing system, prefer a targeted change over migration to a favorite stack. Compare migration cost and coexistence requirements when a replacement is truly needed.

## Storage and access patterns

Start with the data and required queries. Relational storage is a useful candidate for transactions, constraints, and flexible querying. Document, key-value, search, graph, or analytical stores need an access-pattern reason; popularity is not one. A local application may use an embedded database or files.

State identifiers, important constraints, transaction boundaries, indexes, pagination, and retention where relevant. Keep a clear authoritative record when copying data into search or analytics systems. Specify how derived data is rebuilt and how stale it may be.

Before adding read replicas, determine whether expensive queries, missing indexes, or excess round trips explain the problem. With replicas, account for replication lag and route freshness-sensitive reads appropriately. Before sharding, identify a partition key, skew, cross-partition operations, and how repartitioning would work.

## Caching

Cache when repeated work is costly and stale data has a defined tolerance. Specify the cached item, key, tenant/user scope, expiry, invalidation, miss behavior, and capacity limit. Keep the source of truth explicit.

Consider synchronized expiry and cache stampedes. Decide whether a cache outage falls back to the database, serves bounded stale data, or rejects some work. Check whether the fallback would overload the source. Avoid caching authorization decisions without a revocation strategy.

## Background work and queues

Use background work when the response need not wait, when work needs durable retries, or when buffering meets a known requirement. A scheduled job or database-backed job system may be sufficient.

Specify the acceptance response, durable job creation, deduplication, ordering scope, retry limit, backoff, dead-letter or manual recovery path, and job status visibility. Monitor oldest-job age as well as queue length. Limit intake or concurrency when consumers cannot keep up. A queue postpones work; it does not create processing capacity.

## Network and delivery

Use a CDN for suitable cacheable content when geography or repeated transfer cost matters. Define freshness and treatment of private content. Use a load balancer when routing, health checks, or multiple instances require it. Determine where sessions and uploads live before adding instances.

Choose HTTP, streaming, or bidirectional connections from interaction needs. Define timeouts, payload limits, connection limits, and reconnect behavior where applicable. Real-time delivery needs a policy for missed messages, not just an open connection.

## Availability

Start with the required user-visible service level and failure scope. Redundancy is useful only if failover, dependencies, and data recovery work. Multiple instances on the same failing host do not provide host-failure isolation.

For multi-region designs, justify the requirement and specify write ownership, conflict policy, failover, routing, and recovery. Do not promise that adding a region automatically improves consistency or reliability.

## Operation and cost

Use managed services when their guarantees and cost fit the team's constraints. Include fixed cost, usage, storage, transfer, and operational effort. Verify current prices before giving a budget commitment.

Expose enough signals to detect failed user outcomes: errors, latency, saturation, and flow-specific indicators such as stuck jobs or duplicate effects. Assign a recovery action to material alerts. Keep secrets and unnecessary personal data out of logs.
