# Deployment and operations decisions

Read this when a design changes deployment units, migrations, workers, reliability, or production operation.

## Deployment topology

Name each independently deployed process and what it owns. For Go plus Next.js or React, decide whether the browser calls Go directly or through a frontend server, where TLS terminates, how identity reaches Go, and which origins and domains are involved. Do not add a frontend proxy without a rendering, session, composition, or network-boundary reason.

Choose whether the API and workers use one artifact with different entrypoints or separate artifacts. Sharing code does not require sharing failure or scaling behavior. Define where scheduled work runs and how duplicate execution is controlled.

## Configuration and environments

Keep environment-specific endpoints, credentials, and capacity outside source code. Validate required configuration at startup. Development, staging, and production should preserve important behavioral properties while allowing different scale; document intentional differences that can hide failures.

Treat current provider limits and prices as facts to verify, not enduring assumptions. Define ownership of DNS, certificates, database migrations, backups, and external credentials.

## Release and migration

Prefer backward-compatible database and API changes while old and new versions coexist. For consequential data changes, use expand, backfill, switch, then retire. Make backfills resumable, observable, and bounded so they do not starve normal traffic.

Define deployment health checks, the signal that stops rollout, and how to recover. Code rollback may not reverse schema transformations, messages, emails, or payments. State the recovery path for irreversible effects before rollout.

## Observability

Instrument user outcomes and resource limits rather than collecting data without a decision. Relevant signals may include request rate, errors, latency distribution, saturation, database pool wait, dependency failures, job age, retries, and business failures.

Measure security-related dependencies and work separately when they can dominate the path: identity-provider latency, token or policy verification, rate-limit storage, audit pipeline backpressure, key refresh, and quarantine or scanning queues. Define safe degradation; a control outage must not silently turn into unrestricted access.

Use correlation identifiers across client-facing requests, jobs, and external calls where useful. Logs should be structured enough to search and should avoid secrets and unnecessary personal data. Add traces when cross-boundary latency or causality is otherwise hard to diagnose.

Alert on actionable symptoms tied to a response. A runbook should say how to confirm impact, mitigate it, recover, and verify recovery. Do not claim an availability or recovery target until monitoring and restore or failover exercises support it.

## Readiness questions

- Can a new instance start without local hidden state?
- What happens to in-flight requests and jobs during shutdown?
- Can schema migration and mixed application versions coexist?
- What signals show users are failing even when processes are running?
- Who owns recovery for each external dependency?
- Has backup restoration been tested against the stated recovery objective?
