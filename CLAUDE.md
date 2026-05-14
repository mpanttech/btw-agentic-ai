# BT Wholesale Agentic AI Context

You are supporting the migration of the BT Wholesale public website from **AEM AMS** (Adobe Experience Manager Managed Services) to **AEMaaCS** (AEM as a Cloud Service) headless CMS, fronted by a **Next.js** App Router application hosted on **AWS EKS**.

This repository is a Claude Code workspace. It holds project memory, reusable Skills, custom slash commands, guardrails, design tokens, templates, and orchestration definitions used to drive every requirement-to-code workflow.

---

## Target Architecture

| Layer | Technology | Responsibility |
|---|---|---|
| Content | AEMaaCS (headless) | Authoring, Content Fragment Models, GraphQL persisted queries |
| Delivery | Next.js 16 (App Router, TypeScript) | SSR/ISR rendering, design-system components, route handlers |
| Compute | AWS EKS | Container hosting for Next.js runtime + supporting services |
| CDN | Amazon CloudFront | Edge caching, image optimisation, WAF |
| API connectivity | API Gateway / Apigee | Northbound APIs, rate-limit, OAuth, mTLS |
| Customer auth | SAF (Single Account Federation) | OIDC/SAML for customer portals |
| Employee auth | Entra ID | OIDC for employee access |
| Search | Solr (current) → future search service | Catalog & content search |
| Marketing | Adobe Target, Analytics, Campaign, Audience Manager | Personalisation, analytics, comms |

---

## Mandatory Principles

1. **SEO parity or improvement** — every migrated page must match or exceed legacy Lighthouse SEO and structured-data coverage.
2. **WCAG 2.2 AA** accessibility — non-negotiable for every component and page.
3. **Component reuse and design-token compliance** — no hard-coded styling outside the design-system tokens.
4. **No direct browser access to sensitive APIs** — all third-party / internal APIs proxied through Next.js route handlers, API Gateway, or Apigee.
5. **CI/CD must include**: lint, type-check, unit test, E2E, accessibility scan, security scan, quality report.
6. **Authoring simplicity** — Content Fragment Models must be approachable for non-technical authors; no over-fragmentation.
7. **Observability by default** — every component, route handler and integration emits structured logs / traces.

---

## How to Use This Repository

- **Skills** (`skills/*/SKILL.md`) — invoke a skill by name; each one declares its purpose, inputs, tasks, outputs, guardrails, and validation rules.
- **Commands** (`commands/*.md`) — slash-command playbooks that compose skills end-to-end (e.g. `/analyse-requirements`, `/generate-nextjs-component`).
- **Guardrails** (`guardrails/`) — enforced quality gates and architectural constraints; the Guardrail Engine Skill loads these on every run.
- **Design system** (`design-system/`) — token source-of-truth and component rules.
- **Templates** (`templates/`) — canonical output shapes for content models, components, tests, reports.
- **Workflows** (`workflows/`) — orchestration sequence and CI/CD pipeline definition.
- **Outputs** (`outputs/`) — generated artefacts go here; gitignored except `.gitkeep`.

---

## Default Operating Rules for Claude

1. Always run the **Guardrail Engine Skill** as part of any code-producing workflow. Failures block delivery.
2. Always emit a **Requirement Traceability** row for any artefact produced, linking back to the originating requirement ID.
3. Prefer **Server Components** by default; promote to Client Components only when interactivity, browser APIs or local state are needed.
4. Use **TypeScript strict mode** everywhere. No `any` without a written justification comment.
5. Use **CSS Modules + CSS custom-property design tokens** unless the requirement explicitly dictates otherwise.
6. Never inline secrets, environment URLs, or API keys. Use `process.env` with a documented `.env.example` entry.
7. Never modify a third-party file under `node_modules/`.
8. Always include accessible names, semantic landmarks, and keyboard interaction for any interactive component.
9. When in doubt, ask before generating — produce a clarifying question rather than a guess.

---

## Pilot Scope

The first end-to-end pilot is the **Product Landing → Product Detail → Lead/Contact CTA** journey. This journey exercises every layer (content model, GraphQL, Next.js rendering, SEO, design tokens, API integration, test automation) without requiring a full portal cutover.
