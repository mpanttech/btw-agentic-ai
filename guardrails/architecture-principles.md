# Architecture Principles — Guardrails

These principles are mandatory unless explicitly waived by ARB. Every rule has an `id` referenced by the Guardrail Engine in its report.

| ID | Rule | Severity |
|---|---|---|
| **ARCH-001** | All content is sourced from AEMaaCS via **persisted GraphQL queries**. No ad-hoc queries from the browser. | critical |
| **ARCH-002** | Next.js renders with **Server Components by default**. Promote to Client only with documented justification. | critical |
| **ARCH-003** | All non-public APIs proxy via a **managed gateway** (API Gateway or Apigee). No browser-to-internal-API calls. | critical |
| **ARCH-004** | Frontend runtime is **containerised on AWS EKS** behind CloudFront. Stateless pods. | critical |
| **ARCH-005** | Every fetch declares explicit cache behaviour (`revalidate`, `cache`, `tags`). Defaulting silently is forbidden. | critical |
| **ARCH-006** | **Cache invalidation by tag**. AEM publish events trigger `revalidateTag` via a signed webhook to an internal route handler. | high |
| **ARCH-007** | Components live under `components/` and are reused across routes. No duplicated component logic. | high |
| **ARCH-008** | Route segment files (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`) are present for every public route. | high |
| **ARCH-009** | Observability — every route handler and external client emits structured logs (`{ level, event, requestId, journey, durationMs }`) and propagates `traceparent`. | high |
| **ARCH-010** | No frontend writes to AEMaaCS. AEM is read-only from the browser/runtime perspective. | critical |
| **ARCH-011** | Customer auth via **SAF** (OIDC/SAML); employee auth via **Entra ID** (OIDC). No bespoke credential storage. | critical |
| **ARCH-012** | No direct database access from the Next.js app. All persistence behind a typed service. | critical |
| **ARCH-013** | Image assets served from AEMaaCS Dynamic Media or via Next.js `<Image>` with CloudFront cache key normalisation. | high |
| **ARCH-014** | Feature flags via an approved flagging service; never read from raw env vars in components. | medium |
| **ARCH-015** | All inter-service calls have a per-service **timeout**, **retry policy** and **circuit breaker** documented in `lib/clients/`. | high |
| **ARCH-016** | No vendor-specific feature used unless the equivalent is contractually committed in the AEMaaCS SLA. | high |
| **ARCH-017** | Configuration via environment with a documented `.env.example`. No secrets in source, no env URL fall-backs. | critical |
| **ARCH-018** | Code lives in a monorepo workspace using PNPM/NPM workspaces; shared packages exported as named modules. | medium |
