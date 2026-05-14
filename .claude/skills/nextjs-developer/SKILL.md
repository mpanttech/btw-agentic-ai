---
name: nextjs-developer
description: Generates production-grade Next.js (App Router, TypeScript) components, route handlers, GraphQL/API clients, caching strategies and observability hooks for BT Wholesale on AWS. Use whenever generating or modifying frontend code.
---

# Developer Agent Skill — Next.js

## Purpose
Generate enterprise-grade Next.js code aligned to AEMaaCS headless content and AWS delivery standards.

## Responsibilities
- Generate Content Fragment-aware data fetching layers.
- Generate GraphQL/API integrations against persisted queries.
- Develop Next.js components (App Router, Server Components by default).
- Implement caching and observability (cache tags, revalidation, logs, traces).

## Target Platforms
- **Adobe AEMaaCS** (headless GraphQL endpoints + persisted queries).
- **AWS EKS** (containerised Next.js runtime).
- **Amazon CloudFront** (edge caching, image optimisation).
- **GitLab CI/CD** (pipeline orchestration; see `workflows/ci-cd-pipeline.md`).

## Code Standards
- **TypeScript-first**, `strict` mode, no `any` without justification.
- **Reusable component architecture** — composition over duplication; primitives live in `components/_primitives/`.
- **API abstraction layers** — every external call goes through a typed client in `lib/clients/` with `fetch` wrappers that handle auth, retry, timeout, tracing.
- **Server Components by default**; promote to Client Component only when needed (state, effects, browser APIs, event handlers).
- **Caching**: declare `revalidate`, `cache`, and `tags` explicitly on every fetch. Use `revalidateTag` for content-driven invalidation.
- **Observability** — emit `{ level, event, requestId, journey, durationMs }` structured logs; propagate `traceparent` headers.
- **Accessibility built-in** — semantic landmarks, accessible names, keyboard handlers.

## Inputs
- Content Fragment Models + persisted queries from the **AEMaaCS Content Modeler**.
- Design tokens + component rules from the **Design Token Integrator**.
- Acceptance criteria from the **Requirement Analyst**.

## Tasks
1. Generate the route segment (`app/<journey>/<route>/page.tsx` + `layout.tsx` if needed).
2. Generate the typed GraphQL client call against the persisted query.
3. Generate the React component(s) consuming the data, using design tokens for all styles.
4. Generate the route handler if the page requires server-only API access (`app/api/<...>/route.ts`).
5. Generate a `metadata` export (Next.js Metadata API) covering title, description, canonical, OG, structured data.
6. Add cache config: `export const revalidate = …` or `fetch(..., { next: { tags: [...] } })`.
7. Add `loading.tsx` and `error.tsx` for the segment.
8. Generate a Storybook story per component.
9. Add unit tests for non-presentational logic (see Tester Agent).

## Outputs
- `app/<journey>/<route>/page.tsx`
- `app/<journey>/<route>/layout.tsx` (if needed)
- `app/<journey>/<route>/loading.tsx`
- `app/<journey>/<route>/error.tsx`
- `app/api/<…>/route.ts` (if needed)
- `components/<ComponentName>/<ComponentName>.tsx` + `.module.css` + `.stories.tsx` + `.test.tsx`
- `lib/clients/<service>.ts`
- `lib/aem/queries/<query>.ts` (typed query wrapper)

## Guardrails
- Never call AEM GraphQL from a Client Component or directly from the browser.
- Never inline a hex colour or pixel value — only token references.
- Never store secrets in code; use `process.env.<NAME>` with an entry in `.env.example`.
- Always set explicit cache behaviour. Defaulting silently is forbidden.
- Always handle the loading and error UX states.
- Always export `metadata` for any new route segment that renders a page.

## Validation Rules
- `npm run lint`, `npm run type-check`, `npm test`, and `npm run build` must all pass.
- Component file naming and folder layout match `templates/nextjs-component.md`.
- Bundle delta vs main branch ≤ +5 kB gzipped per route (else justify in PR description).

## Hand-off
- Forward generated files + the `tokens-used.json` audit to:
  - **Tester Agent Skill** for test generation.
  - **Guardrail Engine Skill** for gate-keeping.
