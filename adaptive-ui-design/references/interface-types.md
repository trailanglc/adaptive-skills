# Interface types and template routing

Load only the matching template folder. Prefer the most specific match. If none fit, use `web-prototype`.

| Need | Template | Notes |
| --- | --- | --- |
| General landing, marketing, docs, or SaaS page | [templates/web-prototype](../templates/web-prototype/) | Seed HTML + layout library |
| SaaS product landing | [templates/saas-landing](../templates/saas-landing/) | Hero, features, proof, pricing, CTA |
| Analytics or operations dashboard | [templates/dashboard](../templates/dashboard/) | Dense, scannable, stateful |
| Mobile app screen set | [templates/mobile-app](../templates/mobile-app/) | Phone-width seed + layouts |
| Mobile onboarding carousel | [templates/mobile-onboarding](../templates/mobile-onboarding/) | Multi-step intro |
| Sign-in / signup UI | [templates/login-flow](../templates/login-flow/) | UI only; security elsewhere |
| Waitlist / early access | [templates/waitlist-page](../templates/waitlist-page/) | Capture form + social proof |
| Pricing comparison | [templates/pricing-page](../templates/pricing-page/) | Plans and CTA |
| Task board | [templates/kanban-board](../templates/kanban-board/) | Columns and cards |
| Floating contact / help widget | [templates/contact-widget](../templates/contact-widget/) | Overlay or docked widget |
| Low-fidelity structure | [templates/wireframe-greybox](../templates/wireframe-greybox/) | Grey boxes, no brand polish |
| Annotated wireframe | [templates/wireframe-annotated](../templates/wireframe-annotated/) | Structure plus callouts |

## Selection rules

1. If the user names a template or page type, use that match.
2. If the request is "wireframe" or "greybox", do not apply full brand polish.
3. If implementing inside an existing client app, still use the template's workflow and checklist as guidance after [template-overrides.md](template-overrides.md), but write project files instead of a parallel HTML artifact unless the user asked for a standalone prototype. See [react-delivery.md](react-delivery.md).
4. Do not mix two templates in one delivered UI. Compose sections inside one chosen type.
5. For multi-screen mobile work, start from `mobile-app` and use `mobile-onboarding` or `login-flow` only for those specific flows.
