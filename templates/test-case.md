# Template — Test Case

## Identification

| | |
|---|---|
| **Test ID** | `BTW-TC-<journey>-<###>` |
| **Source requirement** | `BTW-<journey>-<###>` (acceptance criterion ref) |
| **Type** | unit / integration / e2e / contract / a11y / seo / performance / visual |
| **Priority** | critical / high / medium / low |
| **Owner** | `<author / team>` |

## Title

One-line behaviour assertion.

## Pre-conditions
- …

## Test data
- Fixture / mock seed referenced (path).

## Steps

```gherkin
Given the user is on /products
When  they click the "Compare" button on the first product card
Then  the comparison drawer opens
And   the focused element is the drawer close button
And   the URL gains the query string ?compare=<slug>
```

## Expected result
- …

## Assertions (machine-readable)

```ts
// e2e (Playwright)
test('[BTW-TC-product-007] opens comparison drawer with focus + URL update', async ({ page }) => {
  await page.goto('/products');
  await page.getByRole('button', { name: /compare/i }).first().click();
  await expect(page.getByRole('dialog', { name: /compare/i })).toBeVisible();
  await expect(page.getByRole('button', { name: /close/i })).toBeFocused();
  await expect(page).toHaveURL(/\?compare=/);
});
```

## Non-functional checks (where applicable)
- **A11y:** zero serious/critical axe violations on the page after the action.
- **Performance:** action completes within `200 ms` (INP target).
- **Logging:** structured log line `{ event: "compare.opened", journey: "product", durationMs: <n> }` recorded.

## Negative / edge cases
- Drawer reachable by keyboard.
- Escape closes drawer and restores focus to the trigger.
- No layout shift when drawer opens (CLS check).

## Exit criteria
- Test green in CI on Chromium, WebKit, Firefox.
- Linked traceability matrix row updated to `status: covered`.
