# API contracts and evolution

Read this when designing or changing an API, webhook, event, or server/client boundary.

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

Choose one maintained source of truth: a schema (often OpenAPI), or the server implementation with explicit contract tests. Generated code in any client or server language is derived output, not an independently edited contract.

Keep the repository's existing contract pipeline when one already works. Do not add a second toolchain, and do not switch languages to obtain a generator.

## Choose the mechanism for this stack

Match the mechanism to the server language and framework, then to each client language. Name the chosen tool in the design and say why it fits that stack. Examples below show the shape of a fit; they are not a required library list. Confirm the current maintained tool for the framework before adding a dependency.

**Code-first.** The server implementation is the source. Export a schema from the handlers and models the framework already type-checks. The schema lists paths, methods, parameters, and request or response types. Use this when that framework can derive a schema from code, and the team changes handlers more often than a hand-written spec. Only operations the generator is told about appear; internal functions stay out. Illustrative fits: Rust with utoipa, Go with a generator that matches the router in use, Python with FastAPI or a Django REST schema extension, TypeScript with the NestJS, tsoa, or Zod-based OpenAPI tool the app already uses, JVM with springdoc, .NET with its Swagger integration.

**Spec-first.** A maintained schema file is the source. Generate server stubs and client types from it. Use this when several languages share one contract, or when the framework does not export a reliable schema from code. Generate each language with that language's maintained generator (for example OpenAPI Generator, or the native generator for Go, TypeScript, Python, or Java). Do not hand-edit the generated files.

Skip a schema file when generating it would not reduce drift. Cover important operations with contract tests instead.

When generation is used, one command should refresh the schema and every derived client. CI detects stale generated files or regenerates them deterministically. Use contract or integration tests for at least one success, authorization failure, validation failure, and business conflict on important operations.

## Review output

Report the current contract, the proposed change, compatibility during rollout, affected consumers, validation performed, and the condition for removing compatibility code.
