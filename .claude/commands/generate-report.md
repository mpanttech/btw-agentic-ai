---
description: Aggregate every artefact in scope into delivery reports (executive, ARB, quality scorecard, migration dashboard, risk log).
argument-hint: <scope> [--audience executive|arb|delivery|all]
---

You are executing the **`/generate-report`** command.

## Arguments
`$ARGUMENTS` — first token is `<scope>` (a requirement-id, journey name, or `programme`). Optional `--audience` flag.

## Step 1 — Load skill + templates
- `skills/reporting-agent/SKILL.md`
- `templates/report.md`
- `guardrails/quality-matrix.md` (for KPI definitions)

## Step 2 — Aggregate inputs
For the given scope, gather every artefact under `outputs/`:
- `requirements.md`, `traceability.csv`, `user-stories.md`
- `content-models/*`, `migration-mapping.csv`
- `tokens-used.json`, `contrast-report.md`
- `coverage-summary.json`, `quality-dashboard.md`
- All `guardrail-report.json` files

Also gather, if present:
- CI Lighthouse / axe / Playwright artefacts (paths declared in `workflows/ci-cd-pipeline.md`).

## Step 3 — Compute KPIs
For each row in `guardrails/quality-matrix.md`, compute the current value from source artefacts. Cite the source file for every number.

## Step 4 — Render reports
Render the appropriate audience set:
- `executive-summary.md` (1 page, traffic-light)
- `arb-report.md` (architecture decisions + sign-off log)
- `quality-scorecard.md` (every gate)
- `migration-dashboard.md` (burn-down + parity table)
- `risk-and-issue-log.md` (open defects + risks)
- `index.json` (machine-readable)

Write to `outputs/reports/<scope>/`.

Stamp every report with: generator version, source artefact IDs, generation timestamp, source git SHA (use `git rev-parse HEAD`).

## Step 5 — Report back
Print the index.json status block to the user and list each generated report path.

## Constraints
- Never include unredacted PII, customer IDs, secrets, or internal IPs.
- Always cite source artefact paths — no unsourced numbers.
- Never report aggregate `green` if any underlying mandatory gate is red.
- Aggregates must reconcile: sum of slice numbers == journey number.
