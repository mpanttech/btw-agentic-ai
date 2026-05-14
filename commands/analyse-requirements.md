# /analyse-requirements

Invoke the **Requirement Analyst Skill** then the **Guardrail Engine Skill**.

## Usage
```
/analyse-requirements <path-to-requirement-doc-or-issue-id>
```

## Task
Analyse the supplied requirement, BRD, JIRA ticket or user-journey document for the BT Wholesale AEM AMS → AEMaaCS headless + Next.js on AWS migration.

## Produce
1. **Requirement summary** — what is being asked, why, who, when.
2. **Functional requirements** — atomic, testable.
3. **Non-functional requirements** — performance, accessibility, SEO, security, observability.
4. **Assumptions** — what was not stated but needed.
5. **Risks** — technical, delivery, content, integration.
6. **Integration impacts** — SAF, Solr / future search, internal APIs, Apigee, Adobe Target / Analytics / Campaign / Audience Manager.
7. **AEMaaCS content modelling implications** — proposed CF Models, persisted queries, authoring impact.
8. **Next.js frontend implications** — routes, server vs client, caching, components affected.
9. **AWS / API implications** — gateways, EKS services, CloudFront cache policy.
10. **Traceability table** (CSV) — one row per atomic requirement.

## Outputs
- `outputs/<requirement-id>/requirements.md`
- `outputs/<requirement-id>/traceability.csv`
- `outputs/<requirement-id>/user-stories.md`
- `outputs/<requirement-id>/guardrail-report.json` (from Guardrail Engine)

## Done when
- Guardrail Engine returns `PASS` or `PASS_WITH_NOTES` on the analysis artefact.
- Every atomic requirement has a `req_id`, an acceptance criterion, and a target content/component mapping.
