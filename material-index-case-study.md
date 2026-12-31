# Material Index — from static catalog to typed React

**Dariush Manouchehri · Industrial catalog concept · React / TypeScript / CSS / Vite**

[Live demo](https://dariush7869.github.io/material-index/) · [Source code](https://github.com/dariush7869/material-index) · [React architecture](https://github.com/dariush7869/material-index/tree/main/react)

![Material Index live catalog with introductory hero, search and filters, and six illustrated product cards](./material-index-catalog.jpg)

*The public GitHub Pages interface, captured on 31 December 2026.*

## Brief

Industrial catalogs often ask visitors to work through long lists of technical products. Material Index explores a simpler discovery flow: identify a product form, narrow the results, inspect a material and build a shortlist. The six product entries are fictional examples, not a purchasing or engineering specification.

The engineering challenge was to migrate the original framework-free HTML/CSS/JavaScript experience to React and then strict TypeScript while keeping the visual language and existing interactions intact.

## Design decisions

| Decision | Purpose |
| --- | --- |
| Deep green, warm off-white and restrained metallic accents | Create a calm industrial identity without competing with the product information. |
| Consistent CSS illustrations of tubes, plates and sections | Make product form immediately recognizable across the catalog, without depending on stock photography. |
| Search, category filters and sort above the product grid | Keep discovery controls close to the results and show the current result count. |
| Compact product cards, detail dialogs and a session shortlist | Allow visitors to compare products and inspect more information without losing their place. |

The catalog supports keyboard interaction, visible focus, responsive layouts and reduced-motion preferences. Product-detail dialogs use a native dialog element; the shortlist remains in memory for the current page session instead of introducing accounts, tracking or a backend.

## Implementation: preserve the interface, improve the code

| Original | Migrated |
| --- | --- |
| Framework-free static HTML, CSS and JavaScript | React UI with shared components and the original CSS design system |
| Catalog interaction logic in the original page | Typed data, pure catalog functions and typed React state |
| Static root entry point | Vite production bundle on GitHub Pages; original root kept as a fallback |

The two migrations were deliberately separated into reviewable changes. [PR #1](https://github.com/dariush7869/material-index/pull/1) introduced the React implementation inside `react/`. [PR #2](https://github.com/dariush7869/material-index/pull/2) migrated it to strict TypeScript, including product types, state, component props, callbacks and DOM references. Both were merged on 30 December 2026.

- `catalog.ts` defines the product model, filtering, sorting and immutable shortlist operations.
- `App.tsx` holds the typed UI state and derives the visible catalog.
- `components.tsx` separates reusable UI elements and the native product dialog.
- `catalog.test.ts` exercises catalog behavior, including an invalid sort value.

The original static entry point is retained as an inspectable fallback. TypeScript is a compile-time safeguard; no new runtime dependency was required for that migration.

## Verification and outcome

The migration acceptance checks are recorded in [PR #2](https://github.com/dariush7869/material-index/pull/2) and the repository's Actions history.

| Check | Recorded result |
| --- | --- |
| Strict TypeScript type-check | Passed, zero errors |
| Catalog regression tests | 7/7 passed |
| Vite production build | Passed |
| Chromium visual comparison | Identical page screenshots before and after TypeScript migration at 320, 360, 768 and 1280 px |
| Browser interaction checks | Search, filtering, sorting, dialogs, Escape/focus restoration, shortlist and reset passed |
| Automated axe checks | No detected violations in tested initial views and open dialogs |

[React quality run](https://github.com/dariush7869/material-index/actions/runs/52737541042) · [Production build and publish run](https://github.com/dariush7869/material-index/actions/runs/52739331995)

These are the documented migration results, not newly measured benchmarks or a full accessibility certification. The browser checks were not physical-device testing. No commercial conversion, performance uplift or client outcome is claimed.

To reproduce the current automated checks, use Node.js 22.12+ (24 recommended):

```sh
cd react
npm ci
npm run typecheck
npm test
npm run build
```

## Takeaway

The migration demonstrates that a more maintainable frontend does not require a visual redesign. The useful outcome is continuity for the visitor and clearer boundaries for future work: a typed catalog model, explicit state, reusable components and repeatable checks.

This is a public portfolio concept by Dariush Manouchehri. The React and TypeScript migrations were prepared with AI assistance; the source and verification records are linked above. All product data is illustrative.
