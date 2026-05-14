# Security Guardrails

| ID | Rule | Severity |
|---|---|---|
| **SEC-001** | **No secrets in source.** Pre-commit scanner runs `gitleaks` / `trufflehog`. CI fails on detect. | critical |
| **SEC-002** | **All secrets** loaded from AWS Secrets Manager / Parameter Store at runtime. Never read from a static config file. | critical |
| **SEC-003** | **CSP** — strict Content-Security-Policy header on every response. `default-src 'self'`, allow-list of domains, no `'unsafe-inline'` in scripts. | critical |
| **SEC-004** | **HSTS**, `X-Frame-Options: DENY` (or CSP `frame-ancestors`), `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` minimal. | critical |
| **SEC-005** | **All external API calls** include auth (OAuth2 client-credentials or mTLS), timeout, and retry-with-jitter. | critical |
| **SEC-006** | **Authentication**: SAF (customer) and Entra ID (employee) via OIDC only. Tokens stored in `httpOnly`, `Secure`, `SameSite=Lax` cookies. | critical |
| **SEC-007** | **Authorisation** checks happen on the server (route handler / middleware). Never trust client-side gates. | critical |
| **SEC-008** | **Input validation** on every route handler with Zod or a schema validator. Reject and log on schema fail. | critical |
| **SEC-009** | **Output encoding** — React JSX escapes by default; never use `dangerouslySetInnerHTML` with user/CMS content unless DOMPurify-sanitised first. | critical |
| **SEC-010** | **Dependency vulnerabilities** — `npm audit` / `osv-scanner` in CI. Zero `critical` / `high` allowed. | critical |
| **SEC-011** | **Container image scanning** — Trivy / Grype in CI. Zero `critical` / `high` allowed. | critical |
| **SEC-012** | **WAF** in front of CloudFront with managed rule sets (OWASP Top 10) plus rate-limit per IP. | high |
| **SEC-013** | **Logging** — never log credentials, tokens, full PAN, or full PII. Use field-level redaction. | critical |
| **SEC-014** | **Webhook receivers** verify signatures; reject on mismatch; log every attempt. | critical |
| **SEC-015** | **Software supply chain** — pinned versions in lockfile, `npm ci` in CI, signed commits and tagged releases. | high |
| **SEC-016** | **CORS** — explicit allow-list per route handler. Default deny. | high |
| **SEC-017** | **Rate-limit** all public route handlers (token bucket via API Gateway or in-app middleware). | high |
| **SEC-018** | **PII handling** — every form that captures PII must declare its lawful basis, retention, and destination in `docs/privacy-register.md`. | critical |
| **SEC-019** | **No browser exposure of internal hostnames, internal IPs, or build artefacts** beyond the public bundle. | high |
| **SEC-020** | **TLS 1.2+** end-to-end. Internal pod-to-pod uses service mesh mTLS or equivalent. | critical |
