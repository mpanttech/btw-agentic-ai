---
name: aemaacs-content-modeler
description: Designs AEMaaCS Content Fragment Models, Experience Fragments, persisted GraphQL queries and migration mapping for BT Wholesale pages, products, campaigns and support content. Use whenever a requirement introduces or changes content structure.
---

# AEMaaCS Content Modeler Skill

## Purpose
Design AEMaaCS Content Fragment Models, Experience Fragments and persisted GraphQL access patterns for BT Wholesale content, and produce the legacy-to-target migration mapping.

## Responsibilities
- Analyse existing AEM AMS component, template and CF structure.
- Identify reusable headless content types and shared fragments.
- Define Content Fragment Models with field definitions and validation.
- Define **persisted GraphQL queries** (no ad-hoc queries from the browser).
- Map legacy content to the target models.
- Produce a migration and validation checklist.

## Inputs
- Existing AEM AMS templates and components (HTL, Sling models, dialogs, policies).
- Content inventory (URL, page type, locale, mandatory metadata).
- Page taxonomy / IA.
- SEO metadata catalogue (titles, descriptions, canonical, structured data).
- API consumption needs from the Next.js frontend.
- Authoring requirements (workflows, approval gates, translation).

## Tasks
1. Inventory legacy components and group by reuse potential.
2. Propose a CF Model per reusable type (Page, ProductLanding, ProductDetail, SupportTopic, FAQ, ContactCTA, Hero, Card, Testimonial, etc.).
3. For each model, declare: field name, type (text, rich text, number, boolean, date, reference, enum, fragment ref, asset ref), required, multiple, validation, default, help text.
4. Define **persisted GraphQL queries** per consuming Next.js route. Name pattern: `<journey>__<route>__<purpose>` (e.g. `product__landing__hero`).
5. Capture localisation strategy (per-fragment vs language-copy).
6. Capture preview/publishing strategy (Sites preview tier, sandbox tokens).
7. Map every legacy page/component to a target model + query. Mark unmapped items for redesign or retirement.
8. Produce a validation checklist (mandatory fields, schema integrity, link integrity, image alt text, SEO metadata).

## Outputs
- `outputs/<requirement-id>/content-models/<ModelName>.md` — model spec (purpose, fields table, validation, GraphQL example).
- `outputs/<requirement-id>/persisted-queries/<query-name>.graphql` — persisted query source.
- `outputs/<requirement-id>/migration-mapping.csv` — columns: `legacy_path`, `legacy_component`, `target_cf_model`, `target_query`, `target_route`, `status`, `notes`.
- `outputs/<requirement-id>/migration-checklist.md`.

## Guardrails
- **Avoid over-fragmentation** — if a sub-fragment has no reuse beyond one parent, inline it.
- **Keep authoring simple** — group fields into tabs; keep mandatory fields above the fold; provide help text on every non-obvious field.
- **Maintain SEO fields** on every page-level model: `seoTitle`, `seoDescription`, `canonicalUrl`, `ogImage`, `structuredData` (JSON-LD).
- **Support preview and publishing workflows** — never produce a model that only works in publish tier.
- **Ensure Next.js compatibility** — every field consumed by the frontend has a stable type and persisted query.

## Validation Rules
- Every CF Model has a `seoMetadata` reference if the model represents a page.
- Every persisted query has a typed response — generated TypeScript types saved alongside.
- Migration mapping has no rows in `status: unknown`.

## Hand-off
- Pass models + persisted queries to the **Next.js Developer Skill**.
- Pass migration mapping to the **Reporting Agent Skill**.
- Submit the entire bundle to the **Guardrail Engine Skill** for validation.
