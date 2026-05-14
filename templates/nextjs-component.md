# Template — Next.js Component

## File layout

```
components/
└── <ComponentName>/
    ├── <ComponentName>.tsx
    ├── <ComponentName>.module.css
    ├── <ComponentName>.stories.tsx
    ├── <ComponentName>.test.tsx
    └── README.md
```

## `<ComponentName>.tsx`

```tsx
import type { ReactNode } from 'react';
import styles from './<ComponentName>.module.css';

export interface <ComponentName>Props {
  /** Brief description of the prop */
  title: string;
  /** Optional children to render below the title */
  children?: ReactNode;
  /** Optional id for composition */
  id?: string;
  /** Optional className for outer composition */
  className?: string;
}

/**
 * <ComponentName>
 *
 * Brief description. References req_id BTW-<journey>-###.
 */
export default function <ComponentName>({
  title,
  children,
  id,
  className,
}: Readonly<<ComponentName>Props>) {
  return (
    <section
      id={id}
      className={[styles.root, className].filter(Boolean).join(' ')}
      aria-label={title}
    >
      <h2 className={styles.heading}>{title}</h2>
      {children}
    </section>
  );
}
```

## `<ComponentName>.module.css`

```css
.root {
  padding: var(--space-8) var(--container-pad);
  background: var(--color-bg-card);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
}

.heading {
  font-size: var(--font-size-xl);
  font-weight: var(--font-weight-bold);
  color: var(--color-primary-dark);
  line-height: var(--line-height-snug);
  margin-bottom: var(--space-4);
}
```

## `<ComponentName>.test.tsx`

```tsx
import { render, screen } from '@testing-library/react';
import { axe } from 'vitest-axe';
import <ComponentName> from './<ComponentName>';

describe('<ComponentName> [BTW-<journey>-###]', () => {
  it('renders the title', () => {
    render(<<ComponentName> title="Hello" />);
    expect(screen.getByRole('heading', { name: 'Hello' })).toBeInTheDocument();
  });

  it('has no accessibility violations', async () => {
    const { container } = render(<<ComponentName> title="Hello" />);
    expect(await axe(container)).toHaveNoViolations();
  });
});
```

## `<ComponentName>.stories.tsx`

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import <ComponentName> from './<ComponentName>';

const meta: Meta<typeof <ComponentName>> = {
  component: <ComponentName>,
  title: 'Components/<ComponentName>',
};
export default meta;

export const Default: StoryObj<typeof <ComponentName>> = {
  args: { title: 'Default title' },
};
```

## `README.md`

```md
# <ComponentName>

**Source requirement:** BTW-<journey>-###

## Purpose
…

## Props
| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| `title` | `string` | yes | – | Section title |

## Server vs Client
Server Component. No `"use client"`.

## Tokens used
See `outputs/<component-id>/tokens-used.json`.
```

## Checklist
- [ ] TypeScript strict; no `any` (or justified).
- [ ] All styles consume tokens only.
- [ ] One `<h1>`/`<h2>`/etc. per logical level; no skipping.
- [ ] Accessible name on every interactive element.
- [ ] Focus ring uses `var(--focus-ring)`.
- [ ] Tests cover happy path + at least one edge case + axe.
- [ ] Storybook default story renders.
- [ ] README populated.
