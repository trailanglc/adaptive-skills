# Business logic, state, and concurrency

Technical input validation does not prevent a valid-looking request from abusing the product's rules. Model the business process from the perspective of a dishonest but authenticated user.

## Trusted values and invariants

Write the rules that must remain true: a coupon is redeemed once, stock does not fall below the allowed limit, one approval cannot approve itself, a refund cannot exceed the captured amount, a user cannot claim their own referral, or a quota applies across all concurrent requests.

Derive security-relevant values on the server from authoritative data. Accept product IDs and quantities, then calculate price, tax, discount, ownership, tenant, entitlement, balance, and allowed transition on the server. Hidden fields, disabled inputs, client state, and signed-in UI paths are still attacker-controlled inputs.

## Explicit state transitions

Represent important multi-step workflows with server-side state and allowed transitions. Each operation checks current state, actor, prerequisites, expiry, and whether the step has already completed. Reject skipped, repeated, reversed, or stale transitions without partial side effects.

Bind one-time links, approvals, reset tokens, vouchers, and confirmations to the intended actor, purpose, resource, expiry, and single-use state. Do not let a valid token for one operation authorize another.

## Concurrency and replay

Treat check-then-act operations as race candidates. Enforce invariants with a database constraint, conditional write, transaction and appropriate isolation, or another atomic coordination mechanism. Verify the affected-row or conflict result. A fast code path is not atomic.

Use stable operation identities and idempotency for retryable external effects. Define scope, payload matching, in-progress response, expiry, and stored result. Idempotency does not replace an invariant such as available balance or legal state transition.

## Abuse economics

Look for features that dispense value or costly work: trials, referrals, coupons, credits, reservations, exports, password reset, verification messages, search, generation, and invitations. Define per-account, per-tenant, per-resource, device, and network controls as the use case requires. Rate limiting alone may be bypassed through multiple accounts or identifiers.

Observe anomalies that indicate rule abuse without collecting unnecessary personal data. Define who can investigate and reverse fraudulent effects.

## Verification

Test invalid order, repeated terminal action, manipulated price or role, boundary values, multiple identities controlled by one actor where relevant, and simultaneous requests against the same resource. Verify database state and external effects, not only HTTP responses. Static scanners cannot establish that product rules are correct.
