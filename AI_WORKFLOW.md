# AI Workflow Notes

## What AI was used for

- **Codebase audit** — scanned existing sections vs assignment requirements and mapped gaps.
- **CSS extraction** — pulled both `<style>` blocks from `purelane-homepage.html` into `assets/purelane.css`.
- **Section scaffolding** — generated `purelane-combos.liquid`, refactored hero, created `purelane-reviews.liquid`, and wired `index.json`.
- **Theme integration** — added font/CSS loading and background snippet to `layout/theme.liquid`.

## What was manually reviewed

- **Architecture** — kept the requested file layout; no extra abstractions or metaobjects.
- **Shopify data** — product grid uses collections; combos use `product_list`; hero uses product pickers; bundles/reviews use blocks.
- **Liquid correctness** — variant prices (not `product.price`), `image_url` filter, escaped merchant text vs HTML heading.
- **Interview explainability** — each section is self-contained; JS is limited to hero dot navigation.
- **Assignment scope** — did not implement bonus sections on the homepage template.

## Where AI needed correction

- Hero originally embedded ~600 lines of CSS and referenced `product_1` settings missing from the schema — fixed.
- Sections other than hero had markup but no shared stylesheet — fixed with global `purelane.css`.
- `purelane-combos.liquid` did not exist — created.
- Reviews section was named `purelane-review-band` — renamed to `purelane-reviews.liquid`.
- `index.json` still used default Dawn sections — replaced with Purelane section order.

## What I would systematise for 20 more builds

1. Extract shared CSS once per project, never duplicate in a single section.
2. Start with `index.json` wiring so CLI preview matches the assignment order immediately.
3. Use a short section checklist: schema → Liquid → real data → mobile QA → theme editor reorder test.
4. Keep a "prototype diff" note listing every intentional deviation from the HTML file.

## Tools

- Cursor agent (this session) for implementation and documentation.
- Shopify CLI for theme dev/push (run locally against your dev store).
