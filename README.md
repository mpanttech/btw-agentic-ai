# BT Wholesale Agentic AI Framework

Claude Code workspace driving the **AEM AMS → AEMaaCS headless + Next.js on AWS** migration of btwholesale.com.

This repository is *not* the application. It is the **operating system** that turns requirements into shippable, governed, tested code via a fleet of cooperating Skills.

---

## At a glance

```
btw-agentic-ai/
├── CLAUDE.md                 # Project memory — loaded automatically by Claude Code
├── skills/                   # 7 reusable skills (Requirement Analyst → Reporting Agent)
├── commands/                 # 5 custom slash commands that orchestrate skills
├── guardrails/               # 4 enforced rule sets (architecture, security, SEO/a11y, quality matrix)
├── design-system/            # tokens.json + component composition rules
├── templates/                # Canonical output shapes (CF model, component, test, report)
├── workflows/                # Orchestration sequence + CI/CD pipeline
└── outputs/                  # Generated artefacts (gitignored except .gitkeep)
```

## How a single requirement flows through the system

```mermaid
flowchart LR
    R[Requirement] --> A[/analyse-requirements/]
    A --> M[/generate-content-model/]
    M --> C[/generate-nextjs-component/]
    C --> V[/validate-guardrails/]
    V --> RP[/generate-report/]
    RP --> H[Human Review / ARB / Approval]
    H --> CICD[CI/CD pipeline]
    CICD --> P[Production on AWS EKS + CloudFront]
```

Each slash command composes one or more skills, every skill runs against the **Guardrail Engine**, and the **Reporting Agent** rolls everything into governance artefacts.

## Skills

| Skill | Purpose |
|---|---|
| **Requirement Analyst** | Parse BRDs and journeys; produce requirements + traceability + user stories |
| **Guardrail Engine** | Validate every artefact against architecture, security, SEO/a11y and the quality matrix |
| **Design Token Integrator** | Apply BT Wholesale design tokens; reject any hard-coded styling |
| **AEMaaCS Content Modeler** | Design CF Models, persisted GraphQL queries, migration mapping |
| **Next.js Developer** | Generate App Router pages/components/clients with cache + observability |
| **Tester Agent** | Generate unit, integration, e2e, a11y, SEO, contract, perf tests |
| **Reporting & Governance** | Aggregate everything into executive / ARB / quality / migration reports |

Full specs in `skills/*/SKILL.md`.

## Commands

| Command | Skills invoked |
|---|---|
| `/analyse-requirements <doc>` | Requirement Analyst → Guardrails |
| `/generate-content-model <req-id>` | Content Modeler → Guardrails |
| `/generate-nextjs-component <req-id> <name>` | Design Token Integrator → Next.js Developer → Tester → Guardrails |
| `/validate-guardrails <path>` | Guardrails only |
| `/generate-report <scope>` | Reporting Agent |

## Guardrails (mandatory)

- **Architecture** — persisted GraphQL only, gateway-mediated APIs, Server Components by default, explicit caching, observability everywhere.
- **Security** — no secrets in source, CSP/HSTS, OIDC auth (SAF + Entra ID), zero critical/high CVEs, signed images.
- **SEO + Accessibility** — WCAG 2.2 AA, Lighthouse SEO ≥ 95, redirects for every legacy URL, JSON-LD structured data, full Metadata API.
- **Quality matrix** — Lighthouse ≥ 90, Core Web Vitals targets, coverage ≥ 80 %, zero blocking findings.

## Design system

`design-system/tokens.json` is the single source of truth for colour, type, spacing, radius, shadow, motion and breakpoints. Components consume tokens via CSS custom properties — **no raw hex, px, or ms in component CSS**.

## Templates

- `templates/aem-content-fragment-model.md`
- `templates/nextjs-component.md`
- `templates/test-case.md`
- `templates/report.md`

## Workflows

- `workflows/orchestration.md` — the canonical requirement-to-prod flow with re-entry rules.
- `workflows/ci-cd-pipeline.md` — every CI/CD stage mapped to a Quality Matrix gate.

---

## MVP build order (4-week pilot)

### Week 1 — Foundation
- Repository setup ✅ (this commit)
- `CLAUDE.md` ✅
- Guardrails ✅
- Requirement Analyst Skill ✅
- Reporting Skill ✅
- First requirement intake (Product Landing brief)

### Week 2 — Content + Frontend skills
- AEMaaCS Content Modeler Skill ✅
- Design Token Skill ✅
- Next.js Developer Skill ✅
- First CF Model + persisted query + Server Component rendered against fixture

### Week 3 — Validation
- Tester Skill ✅
- Slash commands wired end-to-end ✅
- First full requirement-to-code workflow on the pilot journey

### Week 4 — Pipeline + Pilot
- CI/CD quality gates live
- Reporting dashboards live
- Human approval workflow in place
- Pilot deployed to staging: **Product Landing → Product Detail → Lead/Contact CTA**

The pilot was deliberately chosen because it exercises every layer — content modelling, Next.js rendering, SEO, design tokens, APIs, test automation — without requiring a full portal cutover.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated.
- Node.js LTS + npm or pnpm.
- AWS CLI, kubectl, Helm (for deployment).
- AEM SDK / AEMaaCS sandbox access (for the consuming application).

## Using this repository inside Claude Code

### 1. Run from the project root

Claude Code only discovers project-level skills and slash commands when the **current working directory is the project root**:

```powershell
cd C:\path\to\btw-agentic-ai
claude
```

Running Claude Code from elsewhere (e.g. your home directory) will result in `Unknown command: /analyse-requirements` because the resolver cannot see this project's `.claude/` folder.

### 2. Two parallel folders — what's the difference?

| Folder | Purpose | Who reads it |
|---|---|---|
| `commands/` and `skills/` (top-level) | **Human-readable playbook documentation.** Describes the intent, contracts, and rationale of each command/skill. Lives in the diff. Used in onboarding and PR reviews. | Humans |
| `.claude/commands/` and `.claude/skills/` | **Executable definitions** auto-discovered by Claude Code. Slash commands are prompt templates that use `$ARGUMENTS` for the input. Skill `SKILL.md` files are loaded by name. | Claude Code |

The two are kept consistent intentionally. If you change one, mirror the change in the other (or update one and run a sync script).

### 3. Slash commands

Once you `cd` into the project and start Claude Code, these commands resolve:

| Command | Argument shape |
|---|---|
| `/analyse-requirements` | `<path-to-doc-or-requirement-id>` |
| `/generate-content-model` | `<requirement-id>` |
| `/generate-nextjs-component` | `<requirement-id> <ComponentName>` |
| `/validate-guardrails` | `<path-or-glob>` |
| `/generate-report` | `<scope> [--audience ...]` |

### 4. CLAUDE.md is loaded automatically

`CLAUDE.md` at the repo root is read at session start. It carries the target architecture, mandatory principles, and operating rules — every command and skill inherits this context.

### 5. Skills

Skills under `.claude/skills/<name>/SKILL.md` are auto-discovered. They are invoked by the slash commands and can also be called directly by name when relevant.

## Programmatic use — Claude Agent SDK

The same skills and commands can be invoked from the [Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/sdk/sdk-typescript) for nightly migration audits, batch CF-model generation, or programmatic regression sweeps across journeys.

## Contributing

- Every change to a `SKILL.md`, guardrail, token, or template lands via PR with at least one architect review.
- Updates to guardrails or tokens trigger a downstream re-validation of any artefacts pinned to the prior version.
- Reports referenced in production decisions are kept in `outputs/reports/programme/` and never deleted.

## License

Internal — BT Wholesale. Distribution restricted.
