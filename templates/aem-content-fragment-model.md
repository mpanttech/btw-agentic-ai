# Template — AEMaaCS Content Fragment Model

> Fill in every section. Where a field is N/A write `n/a` with a justification.

---

## Model: `<ModelName>`

| | |
|---|---|
| **Path** | `/conf/btw/settings/dam/cfm/models/<modelName>` |
| **Owner** | `<author / team>` |
| **Source requirement** | `<req_id>` |
| **Status** | draft / review / approved |
| **Authoring tags** | tab labels in the editor (e.g. `Content`, `Media`, `SEO`) |
| **Localisation** | per-fragment / language-copy / n/a |
| **Workflow** | author → review → approve → publish |

## Purpose

One-paragraph statement of what this model represents and where it is used.

## Fields

| Field | Type | Required | Multiple | Validation | Default | Help text |
|---|---|---|---|---|---|---|
| `title` | text | yes | no | max 120 | – | Page / fragment title |
| `slug` | text | yes | no | regex `^[a-z0-9-]+$` | – | URL slug |
| `body` | rich text | no | no | – | – | Main body content |
| `heroImage` | asset ref | no | no | image only | – | Hero image (16:9 preferred) |
| `seoMetadata` | fragment ref → `SeoMetadata` | yes | no | – | – | Title, description, canonical, OG, structured data |

## Relationships

- **References** — which other CF models this one points to.
- **Referenced by** — which models point to this one.

## GraphQL — Persisted Query

```graphql
# name: product__landing__hero
query ProductLandingHero($slug: String!) {
  productLandingByPath(_path: $slug) {
    item {
      title
      slug
      heroImage { _path width height }
      seoMetadata {
        title description canonicalUrl ogImage { _path } structuredData
      }
    }
  }
}
```

## TypeScript Response

```ts
export interface ProductLandingHero {
  title: string;
  slug: string;
  heroImage?: { _path: string; width: number; height: number };
  seoMetadata: SeoMetadata;
}
```

## Migration mapping

| Legacy path | Legacy component | Notes |
|---|---|---|
| `/content/btw/en/products/<slug>` | `btw/components/page/product` | direct map |

## Validation checklist

- [ ] Mandatory fields populated for every authored instance.
- [ ] `seoMetadata` reference exists (page-level models).
- [ ] Images carry alt text.
- [ ] Schema valid in AEMaaCS preview.
- [ ] Persisted query returns within performance target.
- [ ] Locales covered: `en-GB`, `cy-GB` (as applicable).

## Open questions

- …
