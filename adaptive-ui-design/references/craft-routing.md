# Craft routing

Read only the craft files the current surface needs. Paths are relative to the skill root.

| Situation | Read |
| --- | --- |
| Almost any styled UI | [craft/typography.md](../craft/typography.md), [craft/color.md](../craft/color.md) |
| Marketing, landing, waitlist, pricing | also [craft/anti-ai-slop.md](../craft/anti-ai-slop.md) |
| Strong hierarchy or editorial rhythm | also [craft/typography-hierarchy.md](../craft/typography-hierarchy.md) |
| Long reading surfaces | also [craft/typography-hierarchy-editorial.md](../craft/typography-hierarchy-editorial.md) |
| Dashboards, lists, forms, mobile apps | also [craft/state-coverage.md](../craft/state-coverage.md) |
| Interactive UI with focus and labels | also [craft/accessibility-baseline.md](../craft/accessibility-baseline.md) |
| Login, signup, settings, intake forms | also [craft/form-validation.md](../craft/form-validation.md) |
| Motion, transitions, microinteractions | also [craft/animation-discipline.md](../craft/animation-discipline.md) |
| Pricing, onboarding, dense dashboards | also [craft/laws-of-ux.md](../craft/laws-of-ux.md) when composition, not just styling, is the risk |
| Arabic / Hebrew / Persian or mirrored layout | also [craft/rtl-and-bidi.md](../craft/rtl-and-bidi.md) |

## Defaults by template

- `web-prototype`, `saas-landing`, `waitlist-page`, `pricing-page`: typography, color, anti-ai-slop, accessibility-baseline
- `dashboard`, `kanban-board`: typography, color, state-coverage, accessibility-baseline, laws-of-ux when density or choice overload matters
- `mobile-app`, `mobile-onboarding`, `login-flow`: typography, color, state-coverage, accessibility-baseline, form-validation when inputs exist, animation-discipline when motion is shipped
- `wireframe-*`: skip anti-ai-slop brand polish; keep structure and annotation clarity
- `contact-widget`: typography, color, accessibility-baseline, form-validation if it collects input

Do not open [craft/README.md](../craft/README.md) or [craft/FUTURE_SECTIONS.md](../craft/FUTURE_SECTIONS.md) during ordinary project work unless maintaining the skill.
