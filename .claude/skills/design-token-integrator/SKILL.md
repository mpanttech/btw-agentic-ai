---
name: design-token-integrator
description: Applies BT Wholesale design tokens, typography, spacing, layout primitives and component rules to generated UI. Use whenever producing or modifying frontend components, CSS modules, layout or theme.
---

# Design Token & Principles Skill

## Purpose
Apply BT Wholesale design tokens and frontend standards across every AI-generated deliverable so the migrated experience stays brand-coherent, accessible and responsive.

## Responsibilities
- Apply reusable design tokens (from `design-system/tokens.json`).
- Maintain component consistency across pages and journeys.
- Enforce responsive standards (mobile-first, fluid type, defined breakpoints).
- Validate accessibility and branding (contrast, focus, motion-safe).

## Token Categories
- **Typography** — `font.family.*`, `font.size.*`, `font.weight.*`, `line-height.*`.
- **Spacing** — 4-pt scale: `space.1` … `space.24`.
- **Color** — semantic names only (`color.primary`, `color.bg.surface`, `color.text.subtle`); no raw hex in components.
- **Grid system** — `container.max`, `container.pad`, named breakpoints.
- **Buttons and controls** — `radius.*`, `shadow.*`, focus-ring token, hover/active states.
- **Motion** — `transition.fast | base | slow`, `easing.*`.

## Technology Constraints
- **Next.js App Router** (TypeScript).
- React component reuse — prefer composing existing primitives over creating new ones.
- CSS approach: **CSS Modules + CSS custom properties** (tokens exported in `:root`). Tailwind is permitted only if explicitly required and configured to consume the same token source.
- SSR + SEO-friendly markup; no client-only token resolution.

## Inputs
- A component brief or requirement.
- `design-system/tokens.json` (source of truth).
- `design-system/component-rules.md` (composition rules).

## Tasks
1. Resolve every visual decision to a token reference. Replace any raw value (hex, px, ms) with the matching token.
2. Verify minimum WCAG AA contrast for every text/background pair.
3. Verify focus state is visible (`outline` or `box-shadow` using `focus.ring` token).
4. Verify motion respects `prefers-reduced-motion`.
5. Apply the responsive breakpoints from `tokens.json` — no ad-hoc media queries.
6. Output a `tokens-used.json` audit alongside the component.

## Outputs
- The component's `.module.css` (or styled file) — purely token-driven.
- `outputs/<component-id>/tokens-used.json` — list of token references the component consumed.
- `outputs/<component-id>/contrast-report.md` — every text/bg pair with computed ratio.

## Guardrails
- **No hard-coded colours, spacing, fonts, radius, shadow or duration.**
- No inline `style` props with values not derived from tokens.
- No CSS-in-JS theme provider that bypasses the token export.
- Focus must never be removed without a visible replacement.
- Animations longer than 200 ms must be skippable via `prefers-reduced-motion`.

## Validation Rules
- Lint rule: regex scan of generated styles rejects values matching `#[0-9a-fA-F]{3,8}`, `\b\d+px\b` (except `0px`), or `\b\d+ms\b` unless they're inside a `var()`.
- Every component exports a Storybook story that demonstrates default, hover, focus, disabled and error states.

## Hand-off
- Forward generated component + audit to the **Guardrail Engine Skill** and **Tester Agent Skill**.
