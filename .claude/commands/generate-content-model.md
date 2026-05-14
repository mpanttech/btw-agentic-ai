---
description: Generate AEMaaCS Content Fragment Models, persisted GraphQL queries and migration mapping for a previously-analysed requirement.
argument-hint: <requirement-id>
---

You are executing the **`/generate-content-model`** command defined in `commands/generate-content-model.md`.

## Argument
`$ARGUMENTS` (the requirement-id, e.g. `BTW-news-001`)

## Step 1 — Load skills + prior artefact
- `skills/aemaacs-content-modeler/SKILL.md`
- `skills/guardrail-engine/SKILL.md`
- `templates/aem-content-fragment-model.md`
- `guardrails/*.md`
- `outputs/$ARGUMENTS/requirements.md` — required. If missing, instruct the user to run `/analyse-requirements` first and stop.
- `outputs/$ARGUMENTS/traceability.csv`

## Step 2 — Apply the AEMaaCS Content Modeler Skill
Produce, under `outputs/$ARGUMENTS/`:
- `content-models/<ModelName>.md` — one per CF Model (using `templates/aem-content-fragment-model.md`).
- `persisted-queries/<query-name>.graphql` — per consuming route. Name pattern `<journey>__<route>__<purpose>`.
- `persisted-queries/<query-name>.types.ts` — TypeScript types derived from the response shape.
- `migration-mapping.csv` — columns `legacy_path, legacy_component, target_cf_model, target_query, target_route, status, notes`.
- `migration-checklist.md`.

## Step 3 — Apply the Guardrail Engine Skill
Validate the produced bundle. Re-emit `outputs/$ARGUMENTS/guardrail-report.json` and `guardrail-report.md` (append the new findings to the existing reports, do not overwrite the previous analysis findings; mark each finding with its stage).

## Step 4 — Report back
Print a short summary: models created, persisted queries created, unresolved open questions answered vs still open, guardrail status, recommended next command.

## Constraints
- **No over-fragmentation.** If a sub-fragment has no reuse beyond one parent, inline it.
- Every page-level model carries `seoMetadata` (title, description, canonical, OG image, structured data).
- ≤ 25 top-level fields per CF Model. Use reference fields to decompose.
- Every persisted query has a typed TypeScript response.
- Migration mapping has zero rows in `status: unknown` at the end.
