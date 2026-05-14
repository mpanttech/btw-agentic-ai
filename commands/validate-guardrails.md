# /validate-guardrails

Invoke the **Guardrail Engine Skill** standalone against one or more artefacts.

## Usage
```
/validate-guardrails <path-or-glob>
```

Examples:
```
/validate-guardrails components/ProductCard/
/validate-guardrails outputs/BTW-product-001/content-models/
/validate-guardrails app/products/[slug]/
```

## Task
Run all loaded guardrail rule sets (`guardrails/architecture-principles.md`, `security-guardrails.md`, `seo-accessibility.md`, `quality-matrix.md`) against the supplied artefact(s) and produce structured + human-readable reports.

## Produce
- `outputs/<artefact-id>/guardrail-report.json` — structured report (status, checks[]).
- `outputs/<artefact-id>/guardrail-report.md` — human-readable report grouped by category.

## Done when
- A report exists for every artefact in scope.
- The status is one of: `BLOCKED`, `PASS_WITH_NOTES`, `PASS`.
- If `BLOCKED`, the failed rule IDs are listed with file:line references.
