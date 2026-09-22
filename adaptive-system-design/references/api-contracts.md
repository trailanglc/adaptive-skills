# API contracts and evolution

Read this when designing or changing an API, webhook, event, or Go/client boundary.

## Define behavior before transport details

For each operation, state the actor, authorization outcome, input, successful result, business errors, side effects, idempotency expectation, and freshness requirement. Keep transport status separate from a stable machine-readable error code. Do not expose internal stack traces, SQL errors, or provider payloads as the public contract.

Specify where relevant:

- Identifier representation and whether it is opaque.
- Timestamp format, timezone, and precision.
- Null, omitted, and empty semantics.
- Exact representation for money or large integers that JavaScript cannot safely represent as a number.
- Pagination order and stability. Prefer a cursor when records can change during traversal or offset cost becomes material; use offset when its simplicity fits.
- Size limits, timeouts, and asynchronous acceptance behavior.

## Compatibility

Assume client and server versions can coexist during deployment. Prefer additive response fields and optional inputs. Treat changes to meaning, required fields, enum handling, ordering, nullability, status codes, and error codes as potential breaking changes.

Before removing or changing a contract, identify consumers, publish a migration path, observe remaining use, and define the retirement condition. Version only when coexistence cannot be handled cleanly by compatible evolution; a version number does not remove migration work.

For events and webhooks, include a stable event identity, event type, schema version when evolution needs it, occurrence time, and resource identity. Consumers must tolerate duplicate delivery and define behavior for unknown fields and event types.

## Source of contract

Choose one maintained source of truth: an OpenAPI or other schema, or the server implementation with explicit contract tests. Generated Go or TypeScript code is derived output, not an independently edited contract.

When schema generation is used, verify that CI detects stale generated files or regenerates deterministically. Use contract or integration tests for at least one success, authorization failure, validation failure, and business conflict on important operations.

## Review output

Report the current contract, the proposed change, compatibility during rollout, affected consumers, validation performed, and the condition for removing compatibility code.
