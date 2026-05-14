---
description: Run the Guardrail Engine standalone against one or more artefacts (file, folder or glob).
argument-hint: <path-or-glob>
---

You are executing the **`/validate-guardrails`** command.

## Argument
`$ARGUMENTS` — path, folder or glob (e.g. `components/ProductCard/`, `outputs/BTW-news-001/`, `app/products/[slug]/`).

## Step 1 — Load guardrails
- `skills/guardrail-engine/SKILL.md`
- `guardrails/architecture-principles.md`
- `guardrails/security-guardrails.md`
- `guardrails/seo-accessibility.md`
- `guardrails/quality-matrix.md`

## Step 2 — Enumerate artefacts
- If `$ARGUMENTS` is a file → 1 artefact.
- If a folder → enumerate every file inside.
- If a glob → expand it.
- For each artefact, identify type by extension / folder convention (requirement, content-model, component, route, test, pipeline-config).

## Step 3 — Apply guardrails per artefact
For each, run the relevant rule subset and produce:
- `outputs/<artefact-id>/guardrail-report.json`
- `outputs/<artefact-id>/guardrail-report.md`

Where `<artefact-id>` is derived from the artefact path (e.g. `components/ProductCard` → `ProductCard`; `outputs/BTW-news-001` → `BTW-news-001-revalidate`).

## Step 4 — Aggregate
Produce a `outputs/_validation/<timestamp>/summary.md` listing every artefact, its status (`BLOCKED` / `PASS_WITH_NOTES` / `PASS`), and the count of failed rules by severity.

## Step 5 — Report back
Print the aggregate result to the user. If anything is `BLOCKED`, list the failed rule IDs with file:line references and stop.

## Constraints
- Never silently approve. Every artefact gets a report.
- Never modify the artefact under review.
- Always reference rule IDs (`ARCH-*`, `SEC-*`, `SEO-*`, `A11Y-*`, `QUAL-*`).
