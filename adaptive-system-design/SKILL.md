---
name: adaptive-system-design
description: Designs new systems and guides material architecture changes using requirements, existing code, operational constraints, and System Design Primer concepts. Use for application architecture, persistence, public APIs, integrations, reliability, deployment boundaries, or scaling decisions. For isolated UI, copy, or local bug fixes, use only a brief impact check unless a system boundary changes. For full interface design or prototypes, prefer adaptive-ui-design when that skill is installed.
---

# Adaptive System Design

Choose the simplest design that meets the actual requirements. Increase design depth when correctness, failure impact, or operational needs justify it. User count alone does not determine complexity.

Use plain English internally and the user's language in explanations. Define unfamiliar terms briefly. This skill uses standard files and relative links; it requires no particular agent, cloud, framework, or external tool.

## Preferred stack

For new projects, prefer **Go for backend services** and **React-based clients**. Choose **Next.js** when its rendering and framework features fit the product, or a **React single-page application** when a browser client fits better. These are user preferences, not reasons to migrate a working project. TypeScript is a suggested client-language default, not an explicit user requirement.

Explicit task requirements and project constraints take precedence. Keep the existing stack for ordinary maintenance. If a different technology materially fits better, explain why before committing to a costly stack change. Do not create a backend when the product does not need one.

Read [references/go-react-stack.md](references/go-react-stack.md) when choosing the stack or changing a Go/client boundary. For a new Go and React-based application, also read [references/implementation-profile.md](references/implementation-profile.md) and treat its defaults as replaceable starting points. Keep business rules and authoritative writes in Go when Go is the chosen backend. Avoid implementing the same business operation independently in Go and Next.js.

## 1. Understand the task and the existing system

Read available project instructions, relevant code, dependencies, schema, tests, deployment settings, and architecture decisions. Follow the actual request path and data ownership before suggesting a change. If there is no repository, work from requirements and label assumptions.

Identify only what can change the design:
- User actions and desired outcomes; what is outside scope.
- Data ownership, sensitive data, and rules that must always hold.
- Expected workload: peak traffic, concurrency, payload size, read/write mix, growth, and long-running work.
- Acceptable latency, downtime, stale reads, and data loss.
- Team size, budget, hosting limits, delivery deadline, and existing technology.

Include the cost of authentication, authorization, encryption, validation, policy evaluation, audit logging, rate limits, file scanning, and other required controls in latency, throughput, storage, dependency, and capacity assumptions. Security is part of the workload rather than an unmeasured final layer.

Identify sensitive data, external inputs, privileged operations, and trust boundaries at architecture level. State the required authentication, authorization, isolation, and audit outcomes. Detailed vulnerability controls belong to `adaptive-web-security` when that skill is available; see Knowledge boundaries. Do not claim the design is secure from architecture analysis alone.

Separate observed facts, user requirements, estimates, and unknowns. Never invent measurements or treat guesses as commitments. Ask a focused question only when its answer materially changes a costly or hard-to-reverse choice. Continue independent work while that choice is unresolved. Use explicit, reversible assumptions for low-impact gaps.

Respect explicit user constraints. If they conflict, explain the conflict and offer a concrete adjustment. Do not silently change the product, stack, or scope.

## 2. Choose the amount of design work

These are review depths, not maturity scores or mandatory architecture styles.

- **Quick check:** Local change, known boundaries, low failure impact. Check contracts, data integrity, and relevant tests. Implement within the current architecture. A short rationale is enough.
- **Focused design:** New application or a change to persistence, public APIs, integrations, background work, or deployment boundaries. Explain requirements, main flow, data rules, failure behavior, and a practical implementation plan.
- **Deep design:** High consequence of errors, strict availability or recovery needs, cross-region behavior, complex consistency, or demonstrated capacity limits. Add failure scenarios, workload estimates, alternatives, rollout, recovery, and evidence needed to validate the design.

Apply deeper analysis only to affected parts. A small payment service may need deep correctness analysis with a simple deployment. A popular static site may need little backend design.

Do not open files under `references/` for a quick check. Read [references/design-depth.md](references/design-depth.md) only when the depth choice is unclear or an estimate would change a decision.

## 3. Design from requirements to decisions

For each important flow:
1. Trace input, authorization, processing, storage, external calls, and response.
2. State the source of truth and the rules that must always hold.
3. Define interface boundaries and synchronous versus background work.
4. Explain what happens on timeout, duplicate request, partial failure, or dependency outage where relevant.
5. Identify a likely bottleneck and how to verify it.

Reuse sound existing patterns. For a small new application, consider one backend deployable with clear modules and one suitable data store, plus the client deployment when needed, before adding distributed infrastructure. Static sites, local tools, embedded systems, and batch jobs may not need a backend at all.

For every meaningful new component, state:
- The requirement or evidence that makes it necessary now.
- A simpler alternative and why it falls short, if it does.
- The new operating cost and failure modes.
- A measurable condition for revisiting the decision.

For an expensive security control, preserve the required protection and design its operating path: early rejection, bounded resource use, safe reuse, scoped caching, appropriate indexes, asynchronous quarantine, backpressure, and failure behavior. Do not weaken or remove a control based only on assumed performance; measure it with representative normal, burst, malicious, cache-miss, and dependency-failure workloads.

Do not add caches, queues, replicas, microservices, sharding, Kubernetes, or multiple regions just because they appear in a reference architecture. Do not remove necessary controls merely to keep a design small. When the user explicitly requires a technology, work within that constraint and explain relevant trade-offs.

Read only the files named here that apply to this task, and only the relevant sections. Never load every file in `references/`. Do not read [references/acceptance-scenarios.md](references/acceptance-scenarios.md) or [references/sources.md](references/sources.md) during ordinary project work.

Read [references/component-decisions.md](references/component-decisions.md) for component choices. For stateful or consequential work, also use [references/data-and-failures.md](references/data-and-failures.md). Read [references/api-contracts.md](references/api-contracts.md) when an API or client/server boundary changes. Read [references/deployment-and-operations.md](references/deployment-and-operations.md) when the change affects deployment units, migrations, workers, availability, or production operation.

## 4. Match the output to the request

- **Design request:** Deliver a usable proposal. Do not imply that code was implemented.
- **Implementation request:** Write the minimum necessary design explanation, then implement and validate the authorized change. Do not stop at a plan or introduce a separate design approval gate without a concrete reason.
- **Review request:** Identify observable gaps, consequences, and targeted remedies. Do not rewrite the system by default.
- **Learning request:** Explain the chosen approach, one plausible alternative, and a small experiment. Connect each concept to the user's project.

Use [references/output-and-examples.md](references/output-and-examples.md) for output shapes, sample response length, and example decisions. Skip irrelevant sections. Keep small-task explanations short. Use a diagram only when it clarifies a flow or boundary. Follow existing documentation conventions; otherwise save durable design notes only when useful, for example in `docs/architecture.md` or an architecture decision record. Do not generate paperwork for every edit.

## 5. Implement, check, and revise

For implementation, work in small useful increments that include the interface, data behavior, and relevant verification. Preserve existing contracts unless changing them is in scope. For schema or interface changes, consider compatibility during rollout and what happens if deployment stops halfway.

Select checks from the risks: business-rule tests, integration tests at changed boundaries, concurrent-write tests, duplicate-delivery tests, or workload measurements. Test real failure paths where practical. Do not claim load capacity, recovery, or security based on code inspection alone. Report checks actually run and material checks still missing.

Revisit only decisions affected by new evidence. State what changed and why. End with the implemented or proposed result, the main trade-off, validation status, and any unresolved assumption that could change the design.

## Knowledge boundaries

The Primer supplies a learning framework, not a current vendor specification or a complete production checklist. This skill adds practical rules for scope, correctness, migration, and operations. See [references/sources.md](references/sources.md) for attribution and source topics.

For login, admin access, user or tenant data, public APIs, payments, file uploads, webhooks, external URLs, or secrets, also apply `adaptive-web-security` if that skill is installed. If it is not, stay at architecture-requirement level, state that application-security review was not performed, and do not claim the design is secure.

For landing pages, dashboards, mobile screens, login UI, wireframes, or visual prototypes, also apply `adaptive-ui-design` if that skill is installed. This skill may note client boundaries and stack choice, but detailed visual craft and template-driven interface work belong there.

Use current official documentation when relying on a product's guarantees, API, limits, security behavior, or price. If it is unavailable, make a vendor-neutral proposal and identify what remains unverified. Do not require online access just to apply the bundled reasoning framework.

When evaluating or updating this skill, use [references/acceptance-scenarios.md](references/acceptance-scenarios.md). These scenarios are maintenance checks, not a checklist to include in normal project responses.
