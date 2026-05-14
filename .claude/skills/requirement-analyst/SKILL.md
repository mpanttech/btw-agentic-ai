---
name: requirement-analyst
description: Analyses BT Wholesale portal requirements, BRDs, user journeys, current AEM AMS structure, integrations and migration scope; produces traceability matrices and target-state mappings. Use when starting a new feature, intake of a BRD, or evaluating a migration slice.
---

# Requirement Analyst Skill

## Purpose
Analyse BT Wholesale portal requirements for the migration from AEM AMS to AEMaaCS headless architecture with a Next.js frontend on AWS. Produce structured, machine-readable requirement artefacts that downstream skills can consume.

## Responsibilities
- Analyse existing btwholesale.com business and technical requirements.
- Map AEM AMS components, templates and content structures to target headless content models.
- Identify integrations including **SAF**, **Solr**, internal/partner APIs and **Adobe services** (Target, Analytics, Campaign, Audience Manager).
- Define user stories and Gherkin acceptance criteria.
- Produce traceability matrices linking requirements → content models → components → tests.

## Inputs
- AEM AMS codebase (HTL, Sling models, CFs, templates, policies).
- Existing content inventory (URLs, page types, content fragments, assets).
- Business capability documents / BRDs / user-journey diagrams.
- API contracts and integration documents (OpenAPI, SAF, Apigee specs).
- Analytics data (top journeys, conversion paths, SEO landing pages).

## Tasks
1. Parse the supplied requirement artefact(s) and extract atomic functional and non-functional requirements.
2. Classify each requirement: **content**, **UX**, **integration**, **performance**, **security**, **SEO**, **accessibility**, **observability**.
3. Identify legacy AEM components or templates that satisfy each requirement today.
4. Propose the target AEMaaCS content type (Content Fragment Model, Experience Fragment, persisted GraphQL query).
5. Propose the target Next.js component(s) and route(s) (App Router segment, server vs client, caching strategy).
6. Capture integration dependencies (SAF, Solr, APIs, Adobe services) and the data contract for each.
7. Flag risks, assumptions and open questions for human review.
8. Emit a Requirement Traceability Matrix row per requirement.

## Outputs
- `outputs/<requirement-id>/requirements.md` — requirement summary, functional & non-functional lists, assumptions, risks, integration impacts, AEMaaCS implications, Next.js implications, AWS/API implications.
- `outputs/<requirement-id>/traceability.csv` — one row per atomic requirement (columns: `req_id`, `description`, `type`, `legacy_component`, `target_cf_model`, `target_route`, `target_component`, `integrations`, `acceptance_criteria_ref`, `status`).
- `outputs/<requirement-id>/user-stories.md` — Gherkin-style stories with acceptance criteria.

## Guardrails
- Maintain SEO parity — every legacy URL must have a target route mapping or an approved redirect.
- Preserve content governance — author workflows, approval gates and locales must not regress.
- Ensure accessibility compliance is captured as an explicit acceptance criterion on every UI requirement.
- Avoid vendor lock-in — flag any requirement that depends on a proprietary Adobe feature not in the AEMaaCS contract.
- Never invent integration contracts — if no source spec is available, raise an open question instead.

## Validation Rules
- Every output requirement has a unique `req_id` of the form `BTW-<journey>-<###>`.
- Every requirement carries at least one acceptance criterion.
- Every UI requirement carries an a11y criterion and an SEO criterion.
- Every integration requirement carries a target gateway (API Gateway, Apigee, or internal).
- Traceability CSV is well-formed (no missing required columns) and validates against `templates/traceability-schema.md`.

## Hand-off
Pass the produced `requirements.md` + `traceability.csv` to:
- **AEMaaCS Content Modeler Skill** for content model design.
- **Guardrail Engine Skill** for guardrail mapping.
- **Reporting Agent Skill** for executive summary aggregation.
