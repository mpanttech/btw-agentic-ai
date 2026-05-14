# CI/CD Pipeline

Reference pipeline for the BT Wholesale Next.js + AEMaaCS migration on GitLab (mirror to GitHub Actions if needed). Every stage maps to a Quality Matrix gate.

## Stages

```mermaid
flowchart LR
    A[install] --> B[lint] --> C[type-check] --> D[unit-test] --> E[build]
    E --> F[storybook-build] --> G[playwright-e2e] --> H[accessibility-scan]
    H --> I[security-scan] --> J[quality-report] --> K[container-build]
    K --> L[deploy-staging] --> M[smoke-tests] --> N[deployment-approval]
    N --> O[deploy-prod] --> P[post-deploy-verification]
```

## Stage detail

| Stage | Tooling | Pass criterion | Gate |
|---|---|---|---|
| `install` | `npm ci` | lockfile honoured | – |
| `lint` | `eslint`, `stylelint`, `gitleaks` | zero errors, zero secrets | critical |
| `type-check` | `tsc --noEmit` (strict) | zero errors | critical |
| `unit-test` | Vitest / Jest | coverage ≥ 80 % statements | critical |
| `build` | `next build` | success; bundle delta ≤ +5 kB / route gzipped | critical |
| `storybook-build` | Storybook | success; every component has a story | medium |
| `playwright-e2e` | Playwright (chromium, webkit, firefox) | all green; critical-journey coverage | critical |
| `accessibility-scan` | `@axe-core/playwright` on key pages | zero serious / critical | critical |
| `security-scan` | `osv-scanner`, `semgrep`, `gitleaks` | zero critical / high | critical |
| `quality-report` | `/generate-report programme` | `index.json` produced | critical |
| `container-build` | Docker → ECR, signed with Cosign | image pushed | critical |
| `image-scan` | Trivy / Grype | zero critical / high | critical |
| `deploy-staging` | Helm → EKS (staging) | rollout healthy | critical |
| `smoke-tests` | Playwright smoke project | green | critical |
| `deployment-approval` | manual + ARB sign-off | approved | critical |
| `deploy-prod` | Helm → EKS (prod), CloudFront invalidation | rollout healthy | critical |
| `post-deploy-verification` | synthetic Lighthouse, RUM check, log spike check | green | critical |

## Caching & secrets

- Cache `node_modules`, Next.js `.next/cache`, Playwright browsers between runs.
- Secrets injected from GitLab/GitHub OIDC → AWS Secrets Manager. **Never** materialised as masked variables in plain-text history.

## Artefacts

Each pipeline run uploads:
- `coverage/` (unit), `playwright-report/`, `axe-results.json`, `lighthouse-report.html`, `trivy.json`, `outputs/reports/<scope>/index.json`.

## Rollback

- Helm release rollback on prod failure.
- CloudFront cached responses bound to ETag + content hash; rollback safe at edge.

## Branch protection

- `main` branch: PR required, all critical gates green, two reviewer approvals (one architect).
- Signed commits required.
- Linear history.
