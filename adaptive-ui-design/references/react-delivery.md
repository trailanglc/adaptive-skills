# React and existing-client delivery

Read this for Path B: implement or change UI inside an existing client app. Use the chosen template for section rhythm, states, and checklist intent after [template-overrides.md](template-overrides.md). Do not copy the HTML seed into the repo.

## Map template intent onto project files

| Template region | Typical project target |
| --- | --- |
| App chrome, nav, top bar | Existing layout, shell, or sidebar |
| KPI row, cards, tables | Existing `StatCard`, `Card`, `Table`, or equivalents |
| Charts | Existing chart component or a small inline SVG if the repo has none |
| Form fields and errors | Existing input, label, and form primitives |
| Empty / loading / error | The real data boundary on that route |

Change the minimum pages and shared components. Reuse the project's styling approach (tokens, Tailwind theme, CSS modules, styled-components, or equivalent). Do not add `index.html` next to a framework route unless the user asked for a standalone prototype.

## Dashboard example

For an orders dashboard in a Next.js app: add or update the route the project already uses (for example `app/(dashboard)/orders/page.tsx`), compose existing cards and table components, and include empty, loading, and error states. Pull numbers from the real data path or label samples as sample. Leave authorization and API ownership to `adaptive-web-security` and `adaptive-system-design` when those skills are installed.

## Other client stacks

If the working client is Vue, Svelte, or another framework, stay on that stack. Apply the same mapping: template for structure and states, project files for implementation.

## Verify

When browser tools are available, open the changed route and exercise the primary interaction. If they are not, say what could not be verified.
