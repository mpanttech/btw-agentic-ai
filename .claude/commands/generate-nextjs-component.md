---
description: Generate a production-grade Next.js (App Router, TypeScript) component for an analysed requirement; runs design tokens, dev, tests and guardrails.
argument-hint: <requirement-id> <ComponentName>
---

You are executing the **`/generate-nextjs-component`** command defined in `commands/generate-nextjs-component.md`.

## Arguments
`$ARGUMENTS` — split into `<requirement-id>` and `<ComponentName>`. If only one arg supplied, ask the user for the component name and stop.

## Step 1 — Load skills + inputs
Read in this order:
- `skills/design-token-integrator/SKILL.md`
- `skills/nextjs-developer/SKILL.md`
- `skills/tester-agent/SKILL.md`
- `skills/guardrail-engine/SKILL.md`
- `design-system/tokens.json`
- `design-system/component-rules.md`
- `templates/nextjs-component.md`
- `templates/test-case.md`
- `outputs/<requirement-id>/requirements.md` — required.
- `outputs/<requirement-id>/persisted-queries/*.graphql` — required if available.
- All `guardrails/*.md`.

If `requirements.md` is missing, instruct the user to run `/analyse-requirements` first and stop.

## Step 2 — Apply Design Token Integrator
- Resolve every visual decision in the component to a token reference.
- Produce `outputs/<component-id>/tokens-used.json`.
- Produce `outputs/<component-id>/contrast-report.md` if there are text/bg pairings.

## Step 3 — Apply Next.js Developer Skill
Generate, using `templates/nextjs-component.md`:
- `components/<ComponentName>/<ComponentName>.tsx`
- `components/<ComponentName>/<ComponentName>.module.css`
- `components/<ComponentName>/<ComponentName>.stories.tsx`
- `components/<ComponentName>/README.md`
- `lib/aem/queries/<query>.ts` (typed wrapper, if needed)
- If page-level: `app/<journey>/<route>/page.tsx` (+ `layout.tsx`, `loading.tsx`, `error.tsx` as needed).

Defaults:
- Server Component (no `"use client"` unless justified in README).
- TypeScript strict, no `any`.
- CSS Modules + design tokens only.
- Explicit cache: `revalidate` or `tags`.

## Step 4 — Apply Tester Agent Skill
Generate, using `templates/test-case.md`:
- `components/<ComponentName>/<ComponentName>.test.tsx` (unit + axe).
- `tests/e2e/<journey>/<scenario>.spec.ts` (Playwright — one per critical journey scenario).
- `tests/contracts/<service>.spec.ts` if a new client was introduced.

Emit `outputs/<component-id>/coverage-summary.json`.

## Step 5 — Apply Guardrail Engine Skill
Validate every generated artefact. Emit:
- `outputs/<component-id>/guardrail-report.json` + `.md`.

If status = `BLOCKED`, fix and re-run from Step 3.

## Step 6 — Report back
Print a short summary: files created (paths), tokens used count, coverage %, guardrail status, recommended next command (`/validate-guardrails` then `/generate-report`).

## Constraints
- Never inline a hex / px / ms outside `var()`.
- Never call AEM GraphQL from a Client Component or directly from the browser.
- Never store secrets in code; use `process.env.<NAME>` with a `.env.example` entry.
- Always export `metadata` for a new page-level route segment.
- Bundle delta target ≤ +5 kB gzipped per route.
