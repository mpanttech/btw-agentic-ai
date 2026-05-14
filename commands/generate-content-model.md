# /generate-content-model

Invoke the **AEMaaCS Content Modeler Skill** then the **Guardrail Engine Skill**.

## Usage
```
/generate-content-model <requirement-id>
```

## Task
For the supplied requirement, design the AEMaaCS Content Fragment Models, persisted GraphQL queries and the legacy-to-target migration mapping that satisfy it.

## Mandatory inputs
- `outputs/<requirement-id>/requirements.md` (from `/analyse-requirements`).
- Existing AEM AMS templates / components / CFs (if available in `legacy/`).

## Produce
- CF Model specs (one Markdown file per model) using `templates/aem-content-fragment-model.md`.
- Persisted GraphQL queries (named `<journey>__<route>__<purpose>`).
- TypeScript types generated from each persisted query response.
- Migration mapping CSV (legacy path → target model + query + route).
- Migration checklist (validation, link integrity, SEO, locale parity).

## Mandatory Checks
- Every page-level model carries `seoMetadata` (title, description, canonical, OG image, structured data).
- No model has > 25 top-level fields. If you need more, decompose with reference fields.
- Every persisted query exposes a typed TypeScript response.
- Every legacy URL is mapped or explicitly marked for retirement / redirect.

## Outputs
- `outputs/<requirement-id>/content-models/*.md`
- `outputs/<requirement-id>/persisted-queries/*.graphql`
- `outputs/<requirement-id>/persisted-queries/*.types.ts`
- `outputs/<requirement-id>/migration-mapping.csv`
- `outputs/<requirement-id>/migration-checklist.md`
- `outputs/<requirement-id>/guardrail-report.json`

## Done when
- Guardrail Engine returns `PASS` or `PASS_WITH_NOTES`.
- The Next.js Developer Skill can consume the persisted queries without modification.
