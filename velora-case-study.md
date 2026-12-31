# VELORA — an editorial furniture store with an interactive room planner

**Dariush Manouchehri · E-commerce design concept · HTML / CSS / JavaScript**

[Explore VELORA](https://dariush7869.github.io/velora-store/) · [Try Room Studio](https://dariush7869.github.io/velora-store/#studio) · [View source](https://github.com/dariush7869/velora-store)

![VELORA landing page pairing large editorial serif typography with a sunlit, linen-and-walnut living room](./velora-home.jpg)

*Public interface captured on 31 December 2026.*

## The design challenge

Furniture shopping is both emotional and practical. A visitor needs to imagine a piece in a room, then evaluate finishes, dimensions and price. VELORA is a fictional brand concept exploring how a quiet, editorial storefront can make those decisions approachable without becoming a conventional product grid.

The experience connects three moments: **discover a collection → imagine a room → assemble a selection**.

## 1. Discovery: identity without friction

![Four VELORA furniture products with consistent warm imagery, category filters, search, sorting and comparison controls](./velora-collection.jpg)

Warm ivory, walnut tones, generous negative space and large serif headings establish a cohesive visual identity. The images emphasize fabric, grain and soft natural light; product cards keep names, prices and finishes easy to scan.

- A single navigation entry connects the collection, room planner and brand philosophy.
- Search includes product names, materials and finishes; category and budget filters help visitors narrow the collection without a new page.
- Galleries offer an alternate angle and material detail, alongside selectable concept finishes.
- Saving and comparison (up to three pieces) support consideration before adding to the bag.

## 2. Room Studio: bring context into the buying journey

![Room Studio with a top-down floor plan, furniture presets, selected sofa dimensions, finish selector and rotate and remove controls](./velora-room-studio.jpg)

Instead of making room planning a separate destination, VELORA connects a scale-aware 2D plan directly to the catalog. Visitors can start with a living-room, reading-nook or empty-room preset, place furniture, move pieces with pointer or arrow keys, rotate them and change floors and finishes.

The object controls keep dimensions and price visible while the layout is edited. A room subtotal and room-to-bag action turn a visual arrangement into an itemized selection. Layouts can be saved locally. This is an illustrative planner, not a precise architectural or installation tool; objects may overlap.

## 3. Make the shopping journey reliable

The project uses custom responsive CSS and framework-free JavaScript. The storefront has no backend, external runtime dependencies or bundling step. Its device-local bag and wishlist preserve the visitor's selection without accounts or tracking.

The [storefront quality PR](https://github.com/dariush7869/velora-store/pull/1), merged on 30 December 2026, preserved the visual direction and added practical improvements: multi-word search, budget filters, storage validation and cross-tab synchronization, keyboard focus refinements, and an itemized simulated checkout with a downloadable selection summary. There are no real transactions or personal-data collection.

## Verification

The [post-merge quality run](https://github.com/dariush7869/velora-store/actions/runs/52743712082) completed successfully on GitHub Actions. Its real-browser test log records:

| Check | Recorded result |
| --- | --- |
| Chromium desktop — 1440 × 900 | Passed |
| Chromium mobile — 390 × 844 | Passed |
| Chromium small mobile — 320 × 740 | Passed |
| Search, filters, saved pieces, comparison, gallery, cart, checkout, receipt and Room Studio | Passed at all three viewports |
| Malformed storage, duplicate quantities, limits and cross-tab synchronization | Passed |
| JavaScript syntax, static links, gallery assets and comparison control checks | Passed |
| Checked gallery/image assets | 21 assets, 1,346,686 bytes combined |

[Pull request quality run](https://github.com/dariush7869/velora-store/actions/runs/52741617819) · [GitHub Pages publishing run](https://github.com/dariush7869/velora-store/actions/runs/52743710375) · [Browser test source](https://github.com/dariush7869/velora-store/blob/main/browser_test.py)

These are recorded automated results, not fresh benchmarks, physical-device checks or an accessibility certification. The image-byte total describes the assets checked by CI, not measured page-load transfer. No conversion or real retail outcomes are claimed.

Reproduce the browser regression suite from the repository:

```sh
python3 -m pip install playwright==1.62.0
python3 -m playwright install chromium
python3 browser_test.py
```

## Takeaway

A coherent visual identity makes a furniture concept memorable; interactive product discovery makes it useful. Room Studio demonstrates how product context can lead directly into a commerce journey, while browser regression checks provide evidence that the feature works across tested screen sizes.

**Scope and credits.** VELORA is an original fictional portfolio concept by Dariush Manouchehri, created with AI assistance. Product imagery was generated for this concept and does not depict manufactured inventory. Prices, dimensions and finishes are illustrative; the galleries are not continuous 360-degree scans. No real purchases or delivery take place.
