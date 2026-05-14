---
name: reporting-agent
description: Aggregates outputs from all other skills into delivery reports — traceability matrices, quality scorecards, ARB summaries, executive briefs and operational dashboards. Use at the end of every workflow and on demand for cross-feature roll-ups.
---

# Reporting & Governance Skill

## Purpose
Generate architecture, quality and migration governance reporting that gives delivery, ARB and executives a single source of truth.

## Responsibilities
- Generate migration status dashboards (per journey, per slice).
- Produce quality scorecards (gate-by-gate, with trend).
- Generate executive summaries (one-pager).
- Track delivery KPIs (velocity, defect density, accessibility score, SEO score).

## Metrics
- **Migration progress** — % of legacy pages mapped + migrated + verified.
- **Component parity** — % of legacy components replaced by reusable headless components.
- **Performance benchmarks** — Lighthouse, Core Web Vitals (p75 mobile).
- **Defect density** — defects per 1,000 LoC, per journey, per severity.
- **A11y score** — axe violations per page (target 0 serious/critical).
- **SEO parity** — title/description/canonical match-rate vs legacy, structured-data coverage.

## Inputs
- `outputs/<requirement-id>/requirements.md` + `traceability.csv` (from Requirement Analyst).
- `outputs/<requirement-id>/content-models/*` + `migration-mapping.csv` (from Content Modeler).
- `outputs/<component-id>/tokens-used.json` (from Design Token Integrator).
- `outputs/<artefact-id>/guardrail-report.json` (from Guardrail Engine).
- `outputs/<artefact-id>/coverage-summary.json` + `quality-dashboard.md` (from Tester Agent).
- CI build artefacts (Lighthouse, axe, Playwright HTML reports).

## Tasks
1. Aggregate inputs across the relevant scope (single requirement, slice, journey, programme).
2. Compute KPI roll-ups and deltas vs previous run.
3. Render reports from `templates/report.md` for each audience:
   - **Executive summary** — one page, traffic-light status, top risks, top wins.
   - **ARB report** — architecture decisions, deviations, sign-off log.
   - **Quality scorecard** — every gate from the quality matrix with current values.
   - **Migration dashboard** — burn-down + parity table.
   - **Defect & risk log** — open defects, owners, ETA; open risks, mitigation.
4. Stamp every report with: generator version, source artefact IDs, generation timestamp.

## Outputs
- `outputs/reports/<scope>/executive-summary.md`
- `outputs/reports/<scope>/arb-report.md`
- `outputs/reports/<scope>/quality-scorecard.md`
- `outputs/reports/<scope>/migration-dashboard.md`
- `outputs/reports/<scope>/risk-and-issue-log.md`
- `outputs/reports/<scope>/index.json` — machine-readable summary for dashboards.

## Guardrails
- Never include unredacted PII, customer IDs, secrets or internal IPs in any report.
- Always cite source artefact IDs — no unsourced numbers.
- Always include "as of" timestamp and source git commit SHA.
- Never report aggregate "green" if any underlying mandatory gate is red.

## Validation Rules
- Every report references at least one `req_id` from the traceability matrix.
- Every KPI has a defined source artefact and computation method.
- Roll-ups reconcile: the sum of slice numbers equals the journey number.

## Hand-off
- Reports are the terminal artefact of the workflow.
- The "Human Review / ARB / Delivery Approval" step consumes these reports directly.
