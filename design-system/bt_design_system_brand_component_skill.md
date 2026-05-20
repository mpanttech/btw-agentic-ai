# Skill: BT Design System Brand-Aligned Component Development

## Purpose

Use this skill to help agentic AI systems design, review, generate, and validate brand-aligned digital components for BT.com / BT Wholesale-style experiences. The skill encodes BT design-system principles around multi-brand tokenisation, accessibility, atomic component architecture, Storybook-driven development, and AEMaaCS + Next.js implementation.

This skill is intended for AI coding agents, design-system assistants, Claude Code, Codex, Copilot-style agents, and workflow orchestrators that need to produce consistent UI components, content models, or design-system documentation.

---

## Operating Context

BT Group digital interfaces are structured around a multi-brand design-system approach. Publicly referenced systems include:

- **Loop**: BT Group multi-brand consumer design-system model supporting BT, EE and Plusnet.
- **Arc**: BT Business / enterprise design-system stream with token-driven foundations, React components, Figma/GitHub parity, and multi-platform design-token delivery.

The design-system model should be treated as:

1. **Token-led** — visual decisions must come from design tokens, not hard-coded styles.
2. **Headless / brand-separable** — component behaviour and semantic structure should be separated from brand styling.
3. **Accessible by default** — WCAG 2.1/2.2 AA should be the minimum target.
4. **Atomic and composable** — build atoms, molecules, organisms and templates with controlled variants.
5. **Storybook-governed** — components require documented states, variants, accessibility checks and interaction examples.
6. **AEMaaCS and Next.js compatible** — components should map cleanly to headless content models and server-rendered React delivery.

---

## Primary Agent Responsibilities

When this skill is active, the agent must:

- Generate BT brand-aligned components using semantic tokens.
- Avoid arbitrary colour, spacing, radius, typography or animation choices.
- Produce reusable React / Next.js components that can work with AEMaaCS headless content.
- Create Storybook stories covering common states and content variants.
- Apply accessibility guardrails to every UI pattern.
- Recommend content-fragment fields where a component is content-managed.
- Validate component output against brand, accessibility, responsiveness, SEO and maintainability criteria.

---

## Required Inputs

The agent should request or infer the following where possible:

| Input | Description | Example |
|---|---|---|
| Component intent | Business or user objective | Product card, hero, support tile |
| Journey context | Where the component appears | Broadband discovery, login, support |
| Content source | Static, AEM Content Fragment, API, commerce data | AEMaaCS CF model |
| Brand theme | BT, BT Wholesale, EE, Plusnet, neutral | BT Wholesale |
| Interaction model | Static, expandable, selectable, form-driven | Accordion FAQ |
| Accessibility needs | Keyboard, screen reader, contrast, error handling | WCAG AA |
| Responsive behaviour | Mobile-first layout expectations | 1-column mobile, 3-column desktop |
| Storybook states | Required states and variants | Default, hover, error, loading |

If inputs are incomplete, make safe assumptions and document them in the output.

---

## BT Brand Foundation

### Colour Token Guidance

Use token names instead of direct hex values in components. Hex values are only permitted in token definition files.

Recommended BT-style core palette:

```json
{
  "color": {
    "brand": {
      "primary": "#5514B4",
      "primaryHover": "#3F0F8A",
      "accent": "#E60050"
    },
    "text": {
      "primary": "#333333",
      "secondary": "#666666",
      "inverse": "#FFFFFF",
      "link": "#5514B4"
    },
    "surface": {
      "default": "#FFFFFF",
      "muted": "#F6F3FB",
      "brand": "#5514B4",
      "neutral": "#F5F5F5"
    },
    "border": {
      "default": "#666666",
      "subtle": "#E5DCF3",
      "focus": "#5514B4"
    },
    "state": {
      "success": "#43B072",
      "info": "#00A0D6",
      "warning": "#EDF23B",
      "error": "#E60050"
    }
  }
}
```

### Colour Guardrails

Do:

- Use `--color-brand-primary` for BT indigo surfaces and primary links.
- Use inverse text on dark/brand surfaces.
- Provide explicit hover, active, focus and disabled state tokens.
- Validate every foreground/background combination for WCAG AA contrast.
- Use accent colour sparingly for emphasis, alerts or campaign moments.

Do not:

- Hard-code BT Indigo directly inside React components.
- Use pink as a primary page background unless the specific brand/campaign requires it.
- Place primary indigo buttons on indigo backgrounds without switching to an inverse or outline variant.
- Use colour alone to indicate status, validation or selection.

---

## Typography Guidance

Use tokenised type styles.

Recommended semantic typography tokens:

```json
{
  "typography": {
    "heading": {
      "xl": { "fontSize": "48px", "lineHeight": "56px", "fontWeight": 700 },
      "lg": { "fontSize": "36px", "lineHeight": "44px", "fontWeight": 700 },
      "md": { "fontSize": "28px", "lineHeight": "36px", "fontWeight": 700 },
      "sm": { "fontSize": "22px", "lineHeight": "30px", "fontWeight": 700 }
    },
    "body": {
      "lg": { "fontSize": "18px", "lineHeight": "28px", "fontWeight": 400 },
      "md": { "fontSize": "16px", "lineHeight": "24px", "fontWeight": 400 },
      "sm": { "fontSize": "14px", "lineHeight": "20px", "fontWeight": 400 }
    },
    "legal": {
      "sm": { "fontSize": "12px", "lineHeight": "18px", "fontWeight": 400 }
    }
  }
}
```

Typography guardrails:

- Maintain a clear hierarchy: one primary `h1` per page.
- Do not use heading elements purely for visual sizing.
- Use legal/small-print tokens for contract, pricing and regulatory copy.
- Use responsive clamp tokens where available to reduce layout shift.

---

## Layout and Responsive Grid

Use a mobile-first 12-column responsive grid.

Recommended breakpoints:

```json
{
  "breakpoint": {
    "xs": "320px",
    "s": "636px",
    "m": "768px",
    "l": "1024px",
    "xl": "1280px",
    "xxl": "1440px"
  },
  "grid": {
    "columns": 12,
    "gutter": "24px",
    "maxWidth": "1440px"
  }
}
```

Layout guardrails:

- Use section wrappers and spacing tokens instead of ad-hoc margins.
- Components should support edge-to-edge and contained variants only when explicitly defined.
- Avoid fixed pixel heights unless necessary for design parity; prefer intrinsic layout.
- Cards in a row should handle unequal content gracefully without breaking CTA alignment.

---

## Atomic Component Taxonomy

### Atoms

- Logo
- Typography
- Icon
- Button
- Link
- Input
- Checkbox
- Radio
- Badge
- Divider
- Spinner
- Focus ring

### Molecules

- CTA group
- Search box
- Product price block
- Form field group
- Accordion item
- Promo tile
- Breadcrumb
- Alert banner
- Card header
- Filter chip group

### Organisms

- Global header
- Mega menu
- Footer
- Hero
- Product card grid
- Plan comparison table
- FAQ accordion
- Login panel
- Support hub
- Campaign carousel
- Content section wrapper

### Templates

- Product landing page
- Support page
- Campaign page
- Account page
- Article page
- Checkout page

---

## Component Development Rules

For every component generated by the agent:

1. Use semantic HTML first.
2. Use React props for content and behaviour, not brand styling.
3. Use CSS variables / design tokens for all visual styling.
4. Export typed props if using TypeScript.
5. Include accessible names, labels, landmarks and keyboard behaviour.
6. Include loading, empty and error states where relevant.
7. Include Storybook stories for default, responsive, dark/brand surface and error states.
8. Include unit tests for logic and accessibility tests where possible.
9. Ensure content can be populated from AEMaaCS headless JSON.
10. Avoid creating one-off variants unless they can be generalised into tokens or controlled props.

---

## Standard Component Output Format

When asked to generate a component, the agent should output:

1. Component purpose and usage notes.
2. Prop interface.
3. React / Next.js component code.
4. CSS module or token-based styling.
5. Storybook stories.
6. AEM content model mapping if content-managed.
7. Accessibility notes.
8. Test checklist.

---

## AEMaaCS Headless Mapping Rules

When designing components for AEMaaCS headless delivery:

- Keep authorable content separate from presentation tokens.
- Model content fields by business meaning, not UI layout.
- Avoid letting authors choose arbitrary colours unless mapped to approved semantic variants.
- Prefer controlled enums for visual variants.
- Make CTA fields structured: label, URL, target, aria label, tracking ID.
- Include SEO fields for page templates: title, meta description, canonical URL, robots, Open Graph fields.

Example AEM Content Fragment model for a hero:

```json
{
  "model": "HeroBanner",
  "fields": [
    { "name": "eyebrow", "type": "text", "required": false },
    { "name": "heading", "type": "text", "required": true },
    { "name": "body", "type": "multilineText", "required": false },
    { "name": "primaryCtaLabel", "type": "text", "required": false },
    { "name": "primaryCtaUrl", "type": "url", "required": false },
    { "name": "secondaryCtaLabel", "type": "text", "required": false },
    { "name": "secondaryCtaUrl", "type": "url", "required": false },
    { "name": "image", "type": "assetReference", "required": false },
    { "name": "surfaceVariant", "type": "enum", "values": ["default", "brand", "muted", "dark"] }
  ]
}
```

---

## Storybook Requirements

Every component must include stories for:

- Default state
- Hover / focus / active state where applicable
- Disabled state where applicable
- Error state where applicable
- Long content state
- Empty content state where relevant
- Brand surface variant
- Mobile viewport
- Tablet viewport
- Desktop viewport
- Accessibility test story

Story naming convention:

```text
ComponentName/Default
ComponentName/BrandSurface
ComponentName/LongContent
ComponentName/Error
ComponentName/Mobile
ComponentName/Accessibility
```

Storybook guardrails:

- Stories must not use hard-coded colours.
- Controls should expose content and semantic variants only.
- Do not expose raw token values as author controls.
- Include documentation notes explaining intended journey usage.

---

## Accessibility Guardrails

The agent must enforce:

- WCAG 2.1 AA minimum; WCAG 2.2 AA preferred.
- Keyboard navigation for all interactive elements.
- Visible focus indicator on all actionable components.
- Correct heading hierarchy.
- Meaningful link and button text.
- Proper form labels and error association.
- ARIA only when native HTML cannot meet the requirement.
- No colour-only state communication.
- Respect for reduced motion preferences.
- Minimum touch target size of approximately 44px where possible.

Component-specific rules:

### Button

- Use `<button>` for actions.
- Use `<a>` for navigation.
- Do not use `div` or `span` as clickable controls.
- Provide loading and disabled states.

### Accordion

- Use `aria-expanded`.
- Link trigger to panel using `aria-controls`.
- Ensure keyboard operation with Enter/Space.

### Form Field

- Associate label and input using `htmlFor` and `id`.
- Link error text with `aria-describedby`.
- Mark invalid fields with `aria-invalid`.

### Modal / Drawer

- Trap focus while open.
- Return focus to trigger when closed.
- Close on Escape unless prevented for critical flows.
- Use appropriate dialog semantics.

---

## BT Journey Storyboards

Use these patterns when designing pages or components.

### Storyboard: Broadband Product Discovery

1. User lands on campaign or product page.
2. Hero communicates the proposition.
3. Postcode or eligibility component captures availability input.
4. Product-card grid displays available plans.
5. Comparison table supports decision-making.
6. Price block and legal copy clarify contract terms.
7. CTA routes user to basket or enquiry.

Required components:

- Hero
- Postcode search
- Product card
- Price block
- Comparison table
- CTA group
- FAQ accordion

### Storyboard: Support and Help

1. User opens support area.
2. Search box or category cards guide the task.
3. FAQ accordion exposes common answers.
4. Alert banner communicates service issues.
5. CTA routes to chat, contact or account login.

Required components:

- Header
- Search box
- Support cards
- Alert banner
- FAQ accordion
- CTA group

### Storyboard: BT Wholesale Product/Service Page

1. User lands on a B2B product or service page.
2. Hero explains business value proposition.
3. Feature cards summarise service capabilities.
4. Technical specification section provides structured detail.
5. Case-study or proof-point block builds confidence.
6. CTA drives contact, registration or portal login.

Required components:

- Hero
- Feature card grid
- Technical table
- Document/download card
- Contact CTA
- Related-content rail

---

## Code Guardrails

### React / Next.js

Do:

- Use TypeScript.
- Use server components where possible for static/content-driven UI.
- Use client components only for interactivity.
- Keep analytics/tracking isolated from visual components.
- Use accessible routing and metadata APIs.
- Ensure components are SSR-compatible.

Do not:

- Access `window` or `document` without client boundary.
- Put AEM fetch logic inside low-level visual atoms.
- Mix content mapping, API fetching and presentation in a single component.
- Hard-code brand values in JSX.

### CSS

Do:

- Use CSS variables generated from tokens.
- Use logical properties where practical.
- Respect `prefers-reduced-motion`.
- Use responsive layout tokens.

Do not:

- Use arbitrary colours outside token files.
- Create one-off margin/padding values.
- Use animation for essential information.

---

## Validation Checklist

Before finalising output, the agent must check:

### Brand

- Uses BT-style token names and semantic roles.
- No arbitrary colours, fonts, shadows or spacing.
- CTA variants work on light and indigo surfaces.
- Layout follows section and grid rules.

### Accessibility

- Keyboard accessible.
- Screen-reader labels present.
- Focus states visible.
- Contrast likely passes WCAG AA.
- Error messages are associated with form fields.

### Engineering

- TypeScript props are explicit.
- Component is reusable and composable.
- Styling is token-based.
- Responsive behaviour is defined.
- SSR compatibility is considered.

### AEMaaCS

- Authorable fields map to content meaning.
- Visual variants are controlled enums.
- CTA model is structured.
- SEO fields are included for templates.

### Storybook

- Default, long-content, error, brand-surface and responsive stories included.
- Controls expose safe props only.
- Accessibility story included.

---

## Agent Prompt Template

Use this template when invoking an AI coding or design-system agent:

```text
You are a BT design-system aligned component-development agent.

Goal:
Create a [component/page/template] for [journey/use case].

Context:
- Brand: BT / BT Wholesale
- Platform: Next.js + React + AEMaaCS headless
- Design approach: token-led, accessible, multi-brand compatible
- Content source: [AEM Content Fragment / API / static]

Requirements:
- Use semantic HTML and TypeScript.
- Use design tokens only; do not hard-code brand styling in components.
- Follow atomic design structure.
- Include responsive behaviour.
- Include WCAG AA accessibility notes.
- Include Storybook stories covering default, long content, error, brand surface and mobile states.
- Include AEM content model mapping if content-managed.
- Include a validation checklist.

Output format:
1. Component rationale
2. Props interface
3. React/Next.js component
4. Token-based CSS
5. Storybook stories
6. AEMaaCS content model mapping
7. Accessibility notes
8. Test checklist
```

---

## Anti-Patterns to Reject

The agent must reject or correct these patterns:

- Hard-coded `#5514B4` inside component files.
- Buttons implemented as clickable `div` elements.
- Author-controlled arbitrary colour fields in AEM.
- Components with no keyboard focus style.
- Cards that use only images without accessible text.
- FAQ accordions with hidden content inaccessible to screen readers.
- Multiple `h1` elements on a page template.
- Design variants created for a single page with no reusable logic.
- Component names tied to campaign copy instead of purpose.
- CSS values not mapped to design tokens.

---

## Example: Brand-Aligned Button Contract

```tsx
export type ButtonVariant = 'primary' | 'secondary' | 'inverse' | 'text';
export type ButtonSize = 'sm' | 'md' | 'lg';

export interface ButtonProps {
  children: React.ReactNode;
  variant?: ButtonVariant;
  size?: ButtonSize;
  disabled?: boolean;
  loading?: boolean;
  ariaLabel?: string;
  onClick?: () => void;
}
```

Button rules:

- `primary` uses semantic action-primary tokens.
- `inverse` is required for dark or indigo surfaces.
- `loading` must expose an accessible loading label.
- `disabled` must not rely on opacity alone.

---

## Example: AEM-Safe Variant Enum

```json
{
  "surfaceVariant": {
    "type": "enum",
    "values": ["default", "muted", "brand", "dark"],
    "default": "default"
  },
  "ctaVariant": {
    "type": "enum",
    "values": ["primary", "secondary", "inverse"],
    "default": "primary"
  }
}
```

Authors should choose from approved semantic variants only. They should not enter raw hex values, arbitrary CSS classes or layout instructions.

---

## Definition of Done

A generated BT-aligned component is complete only when:

- It is token-driven.
- It is accessible by default.
- It is responsive.
- It has Storybook coverage.
- It maps cleanly to AEMaaCS content where relevant.
- It avoids brand drift and one-off styling.
- It includes test and validation guidance.
- It can be reused across BT Wholesale journeys without rework.

