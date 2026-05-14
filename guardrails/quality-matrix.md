# Quality Matrix

The Guardrail Engine checks every artefact against this matrix and reports per-row status.

| Area | Target | Source / Measurement | Severity |
|---|---|---|---|
| Lighthouse Performance | **≥ 90** (p75 mobile) | Lighthouse CI on every PR + on prod canary | critical |
| Lighthouse SEO | **≥ 95** | Lighthouse CI | critical |
| Accessibility | **WCAG 2.2 AA**, zero `serious`/`critical` | `@axe-core/playwright` + `vitest-axe` | critical |
| Core Web Vitals | LCP ≤ **2.5 s**, INP ≤ **200 ms**, CLS ≤ **0.1** | RUM + Lighthouse | critical |
| TypeScript | **Strict mode**, zero errors | `tsc --noEmit` in CI | critical |
| Lint | Zero ESLint errors; warnings allowed only with `// eslint-disable-next-line` + justification | `eslint` | critical |
| Unit Test Coverage | **≥ 80 %** statements (excluding generated types) | Vitest / Jest coverage report | critical |
| Integration Test | All `lib/clients/` exercised against mock server | Vitest + MSW or Pact | high |
| E2E Coverage | All **critical journeys** covered | Playwright | critical |
| Visual Regression | Zero unreviewed diffs on top-level templates | Playwright screenshots | high |
| Security — Dependencies | Zero `critical`/`high` CVEs | `npm audit`, `osv-scanner` | critical |
| Security — Containers | Zero `critical`/`high` CVEs | Trivy / Grype | critical |
| Security — Static | Zero `critical` findings | `semgrep` rule set | critical |
| Secret Scanning | Zero findings | `gitleaks` pre-commit + CI | critical |
| API Latency | P95 within target declared per service in the requirement | Synthetic + RUM | high |
| Caching strategy declared | Every fetch declares `revalidate` / `cache` / `tags` | AST check | critical |
| Content Validation | Mandatory CF fields populated; schema valid | AEM publish-time validator | critical |
| Bundle size | Per-route delta ≤ +5 kB gzipped vs main (else justify) | `next build` analyser | medium |
| Storybook coverage | Every component has a story with default + interactive states | `storybook build` + audit | medium |
| Observability | Structured logs + traces present in route handlers and clients | Grep/AST check | high |
| Documentation | Every component carries a `README.md` or JSDoc with purpose, props, examples | Doc-coverage check | medium |

## Pass / Fail rule

A workflow only passes when **all `critical` gates pass**. `high` gates failing → `PASS_WITH_NOTES`. `medium` gates failing → noted but non-blocking.
