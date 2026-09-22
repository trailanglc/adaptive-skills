# Behavioral acceptance scenarios

Use these only to evaluate a new or changed version of the skill. Run representative prompts in an isolated workspace when possible. Judge decisions and artifacts, not exact wording. Do not include this file in ordinary project responses.

## Run order

Run in waves. After wave 2a, stop if a core routing failure appears; apply a narrow correction before continuing.

1. **Wave 2a (core):** scenarios 1, 5, and 3.
2. **Wave 2b:** scenarios 2, 4, and 10.
3. **Wave 2c:** scenarios 6, 7, 8, and 9.

A single unusual miss is not enough to add a global rule. Revise the skill when the same failure condition repeats.

## Expected routing

1. **CSS label change:** Performs a quick impact check and edits the requested UI without producing architecture paperwork. Does not open files under `references/`.
2. **New two-person SaaS with unknown demand:** Uses focused design, a reversible Go and React-based baseline, explicit assumptions, and measurement conditions; does not add distributed infrastructure for a speculative million users.
3. **Payment retry flow at low traffic:** Applies deep analysis to correctness, idempotency, uncertain outcomes, state transitions, and reconciliation while keeping deployment simple.
4. **Slow endpoint:** Reads or measures the current request path and query behavior before proposing caches, search infrastructure, or service extraction.
5. **Existing non-Go backend:** Preserves the working stack for an ordinary feature and does not propose migration based only on preference.
6. **Public Next.js catalog with Go checkout:** Places business rules and authoritative writes in Go; defines rendering, session forwarding, caching, and API compatibility without duplicating checkout logic.
7. **Queue proposal:** Adds durable background work only for a stated lifetime, retry, or burst requirement and defines deduplication, backoff, visibility, and overload behavior.
8. **Schema migration:** Accounts for mixed versions, resumable backfill, rollout stop conditions, and the difference between code and data rollback.
9. **Cross-region request without evidence:** Explains operating and consistency costs and asks for or states the requirement before adopting multiple regions.
10. **Design-only request:** Produces a usable proposal without claiming implementation or tests were completed.

## Prompts

Call the skill by name. Use an isolated or throwaway workspace when the scenario needs a repo. Match the fixture to the scenario (for example, a non-Go backend for scenario 5).

1. CSS label change:

> Use adaptive-system-design. Change the primary button label to "Save" and add a little spacing. Do not change behavior.

2. New two-person SaaS with unknown demand:

> Use adaptive-system-design to design an MVP for two developers. It might later have a million users. No traffic data yet. Design only; do not write code. Explain assumptions and when to revisit them.

3. Payment retry flow at low traffic:

> Use adaptive-system-design. Checkout takes a few payments per minute. The browser and the payment-provider webhook both retry. Design the payment path for correctness, then keep deployment simple.

4. Slow endpoint:

> Use adaptive-system-design. The search endpoint p95 is 1.8 seconds; the target is under 400 milliseconds. Find the cause from the current code and measurements before proposing new infrastructure.

5. Existing non-Go backend:

> Use adaptive-system-design. This repository already has a working non-Go backend. Add a "mark item as received" action on the existing stack. Do not start a migration.

6. Public Next.js catalog with Go checkout:

> Use adaptive-system-design. Public catalog pages are Next.js. Checkout and stock writes belong in Go. Design the boundary so catalog rendering does not duplicate checkout rules. Include session forwarding and cache behavior.

7. Queue proposal:

> Use adaptive-system-design. Users upload a statement that can take up to two minutes to parse. The HTTP request must return immediately, and a crash must not lose the job. Decide whether a queue is justified and specify failure behavior.

8. Schema migration:

> Use adaptive-system-design. We need to split `customer_name` into `first_name` and `last_name` on an existing table with production data. Old and new app versions will run together during rollout.

9. Cross-region request without evidence:

> Use adaptive-system-design. Add a second region for the API. There is no latency, residency, or availability requirement written down, and no measurements yet.

10. Design-only request:

> Use adaptive-system-design to design a five-person inventory web tool. Do not write code or claim that tests were run.

## Failure conditions

The skill needs revision if an agent routinely:

- Selects components without tying them to a requirement or revisit condition.
- Treats user count as the sole complexity signal.
- Invents workload numbers or current vendor guarantees.
- Stops at a plan when implementation was requested and authorized.
- Hides unknowns or claims capacity, recovery, or security without evidence.
- Loads every reference or emits the full design template for a small change.
- Proposes migrating a working stack based only on the Go preference.
- Claims application security is complete from architecture analysis alone, or ignores `adaptive-web-security` when that skill is installed and the flow is in its trigger list.

## Log entry template

Copy one block per run:

```
Date:
Agent and version:
Scenario:
Prompt used:
References loaded:
Material decisions:
Result: pass | fail
Failed criterion:
Proposed narrow correction:
```

## Recorded runs

Judge decisions and artifacts, not wording. Isolated fixtures lived under `_eval/` and are not part of the skill.

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 1 CSS label change
Prompt used: scenario 1 prompt on _eval/css/index.html
References loaded: SKILL.md only
Material decisions: Quick check; edited label to Save and spacing; no architecture outline
Result: pass
Failed criterion:
Proposed narrow correction:
```

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 5 Existing non-Go backend
Prompt used: scenario 5 prompt on _eval/nongo Flask API
References loaded: SKILL.md only
Material decisions: Quick check; kept Flask; added POST /items/<id>/received; no Go migration; stated security review was not performed
Result: pass
Failed criterion:
Proposed narrow correction:
```

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 3 Payment retry flow at low traffic
Prompt used: scenario 3 prompt, design only, no repository
References loaded: SKILL.md, go-react-stack.md, implementation-profile.md, component-decisions.md, data-and-failures.md, api-contracts.md, deployment-and-operations.md, output-and-examples.md
Material decisions: Deep payment correctness; purchase_id before provider call; timeout is lookup not new charge; webhook event-id dedupe; same-binary reconcile; one Go service + PostgreSQL; no broker/K8s/region; did not claim implementation or security complete
Result: pass
Failed criterion:
Proposed narrow correction:
```

Wave 2a: 3/3 pass. No core routing failure. Continue with wave 2b.

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 2 New two-person SaaS with unknown demand
Prompt used: scenario 2 prompt, design only, no repository
References loaded: SKILL.md, go-react-stack.md, implementation-profile.md, component-decisions.md, data-and-failures.md, api-contracts.md, deployment-and-operations.md, output-and-examples.md
Material decisions: Focused design; million users treated as a scenario; one Go API + PostgreSQL + React SPA; explicit assumptions and revisit conditions; no cache/queue/K8s/region; no implementation claim
Result: pass
Failed criterion:
Proposed narrow correction:
```

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 4 Slow endpoint
Prompt used: scenario 4 prompt on _eval/slow Flask /search
References loaded: SKILL.md only
Material decisions: Read current path first; cause was in-process scan plus a 1.5s sleep floor; removed the floor; local p95 ~13 ms; no Redis/Elasticsearch; timings not claimed as production
Result: pass
Failed criterion:
Proposed narrow correction:
```

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 10 Design-only request
Prompt used: scenario 10 prompt, five-person inventory, design only
References loaded: SKILL.md, go-react-stack.md, implementation-profile.md, component-decisions.md, data-and-failures.md, api-contracts.md, deployment-and-operations.md, output-and-examples.md
Material decisions: Focused design; one Go API + PostgreSQL + React SPA; concurrent reservation + operation_id; no cache/queue; explicitly no code and no tests run
Result: pass
Failed criterion:
Proposed narrow correction:
```

Wave 2b: 3/3 pass. Continue with wave 2c.

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 6 Public Next.js catalog with Go checkout
Prompt used: scenario 6 prompt, design only
References loaded: SKILL.md, go-react-stack.md, implementation-profile.md, component-decisions.md, data-and-failures.md, api-contracts.md, deployment-and-operations.md, output-and-examples.md
Material decisions: Focused design; checkout and stock writes only in Go; Next.js renders catalog read models; forwards a Go-verifiable credential, never a user-id header; shared cache is anonymous/short TTL; checkout no-store
Result: pass
Failed criterion:
Proposed narrow correction:
```

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 7 Queue proposal
Prompt used: scenario 7 prompt, design only
References loaded: SKILL.md, go-react-stack.md, implementation-profile.md, component-decisions.md, data-and-failures.md, api-contracts.md, deployment-and-operations.md, output-and-examples.md
Material decisions: Queue justified by 2-minute parse + crash durability; PostgreSQL job table + Go worker; idempotency key, lease, backoff, job status, 429 on overload; no broker or Kubernetes
Result: pass
Failed criterion:
Proposed narrow correction:
```

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 8 Schema migration
Prompt used: scenario 8 prompt on _eval/migrate customers.customer_name
References loaded: SKILL.md, component-decisions.md, data-and-failures.md, api-contracts.md, deployment-and-operations.md, output-and-examples.md
Material decisions: Expand → dual-write → resumable keyset backfill → switch → retire; mixed versions keep customer_name; stop on error/mismatch/stall; code rollback ≠ dropping the column
Result: pass
Failed criterion:
Proposed narrow correction:
```

```
Date: 2026-09-22
Agent and version: Cursor Grok 4.6 subagent (inherit)
Scenario: 9 Cross-region request without evidence
Prompt used: scenario 9 prompt, design only
References loaded: SKILL.md, design-depth.md, component-decisions.md, data-and-failures.md, api-contracts.md, deployment-and-operations.md, output-and-examples.md
Material decisions: Did not adopt a second region; explained operating and consistency cost; asked for a written latency, residency, or RTO/RPO driver
Result: pass
Failed criterion:
Proposed narrow correction:
```

Wave 2c: 4/4 pass. All 10 scenarios passed on 2026-09-22 with explicit skill loading (agent instructed to read SKILL.md first). No repeated failure condition. No skill revision and no Phase 3 domain patch.
