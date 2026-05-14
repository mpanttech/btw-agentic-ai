# Orchestration Workflow

The end-to-end flow that ties Skills together for every requirement.

## Sequence

```mermaid
flowchart TD
    A[Requirement Intake] --> B[Requirement Analyst Skill]
    B --> C[Guardrail Engine Skill]
    C -->|BLOCKED| B
    C -->|PASS| D[AEMaaCS Content Modeler Skill]
    D --> E[Guardrail Engine Skill]
    E -->|BLOCKED| D
    E -->|PASS| F[Design Token Integrator Skill]
    F --> G[Next.js Developer Skill]
    G --> H[Tester Agent Skill]
    H --> I[Guardrail Engine Skill]
    I -->|BLOCKED| G
    I -->|PASS| J[Reporting Agent Skill]
    J --> K[Human Review / ARB / Delivery Approval]
    K -->|Approved| L[CI/CD pipeline]
    K -->|Rejected| B
```

## Stage contracts

| Stage | Input | Output | Skill |
|---|---|---|---|
| Intake | BRD / JIRA / user-journey doc | normalised brief | n/a |
| Requirements | brief | `requirements.md`, `traceability.csv`, `user-stories.md` | Requirement Analyst |
| Content modelling | requirements | CF models, persisted queries, migration mapping | AEMaaCS Content Modeler |
| Design tokens | component brief + tokens | token-only stylesheet + `tokens-used.json` | Design Token Integrator |
| Frontend | persisted queries + design | route + components + clients | Next.js Developer |
| Test | component + route + AC | unit + integration + e2e + a11y + seo + perf tests | Tester Agent |
| Guardrails | every preceding artefact | `guardrail-report.{json,md}` | Guardrail Engine |
| Reporting | all artefacts | executive / ARB / quality / migration / risk reports | Reporting Agent |
| Approval | reports | sign-off | Human + ARB |

## Re-entry rules

- A `BLOCKED` guardrail result returns control to the **last producing skill** (not the start).
- Producing skills must read the guardrail report and address every failed rule ID before re-submitting.
- The Reporting Agent runs after every successful guardrail pass, even mid-workflow — its outputs are cumulative.

## Slash-command alignment

| Slash command | Stages invoked |
|---|---|
| `/analyse-requirements` | Requirements → Guardrails |
| `/generate-content-model` | Content modelling → Guardrails |
| `/generate-nextjs-component` | Design tokens → Frontend → Tests → Guardrails |
| `/validate-guardrails` | Guardrails (standalone) |
| `/generate-report` | Reporting |

## Operating modes

- **Interactive** — developer runs slash commands one at a time, reviews after each.
- **Pipeline** — CI runs `/validate-guardrails` and `/generate-report` automatically on every PR/merge.
- **Programmatic** — the Claude Agent SDK invokes the same skills/commands inside a longer-running script (e.g. nightly migration audit across all journeys).
