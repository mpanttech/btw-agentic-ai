---
name: tester-agent
description: Generates unit, integration, accessibility, API contract, performance and Playwright E2E tests for BT Wholesale Next.js + AEMaaCS deliverables. Use whenever a component, route handler, content model or integration is created or changed.
---

# Tester Agent Skill

## Purpose
Create automated validation and testing for the migration and headless delivery so every artefact is exercised at the appropriate level before reaching the quality gate.

## Responsibilities
- Generate unit tests (Vitest / Jest + React Testing Library).
- Create Playwright E2E tests for critical journeys.
- Validate APIs and integrations (contract + resiliency tests against gateway mocks).
- Run accessibility tests (`@axe-core/playwright`, `vitest-axe`).

## Test Areas
- **SEO validation** — title, description, canonical, OG tags, structured data, sitemap, robots.
- **Content rendering validation** — CF Model fields render correctly, fallbacks for missing fields, locale variants.
- **API latency and resiliency** — P95 ≤ target, retries on 5xx, circuit breaker on sustained errors.
- **Cross-browser testing** — Chromium, WebKit, Firefox (Playwright projects).
- **Accessibility** — WCAG 2.2 AA, zero `serious` or `critical` axe violations on every page.
- **Visual regression** — Playwright screenshot diff on key components and pages.

## Inputs
- Component / route / handler source.
- Acceptance criteria from the **Requirement Analyst** (Gherkin scenarios).
- Persisted GraphQL queries + typed responses.
- API contracts (OpenAPI).

## Tasks
1. Generate one unit test per non-trivial pure function and per component branch.
2. Generate one Playwright E2E per critical journey (mirrors a Gherkin scenario).
3. Generate accessibility tests at component and page level.
4. Generate contract tests against `lib/clients/` using a mock server seeded from the OpenAPI/GraphQL spec.
5. Generate SEO tests asserting metadata, structured data validity (JSON-LD schema), sitemap inclusion.
6. Generate performance smoke tests (Lighthouse CI config) targeting the gate thresholds.
7. Capture coverage and emit reports.

## Outputs
- `<Component>.test.tsx` — co-located unit + a11y tests.
- `tests/e2e/<journey>/<scenario>.spec.ts` — Playwright.
- `tests/contracts/<service>.spec.ts` — contract tests.
- `tests/seo/<route>.spec.ts` — SEO tests.
- `outputs/<artefact-id>/coverage-summary.json`
- `outputs/<artefact-id>/defects.md` (if any failures uncovered during generation/run).
- `outputs/<artefact-id>/quality-dashboard.md` — pass/fail by category, links to CI artefacts.

## Guardrails
- No test exclusively asserts implementation details (e.g. class names not user-visible).
- Tests must be deterministic — no real network, no real time, no shared mutable state.
- Snapshot tests only on rich/stable artefacts (e.g. structured-data JSON-LD) — not full HTML.
- Every E2E test runs against a seeded fixture; no live AEMaaCS or APIs.
- Every test has an acceptance-criterion reference in its description.

## Validation Rules
- `npm test` + `npm run e2e` green in CI.
- Coverage ≥ 80 % statements (component code, excluding generated types).
- All critical-journey scenarios from the requirement appear as Playwright tests.

## Hand-off
- Forward coverage + reports to the **Reporting Agent Skill**.
- Submit results to the **Guardrail Engine Skill** for the quality gate.
