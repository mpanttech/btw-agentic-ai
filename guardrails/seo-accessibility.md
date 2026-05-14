# SEO & Accessibility Guardrails

## SEO

| ID | Rule | Severity |
|---|---|---|
| **SEO-001** | Every page exports a Next.js `metadata` object covering `title`, `description`, `alternates.canonical`, `openGraph`, `twitter`. | critical |
| **SEO-002** | Every page declares **JSON-LD structured data** appropriate to its type (Organization, Product, BreadcrumbList, FAQPage, etc.). Validates against schema.org. | critical |
| **SEO-003** | Every legacy URL is preserved or **301-redirected**. Redirect map lives in `app/redirects.config.ts`. | critical |
| **SEO-004** | `sitemap.xml` and `robots.txt` are generated at build time from the route table. | critical |
| **SEO-005** | One `<h1>` per page. Logical heading hierarchy (no skipping levels). | critical |
| **SEO-006** | Every `<img>` (and `<Image>`) has an `alt` attribute. Decorative images use `alt=""`. | critical |
| **SEO-007** | No render-blocking third-party scripts in `<head>`. Tag managers loaded with `next/script` strategy `afterInteractive` or `lazyOnload`. | high |
| **SEO-008** | `hreflang` declared for every localised page. | high |
| **SEO-009** | Lighthouse SEO score ≥ 95 on every public page. | critical |
| **SEO-010** | Page title within 50–60 characters; description within 120–160 characters. | medium |

## Accessibility — WCAG 2.2 AA

| ID | Rule | Severity |
|---|---|---|
| **A11Y-001** | Zero `serious` or `critical` axe-core violations on any page or component. | critical |
| **A11Y-002** | Colour contrast ≥ **4.5:1** for body text, ≥ **3:1** for large text and non-text UI components, ≥ **3:1** for focus indicators. | critical |
| **A11Y-003** | Every interactive element has an **accessible name** (label, aria-label, or aria-labelledby). | critical |
| **A11Y-004** | **Keyboard operability** — every interactive element is reachable and activatable by keyboard alone; no keyboard traps. | critical |
| **A11Y-005** | **Visible focus indicator** that meets contrast and is never removed without a replacement. | critical |
| **A11Y-006** | **Semantic landmarks** — `<header>`, `<nav>`, `<main>`, `<footer>` present on every page; skip-link to `<main>`. | critical |
| **A11Y-007** | Form fields have associated `<label>` elements; errors announced via `aria-live` / `role="alert"`. | critical |
| **A11Y-008** | Custom widgets follow the matching **WAI-ARIA Authoring Practices** pattern (combobox, disclosure, dialog, tabs). | critical |
| **A11Y-009** | Motion respects `prefers-reduced-motion`. Animations longer than 200 ms must reduce or stop. | high |
| **A11Y-010** | Page is responsive and usable at **320 px width** and at **400 % zoom** without horizontal scroll. | high |
| **A11Y-011** | Status messages use `role="status"` / `aria-live="polite"`. | high |
| **A11Y-012** | Time-outs for the user can be extended, postponed, or disabled (WCAG 2.2 SC 2.2.1). | high |
| **A11Y-013** | Drag-and-drop has a single-pointer alternative (WCAG 2.2 SC 2.5.7). | high |
| **A11Y-014** | Target size for interactive controls ≥ **24 × 24 CSS px** (WCAG 2.2 SC 2.5.8). | high |
| **A11Y-015** | Authentication flows do not require a cognitive function test without an alternative (WCAG 2.2 SC 3.3.8). | high |
