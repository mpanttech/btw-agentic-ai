# Template — Report

> Render variant: executive / arb / quality / migration / risk. Each variant uses a subset of these sections.

---

# `<Scope>` — `<Variant>` Report

| | |
|---|---|
| **Scope** | requirement-id / journey / programme |
| **Audience** | Executive / ARB / Delivery |
| **As of** | `YYYY-MM-DDThh:mm:ssZ` |
| **Generator** | reporting-agent v1.0 |
| **Source git SHA** | `<sha>` |
| **Source artefacts** | list of file paths consumed |

---

## 1. Status (traffic light)

| Area | Status | Notes |
|---|---|---|
| Delivery | 🟢 / 🟡 / 🔴 | … |
| Quality gates | 🟢 / 🟡 / 🔴 | … |
| Security | 🟢 / 🟡 / 🔴 | … |
| Accessibility | 🟢 / 🟡 / 🔴 | … |
| SEO | 🟢 / 🟡 / 🔴 | … |
| Performance | 🟢 / 🟡 / 🔴 | … |

---

## 2. KPIs

| KPI | Target | Current | Delta vs last run | Source |
|---|---|---|---|---|
| Lighthouse Perf (p75 mobile) | ≥ 90 | … | … | CI artefact |
| Lighthouse SEO | ≥ 95 | … | … | CI artefact |
| axe (serious/critical) | 0 | … | … | CI artefact |
| Unit test coverage | ≥ 80 % | … | … | coverage.json |
| Critical-journey E2E pass rate | 100 % | … | … | Playwright report |
| Pages migrated | … | … | … | migration-mapping.csv |
| Components reused | … | … | … | component inventory |

---

## 3. Migration dashboard

- **Total legacy URLs:** `<n>`
- **Mapped:** `<n>` (`<pct>` %)
- **Migrated:** `<n>` (`<pct>` %)
- **Verified:** `<n>` (`<pct>` %)
- **Redirected / retired:** `<n>`

Burn-down chart placeholder (rendered by external dashboard).

---

## 4. Architecture decisions (ARB)

| ADR ID | Title | Status | Date | Decision summary |
|---|---|---|---|---|
| ADR-001 | Headless content model boundary | accepted | … | … |
| ADR-002 | Cache-tag invalidation strategy | accepted | … | … |

---

## 5. Open risks

| ID | Description | Likelihood | Impact | Owner | Mitigation | ETA |
|---|---|---|---|---|---|---|

## 6. Open defects

| ID | Severity | Title | Owner | ETA |
|---|---|---|---|---|

---

## 7. Top wins

- Bullet list of wins since last run.

## 8. Next milestones

- Bullet list with dates.

---

## 9. Appendix — source artefact list

- `outputs/<requirement-id>/requirements.md`
- `outputs/<requirement-id>/traceability.csv`
- `outputs/<component-id>/guardrail-report.json`
- `outputs/<artefact-id>/quality-dashboard.md`
