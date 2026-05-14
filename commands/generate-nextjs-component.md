# /generate-nextjs-component

Invoke, in order:
1. **Design Token Integrator Skill**
2. **Next.js Developer Skill**
3. **Tester Agent Skill**
4. **Guardrail Engine Skill**

## Usage
```
/generate-nextjs-component <requirement-id> <component-name>
```

## Task
Generate a production-ready Next.js (App Router, TypeScript) component for the requested BT Wholesale feature, including data fetching, route segment files, design-token styling, Storybook story and tests.

## Mandatory inputs
- `outputs/<requirement-id>/requirements.md`
- `outputs/<requirement-id>/persisted-queries/*.graphql` (from `/generate-content-model`)
- `design-system/tokens.json` + `design-system/component-rules.md`

## Mandatory Checks
- **TypeScript** strict, zero `any` (or written justification).
- **Accessibility** — semantic landmarks, accessible names, keyboard interaction, focus visible.
- **SEO** — if it's a page-level component, exports `metadata` covering title, description, canonical, OG, structured data.
- **Design-token compliance** — no raw hex / px / ms in styles; produce `tokens-used.json`.
- **Caching** — every fetch declares `revalidate` or `tags`.
- **Unit tests** — co-located `.test.tsx`, ≥ 80 % statements for component logic.
- **Storybook example** — default + interactive states.
- **No hardcoded secrets / env URLs** — only `process.env.<NAME>` references with a `.env.example` row.

## Outputs
- `components/<Component>/<Component>.tsx`
- `components/<Component>/<Component>.module.css`
- `components/<Component>/<Component>.test.tsx`
- `components/<Component>/<Component>.stories.tsx`
- `app/<journey>/<route>/page.tsx` and supporting files (if this is a page-level component)
- `lib/aem/queries/<query>.ts` (typed wrapper, if needed)
- `outputs/<component-id>/tokens-used.json`
- `outputs/<component-id>/coverage-summary.json`
- `outputs/<component-id>/guardrail-report.json`

## Done when
- `lint`, `type-check`, `test`, `build` all green.
- Guardrail Engine returns `PASS` or `PASS_WITH_NOTES`.
