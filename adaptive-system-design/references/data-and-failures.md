# Data rules and failure behavior

Read this for stateful flows, external effects, multi-tenant data, or consequential failures. Apply relevant sections only.

## Start with invariants

An invariant is a rule that must remain true, including under concurrency and retries. Examples: a confirmed seat is assigned once; a tenant cannot read another tenant's records; one purchase attempt must not charge twice.

Locate enforcement at a trustworthy boundary: database constraints, an atomic operation, a transaction, or an explicit coordination mechanism. A UI check or a read-then-write sequence alone does not prevent races. State the isolation or concurrency behavior the rule needs; verify the actual database's guarantees.

## Consistency

State freshness requirements per operation. A profile view may tolerate delay while a balance-changing operation needs stricter coordination. Eventual consistency does not promise a fixed delay. Synchronous replication alone is not proof of the consistency model an application requires.

During a network partition, a distributed system cannot guarantee both linearizable consistency and availability for every request. Do not use CAP as a blanket instruction to choose two properties in all conditions. Explain what each affected operation does: reject, wait with a limit, or accept potentially stale/conflicting state.

## Duplicate requests and uncertain outcomes

A timeout does not prove an operation failed. The server or external provider may already have committed it. Before retrying a side effect, use a stable operation identity and a way to check the result.

For idempotency keys, define caller scope, storage, expiry, payload matching, in-progress behavior, and replayed response. Coordinate the key with the business effect atomically where possible. A unique key inserted after the effect leaves a duplicate window.

Queue delivery may repeat. Make consumers safe to retry; do not claim end-to-end exactly-once effects based on broker settings. Limit retries, add backoff with jitter, and identify non-retryable errors.

## Changes crossing boundaries

A database commit and a message publish can fail independently. If both must be coordinated, consider a transactional outbox or an equivalent mechanism. Publishing and consumption can still repeat; deduplication remains necessary.

Across independent services, define intermediate states and reconciliation. Compensation is a business action, not always a true undo. Avoid distributed transactions unless their actual guarantees and operating cost fit the requirement.

## Access and sensitive data

Check identity and authorization on the server. For multi-tenant systems, scope reads, writes, cache keys, jobs, and exports to the tenant. Identify sensitive fields, retention, secret storage, and relevant trust boundaries. Use established mechanisms rather than inventing cryptography or authentication.

## Rollout and recovery

For consequential migrations, consider expand → backfill → switch → retire. Make interrupted backfills resumable. Check compatibility while old and new application versions coexist. Distinguish code rollback from data rollback: reverting code may not undo a destructive transformation or an external payment.

Specify recovery time objective (maximum acceptable recovery duration) and recovery point objective (maximum acceptable data loss) when they affect design. Replication is not a substitute for a backup that survives deletion or corruption. Validate restoration before claiming a recovery target is achievable.

## Select failure checks

Choose scenarios relevant to the change: concurrent writes; retry after a lost response; crash between state change and publication; duplicate or reordered delivery; stale cache; unavailable dependency; failed backfill; restore from backup. Explain expected user-visible behavior and recovery. Report untested scenarios rather than implying they passed.
