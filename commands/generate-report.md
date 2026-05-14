# /generate-report

Invoke the **Reporting Agent Skill**.

## Usage
```
/generate-report <scope> [--audience executive|arb|delivery|all]
```

`<scope>` may be a `<requirement-id>`, a journey name, or `programme` for the whole BT Wholesale migration.

## Task
Aggregate every artefact in scope and produce the agreed report set for the supplied audience(s).

## Produce
- `outputs/reports/<scope>/executive-summary.md` — 1-page, traffic-light, top risks, top wins.
- `outputs/reports/<scope>/arb-report.md` — architecture decisions, deviations, sign-off log.
- `outputs/reports/<scope>/quality-scorecard.md` — every gate from `guardrails/quality-matrix.md` with current values + trend.
- `outputs/reports/<scope>/migration-dashboard.md` — burn-down, parity table.
- `outputs/reports/<scope>/risk-and-issue-log.md` — open defects + risks with owners + ETA.
- `outputs/reports/<scope>/index.json` — machine-readable for downstream dashboards.

## Mandatory checks
- Every KPI cites at least one source artefact (file path).
- Aggregate status is never `green` if any underlying mandatory gate is `red`.
- "As of" timestamp + git SHA stamped on every report.

## Done when
- All requested audience reports exist.
- `index.json` parses and validates.
