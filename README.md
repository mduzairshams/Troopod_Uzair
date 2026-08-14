
# Purelane Shopify Theme (Troopod Assignment)

Dawn-based implementation of the [Troopod AI Product Engineer assignment](https://troopodaiengineerassignment.pages.dev/) homepage for the Purelane plant-based homecare brand.

## What is implemented

### Required sections (5)

| Section | File | Data source |
|---------|------|-------------|
| Hero | `sections/purelane-hero.liquid` | Theme settings + 3 product pickers + badge blocks |
| Shop / Product grid | `sections/purelane-product-grid.liquid` | Shopify collection |
| Best-selling combos | `sections/purelane-combos.liquid` | Combo blocks with `product_list` |
| Bundles | `sections/purelane-bundles.liquid` | Tier blocks (merchant-editable pricing copy) |
| Reviews rail | `sections/purelane-reviews.liquid` | Review blocks + marquee CSS |

### Shared pieces

- `assets/purelane.css` — styles extracted from `purelane-homepage.html` (both light-theme overrides included)
- `snippets/purelane-product-card.liquid` — reusable product card (sold out, missing image, long titles)
- `snippets/purelane-scenes.liquid` — scroll background layers (loaded on homepage)
- `templates/index.json` — wires all five sections in assignment order

## Theme editor setup

1. **Homepage** — sections are pre-configured in `templates/index.json`.
2. **Hero** — assign 3 products for the slider; badges are editable blocks.
3. **Product grid** — pick a collection (defaults to `all`).
4. **Combos** — for each combo block, assign products via **Products**; optional captions (one per line).
5. **Bundles** — edit tier copy, quantities, and CTA links.
6. **Reviews** — add/reorder review blocks.

### Store seeding (assignment requirement)

Seed **8+ products** including:

- one sold out
- one with no image
- one with a very long title

Optional: `custom.badge` product metafield (single line text) for card pills like "Best seller".

## Local development

From the `dawn-theme` folder:

```bash
shopify theme dev
```

Push when ready:

```bash
shopify theme push
```

## Intentional simplifications

- **Bundles & combo pricing tiers** use merchant-editable copy rather than Shopify bundle apps — keeps the build explainable in an interview.
- **Combo cards** sum selected product variant prices when products are assigned; fallback text shows in the editor until products are linked.
- **Dawn header/footer** remain enabled — the assignment focuses on the five homepage sections, not a full nav rebuild.
- **Bonus sections** (`purelane-ingredients`, `purelane-pillars`, `purelane-proof`) exist as stubs but are not on the homepage template.

## Known gaps / next steps

- Assign real products to hero, grid collection, and combo blocks in the dev store.
- Hide or restyle Dawn header/footer if they clash with the Purelane layout.
- Scene scroll JS from the prototype (depth transitions) is not wired yet — static scene layer only.
- Product card reviews fall back to placeholder stars unless a reviews app/metafield is connected.

## Original design reference

Source file: `purelane-homepage.html` (project root).

Changes from the prototype HTML:

- Product data comes from Shopify Liquid, not hardcoded cards.
- Inline CSS moved to `assets/purelane.css` for reuse across sections.
- Semantic/accessibility tweaks: escaped text fields, `aria-label`s, section-scoped hero slider JS.
- Hero heading uses an HTML setting so `<span class="lime">` markup works in the theme editor.
=======
# Troopod_Uzair
This repository contains the assignment which was assigned by Troopod for Product Engineer Role

