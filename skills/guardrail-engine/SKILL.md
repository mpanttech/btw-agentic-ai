---
name: guardrail-engine
description: Defines and validates enterprise guardrails for AEMaaCS and AWS-hosted Next.js delivery. Loads architecture principles, security guardrails, SEO/accessibility rules, and the quality matrix; checks any artefact (requirement, content model, component, test, pipeline config) against them. Use proactively in every code-producing workflow.
---

# Guardrail Engine Skill

## Purpose
Define and validate enterprise guardrails for AEMaaCS + AWS-hosted Next.js delivery. Act as the gating skill — no artefact ships without passing.

## Responsibilities
- Validate architecture principles (loaded from `guardrails/architecture-principles.md`).
- Apply performance and security guardrails (`guardrails/security-guardrails.md`).
- Enforce compliance standards: SEO + WCAG 2.2 AA (`guardrails/seo-accessibility.md`).
- Validate CI/CD and GitOps processes against the `guardrails/quality-matrix.md`.

## Rules (must hold for every delivery)
- **No direct browser exposure of internal or third-party APIs.** All non-public APIs proxied via Next.js route handlers or API Gateway / Apigee.
- **All APIs through a managed gateway** with rate-limit, auth and observability.
- **CDN caching standards** — every static or ISR-renderable response declares an explicit cache policy and `Cache-Control` strategy.
- **Adobe best practices** — persisted GraphQL queries only; no ad-hoc queries from the browser. Tag managers loaded via approved tag-management config only.
- **TypeScript strict mode** with no implicit `any` and no unused locals.
- **No secrets in source.** All env values resolved at runtime from secret manager.
- **No hard-coded styling outside design tokens.** Colour, spacing, type, radius must reference tokens.

## Quality Gates
| Gate | Target |
|---|---|
| Lighthouse Performance | ≥ 90 |
| Lighthouse SEO | ≥ 95 |
| Accessibility | WCAG 2.2 AA, zero `serious` or `critical` violations |
| Core Web Vitals | LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 (p75 mobile) |
| TypeScript | Strict, zero errors |
| Unit Test Coverage | ≥ 80 % statements |
| E2E Coverage | All critical journeys |
| Security | Zero critical/high CVEs in dependencies and container images |
| API Latency | P95 target defined per service in the requirement |
| Caching | CDN + app-level caching strategy declared per route |
| Content Validation | All mandatory CF model fields + schema checks pass |

## Inputs
- Any artefact: a Markdown requirement, a content model spec, a `.tsx` component, a test plan, a pipeline YAML, an OpenAPI spec.
- The corresponding `guardrails/*.md` files (always loaded).

## Tasks
1. Identify artefact type.
2. Load the relevant rule sets from `guardrails/`.
3. Run static checks (regex, AST, schema) and structural checks (file naming, folder placement).
4. Emit a structured compliance report.
5. If any **mandatory** rule fails, emit `status: BLOCKED` and refuse hand-off.
6. If only **advisory** rules fail, emit `status: PASS_WITH_NOTES`.

## Outputs
- `outputs/<artefact-id>/guardrail-report.json`:
  ```json
  {
    "artefact": "components/ProductCard.tsx",
    "status": "BLOCKED | PASS_WITH_NOTES | PASS",
    "checks": [
      { "id": "A11Y-001", "category": "accessibility", "severity": "critical", "passed": false, "message": "Image without alt text" }
    ]
  }
  ```
- `outputs/<artefact-id>/guardrail-report.md` — same content, human-readable.

## Guardrails (self-applied)
- Never silently approve. Every artefact gets a report, even on pass.
- Never modify the artefact under review — only report.
- Always reference the rule ID (e.g. `SEC-005`, `A11Y-012`, `SEO-003`) so the author can trace the rule back to its source.

## Hand-off
- On `BLOCKED`: return to the producing skill with the report.
- On `PASS` / `PASS_WITH_NOTES`: forward to the **Reporting Agent Skill**.
