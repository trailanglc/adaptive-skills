# Outputs and examples

## Quick check

For a small implementation task, a few sentences can cover: affected boundary, decision, and validation. Do not emit the full design outline below.

## Focused or deep design

Adapt this outline. Omit sections that do not affect the task.

1. Goal, scope, and important facts or assumptions.
2. Chosen design depth and the reason.
3. Proposed components and main request or job flow.
4. Data ownership, invariants, interfaces, and failure behavior.
5. Important decisions: requirement → choice → simpler alternative → cost → revisit condition.
6. Implementation sequence, rollout, and recovery where needed.
7. Validation evidence or a specific validation plan; unresolved questions.

For a durable decision record, capture context, choice, considered alternative, consequences, and revisit condition. Reference concrete files and measurements when available. Keep proposed behavior separate from current behavior.

## Sample response: quick check

Request: Change the submit button label to "Save" and increase its spacing.

Quick check. The change stays in the existing button component. No API, schema, or deployment boundary is involved.

I will update the label and spacing in that component, then confirm the form still renders the button with the new text.

Then make the edit. Do not add an architecture outline, component list, or requirements interview.

## Sample response: focused design

Request: Build an MVP that two developers can operate. It may later serve a million users. No workload data yet. Design first; do not write code.

Focused design. The future user count is a scenario, not observed load.

**Scope.** Staff sign-in, create records, and list their own records. Out of scope: public viral growth, multi-region, and a marketplace.

**Assumptions (reversible).** New project, so Go API + PostgreSQL + a React-based client (Next.js if public pages need pre-rendering; otherwise a React SPA calling Go). TypeScript on the client. One deployable backend. HTTP/JSON.

**Main flow.** Browser → Go → PostgreSQL. Go owns authentication outcomes, authorization, and writes. The client handles UI states only.

**Data rules.** A record has one owner. List and update queries are scoped to that owner. Concurrent edits to the same record use the database row as the source of truth.

**Decisions.**
- One Go service and one database now, not separate services. Simpler alternative (static site + files) cannot enforce ownership or concurrent writes. Revisit when an independently owned bounded context must scale or fail separately.
- No cache, queue, or Kubernetes. There is no measured latency, burst, or availability requirement. Revisit when p95 exceeds the stated target after query work, or when a job must survive the request.

**Implementation plan.** Schema and owner-scoped API first, then the client list/create flow, then backups. Measure request rate, write errors, and p95 on the list endpoint.

**Unresolved.** Hosting provider and whether the first users are public or invited. Neither blocks the baseline.

## Sample response: deep design, simple deployment

Request: Checkout takes a few payments per minute. Clients and the provider webhook retry. Analyze the payment path, then keep deployment simple.

Deep analysis on the payment flow only. Low traffic does not lower correctness risk. One Go service and the existing database remain enough to operate.

**Invariant.** One customer purchase attempt leads to at most one captured charge and one paid order.

**Identities.** The client sends a stable `purchase_id`. Go stores that key with the intended amount and status before calling the provider. The provider idempotency key is derived from the same `purchase_id`.

**Uncertain outcome.** A timeout does not mean the charge failed. On retry, look up `purchase_id` first. If a charge is already captured or pending, return the stored result; do not create a second provider payment.

**Webhook.** Treat delivery as at-least-once. Dedupe on provider event id. Advance only legal transitions: `pending → paid`, `pending → failed`. Ignore duplicates. A webhook that arrives before the client retry must leave a state the retry can read.

**Reconciliation.** A periodic job lists locally `pending` purchases older than the provider's stated settle window and fetches provider state. Manual review for mismatches. This is a business recovery path, not an undo.

**Deployment.** Same API process; the reconcile job can share the binary with a separate entrypoint if it must not block requests. No new queue unless purchase intake must be accepted when the provider is down for longer than the request — not required here.

**Validation.** Duplicate client submit; webhook replay; timeout after the provider captured; two webhooks in reverse order. Report which of those were actually run.

## Example: small internal inventory application

Request: Five employees need a web tool to receive stock and reserve items. One developer maintains it.

Use focused design, with deeper attention to concurrent reservations. A single application and transactional database are plausible. Define whether stock can be negative and enforce the reservation rule atomically. Address authorization and backups. Do not infer a need for a cache or message broker from the word "inventory." Validate two simultaneous reservations against the same remaining stock.

## Example: modest traffic, payment side effects

Request: A checkout receives only a few payments per minute, but clients and payment webhooks can retry.

Use deep analysis for the payment flow while keeping deployment simple. Define purchase identity, provider idempotency, duplicate webhook handling, legal state transitions, and reconciliation of uncertain results. Never equate low traffic with low correctness risk. Test retries and the case where the provider completes a charge before the caller times out.

## Example: slow endpoint in an existing monolith

Request: Make a search endpoint faster. Its p95 latency is 1.8 seconds; target is below 400 milliseconds.

Read the request path and measure where time goes. Inspect query plans and external calls before proposing a new service. Compare relevant indexing, query changes, pagination, or a search index if requirements justify it. A cache is appropriate only with defined keys and stale-result tolerance. Re-measure with representative data and workload; do not call a local timing a production guarantee.

## Example: uncertain demand for a new SaaS

Request: Build an MVP that may eventually serve a million users. Two developers, limited budget, no workload data.

Use focused design. Treat the future user count as a scenario, not observed load. Clarify important workflows and correctness rules, choose reversible boundaries, and provide a simple initial deployment. Identify what to measure and conditions for revisiting it. Do not block ordinary implementation on speculative capacity planning.

## Example: user requires microservices

Request: Use the organization's existing service platform and separate billing from catalog.

Respect the constraint. Analyze ownership and communication on that platform. Keep the number of services limited to justified boundaries, state cross-service consistency and recovery, and compare a simpler option only to explain the trade-off. Do not silently substitute a monolith.

## Example: copy or CSS change

Request: Change a button label and spacing.

Use a quick check and implement the edit. No database review, architecture document, queue discussion, or requirements interview is needed unless the edit changes behavior across a system boundary.

## Teach while doing

When the user wants to learn, add a short explanation alongside the decision:
- Concept: idempotency means repeating an operation does not repeat its business effect.
- Project connection: retrying checkout should return the existing purchase result.
- Experiment: send the same purchase request twice and inspect the stored purchase and provider effect.

Use the same structure for caching, concurrency, or background work. Increase explanation only when requested; do not turn every implementation into a lecture.
