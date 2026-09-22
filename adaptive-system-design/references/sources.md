# Sources and attribution

## Foundation

This skill is an independent adaptation informed by **The System Design Primer**, by **Donne Martin and contributors**:

- Repository: https://github.com/donnemartin/system-design-primer
- Upstream license: https://github.com/donnemartin/system-design-primer/blob/master/LICENSE.txt
- Upstream copyright notice: Copyright 2017 Donne Martin.
- License: Creative Commons Attribution 4.0 International, https://creativecommons.org/licenses/by/4.0/
- Reviewed: 2026-09-21 against master commit `ae9bbd7` and the repository license. The topic links below continue to point to the live repository; use the commit when a reproducible comparison matters. This is not a full reproduction. No endorsement by the original authors is implied.

The adapted topic selection and conceptual summaries retain attribution under CC BY 4.0. Changes include a plain-English agent workflow, selective reading, design-depth criteria, practical failure and migration guidance, and new examples. These additions should not be presented as quotations or rules written by the upstream authors.

## Primer topic map

Follow these links for learning and greater detail; normal skill use does not require fetching every page.

- Requirements and design sequence: https://github.com/donnemartin/system-design-primer#how-to-approach-a-system-design-interview-question
- Performance and scale: https://github.com/donnemartin/system-design-primer#performance-vs-scalability
- Latency and throughput: https://github.com/donnemartin/system-design-primer#latency-vs-throughput
- Consistency: https://github.com/donnemartin/system-design-primer#consistency-patterns
- Availability: https://github.com/donnemartin/system-design-primer#availability-patterns
- Network delivery: https://github.com/donnemartin/system-design-primer#content-delivery-network and https://github.com/donnemartin/system-design-primer#load-balancer
- Storage: https://github.com/donnemartin/system-design-primer#database
- Caching: https://github.com/donnemartin/system-design-primer#cache
- Background work: https://github.com/donnemartin/system-design-primer#asynchronism
- Exercises: https://github.com/donnemartin/system-design-primer#system-design-interview-questions-with-solutions

## Scope of the adaptation

The Primer provides a useful progression from requirements to components, trade-offs, and bottlenecks. This package converts that progression into an implementation-oriented decision process. It is not an exhaustive summary of the repository, a substitute for vendor documentation, or a guarantee that every generated design is correct.

Design-depth levels, risk-based validation, idempotency details, outbox handling, migration guidance, and learning prompts are practical additions. Validate product-specific guarantees with current primary documentation. Treat historical architecture examples and latency figures as context rather than current operational facts.

## Personalized stack guidance

The Go and React/Next.js preference comes from the user. TypeScript is a suggested default added by this skill. Implementation guidance and official documentation links are in `go-react-stack.md`; they are separate from the Primer adaptation.

The replaceable implementation profile, API evolution guidance, deployment and operations guidance, and behavioral acceptance scenarios are also practical additions. Security remains at architecture-requirement level here; detailed application security belongs to the separate `adaptive-web-security` skill. Detailed interface craft and UI templates belong to the separate `adaptive-ui-design` skill.
