# Component Composition Rules

## File layout

```
components/
├── _primitives/        # Stack, Cluster, Grid, Container, VisuallyHidden
├── _icons/             # Inline SVG icon set, one component per icon
├── <ComponentName>/
│   ├── <ComponentName>.tsx
│   ├── <ComponentName>.module.css
│   ├── <ComponentName>.stories.tsx
│   ├── <ComponentName>.test.tsx
│   └── README.md       # purpose, props, usage example
```

## Props contract

- Component file exports a default React component **and** a typed `Props` interface.
- Use `Readonly<...>` on props for compile-time safety.
- All optional props have safe defaults.
- All callback props are typed (`(value: T) => void`).
- Accept `id`, `className` and a sensible HTML element `ref` for composition.

## Server vs Client

- **Server Component by default** (no `"use client"`).
- Promote to Client Component only when one of:
  - Local component state required (`useState`, `useReducer`).
  - Effects required (`useEffect`, `useLayoutEffect`).
  - Browser-only APIs (e.g., `IntersectionObserver`, `localStorage`).
  - Event handlers attached to DOM nodes (`onClick`, `onChange`).
- Justification for promotion goes in the component README.

## Styling

- Each component owns a `.module.css` file.
- Styles consume **only** token CSS custom properties: `var(--color-…)`, `var(--space-…)`, `var(--radius-…)`, `var(--shadow-…)`, `var(--transition-…)`, `var(--font-…)`.
- No raw hex, no raw px (except `0px`), no raw ms.
- No inline `style={{…}}` with values outside tokens.
- No `!important` unless overriding a third-party rule (with comment).

## Accessibility

- Always render the correct semantic element (`button` for actions, `a` for navigation).
- Every interactive element has an accessible name (visible label, `aria-label`, or `aria-labelledby`).
- Focus ring uses `var(--focus-ring)`; never `outline: none` without replacement.
- Provide keyboard handlers (`onKeyDown`) for any custom widget.
- Use `<VisuallyHidden>` for screen-reader-only text.
- Target size ≥ 24 × 24 CSS px for interactive controls.

## Composition primitives

- **Stack** — vertical flow with consistent gap. Props: `gap`, `as`.
- **Cluster** — horizontal flow that wraps. Props: `gap`, `align`, `justify`.
- **Grid** — declarative responsive grid. Props: `columns`, `gap`, `breakpoints`.
- **Container** — content max-width and side padding from tokens.
- **VisuallyHidden** — accessible-only text.

Compose components from primitives. Do not write ad-hoc `display: flex` or `display: grid` rules in feature components.

## Data fetching

- Page-level Server Component calls a typed wrapper from `lib/aem/queries/`.
- Wrapper fetches a **persisted GraphQL query** via the AEM client in `lib/clients/aem.ts`.
- All `fetch` calls declare `next: { revalidate, tags }` explicitly.
- Errors bubble to the segment `error.tsx`.

## Naming

- PascalCase for components and files: `ProductCard.tsx`.
- camelCase for hooks (`useProductCard`) and utilities.
- kebab-case for CSS class names inside CSS Modules.

## Storybook

Every component ships:
- A default story.
- A story for each significant state (hover, focus, disabled, loading, error).
- A story for the smallest and largest viewport.

## Testing

- Co-located `<Component>.test.tsx`.
- Tests assert **user-visible behaviour**, not implementation details.
- Every component has at least one axe accessibility assertion.
