---
description: Analyse a BT Wholesale requirement, BRD or user-journey doc and produce requirements.md, traceability.csv, user-stories.md, plus a guardrail report.
argument-hint: <path-to-requirement-doc | requirement-id>
---

You are executing the **`/analyse-requirements`** command defined in `commands/analyse-requirements.md`.

## Argument
`$ARGUMENTS`

## Step 1 — Load skills
Read these files into context before doing anything else:
- `skills/requirement-analyst/SKILL.md`
- `skills/guardrail-engine/SKILL.md`
- `guardrails/architecture-principles.md`
- `guardrails/security-guardrails.md`
- `guardrails/seo-accessibility.md`
- `guardrails/quality-matrix.md`
- `templates/report.md` (for output shape)

## Step 2 — Resolve input
- If `$ARGUMENTS` is a file path that exists, read it.
- Otherwise treat it as an existing requirement-id and look under `outputs/<id>/` for an existing brief.
- Derive `<requirement-id>` as `BTW-<journey>-<###>` where `<journey>` is the most relevant journey slug from the requirement (news, product, support, etc.). Use `001` unless an existing folder already uses it.

## Step 3 — Apply the Requirement Analyst Skill
Produce, under `outputs/<requirement-id>/`:
1. `requirements.md` — summary, atomic functional + non-functional requirements, assumptions, risks, integration impacts, AEMaaCS implications, Next.js implications, AWS/API implications, open questions, hand-off.
2. `traceability.csv` — one row per atomic requirement (columns: req_id, description, type, legacy_component, target_cf_model, target_route, target_component, integrations, acceptance_criteria_ref, status).
3. `user-stories.md` — Gherkin-style stories with acceptance criteria, one criterion per requirement at minimum.

## Step 4 — Apply the Guardrail Engine Skill
Validate the produced artefact against the loaded guardrails. Emit:
- `outputs/<requirement-id>/guardrail-report.json` — structured (status, checks[], summary, hand_off).
- `outputs/<requirement-id>/guardrail-report.md` — human-readable.

## Step 5 — Report back
Print a short summary to the user: requirement-id, count of atomic requirements, guardrail status, list of advisory notes (if any), and the recommended next command.

## Constraints
- Use TodoWrite to track the 5 steps as you go.
- Never invent integration contracts. If a source spec is missing, raise an open question instead.
- Every atomic requirement carries a unique `req_id` and ≥ 1 acceptance criterion.
- Every UI requirement carries an a11y criterion AND an SEO criterion.
