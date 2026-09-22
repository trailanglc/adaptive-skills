# Security controls and performance

Security controls consume CPU, memory, connections, storage, network calls, and operator attention. Include their overhead in capacity and latency decisions. Do not remove an enforcing control merely to improve a benchmark; first measure the real bottleneck and choose a safer implementation.

## Place work at the correct boundary

Validate untrusted data and authorize sensitive effects at each service that owns the operation. Avoid repeating an identical expensive remote lookup at many layers when a short-lived, integrity-protected assertion with clear issuer, audience, scope, expiry, and revocation behavior can carry the required fact. Local verification does not eliminate object-level authorization or current business-state checks.

Compile and reuse schemas, regular expressions, parsers, HTTP clients, database handles, key sets, and policy engines where their libraries support safe reuse. Bound request bodies and reject invalid structure before expensive database, cryptographic, file, or external-service work.

## Understand intentionally expensive controls

Password hashing is intentionally expensive. Select supported parameters from current guidance, then benchmark on production-like hardware and set concurrency limits so login traffic cannot exhaust the service. Never replace password hashing with a fast general-purpose hash for performance.

Cryptographic verification, token parsing, sanitization, policy evaluation, and database row-level rules must be measured with realistic payloads and policy sizes. Optimize library use, key retrieval, query plans, and indexes before weakening verification.

## Cache carefully

Cache public keys, provider metadata, compiled policies, and other non-secret verification material according to their rotation and freshness rules. Bound cache size and define refresh failure behavior. Do not fetch identity-provider metadata or keys synchronously for every request when maintained caching and rotation behavior is available.

Authorization results can become stale after permission changes or revocation. Cache them only with explicit subject, tenant, resource, action, policy-version, and expiry scope, plus an invalidation or bounded-staleness decision. Never share a user-specific decision under an incomplete cache key.

## Isolate expensive or untrusted work

For file scanning, media parsing, archive inspection, exports, and similar expensive controls, quarantine input before use and process asynchronously when the product can wait. Apply size, time, memory, recursion, and concurrency limits. Do not make content available before required scanning completes.

Use bounded worker pools, backpressure, circuit breakers where appropriate, and separate resource budgets so abusive security-sensitive work cannot starve ordinary requests or recovery operations. Rate limiting should reject early and must not depend on a slower system than the service it protects without a defined fallback.

## Logging and observation

Security logging must remain useful under attack without becoming a denial-of-service vector. Avoid credentials and large raw payloads, bound field sizes, aggregate repetitive events, and preserve counts when sampling. Protect the logging pipeline from blocking request processing indefinitely.

Measure p50, p95, and p99 latency, throughput, saturation, database pool wait, external identity-provider latency, cache hit behavior, worker age, and rejection rates where relevant. Test normal load, expected bursts, malicious input, cache miss, key rotation, policy refresh, and dependency outage.

Report the control being measured, workload, environment, result, acceptable limit, and any security trade-off. A faster local microbenchmark does not prove production capacity or safe failure behavior.
