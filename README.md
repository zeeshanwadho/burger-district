# Burger District — Food Ordering Website

A single-page, fully animated food ordering site for a premium burger restaurant.
Dark charcoal + ember orange theme, scroll-driven burger disassembly hero, category
menu with real food photography, combo deals, and a working cart with quantity
controls, order status, and delivery pricing.

## Run it

No build step, no dependencies, no server required.

1. Extract the ZIP.
2. Open `index.html` in any modern browser (double-click works).

Optional local server (only if you prefer it):

```bash
npx serve .
# or
python -m http.server 8000
```

## Project structure

```
Final_Food_Ordering_Website/
├── index.html          # complete site: HTML + CSS + JS (single file)
├── README.md
└── assets/             # 15 food photos, 1000×800, optimized JPEG
    ├── district-classic.jpg
    ├── double-trouble.jpg
    ├── smoky-bbq-beast.jpg
    ├── crispy-inferno.jpg
    ├── classic-chicken.jpg
    ├── loaded-cheese-fries.jpg
    ├── peri-peri-fries.jpg
    ├── district-pizza.jpg
    ├── pepperoni-pizza.jpg
    ├── drink-district-cola.jpg
    ├── drink-lime-soda.jpg
    ├── combo-solo.jpg
    ├── combo-double-feast.jpg
    ├── combo-friends.jpg
    └── combo-family.jpg
```

## Features

- **Scroll story hero** — a 6-layer SVG burger comes apart as you scroll, with a
  layer rail, live info cards, and pointer parallax. Honors `prefers-reduced-motion`.
- **Pill navigation** with sliding highlight; below 1000px it becomes a
  **modern hamburger icon: three clean lines that morph into an X** when the
  fullscreen menu opens (smooth, staggered, both header and overlay button).
- **Menu** — 11 items across 6 categories (Burgers, Chicken, Pizza, Fries, Drinks),
  each card with food photo, name, price, quantity stepper, order-status chip
  ("Ready in X min"), description, and add-to-cart.
- **Combo deals** — 4 combo cards with photo headers, servings, status, quantity,
  and add-to-cart.
- **Cart drawer** — line-item thumbnails, quantity +/-, remove, subtotal,
  delivery (Rs. 200, free above Rs. 3,000), total, persisted to `localStorage`.
- **Extras** — sesame-seed click bursts, custom cursor ring, magnetic buttons,
  3D card tilt + spotlight, marquee strip, reveal-on-scroll, newsletter validation,
  toasts, keyboard `Esc` closes overlays.

## Customize

| What | Where (in `index.html`) |
|---|---|
| Menu items, prices, categories, images, status text | `var P = [...]` and `var CATS = [...]` |
| Combo deals | `var C = [...]` |
| Delivery fee / free-delivery threshold | `render()` — `dl = ... sub >= 3000 ? 0 : 200` |
| Colors / theme | `:root` variables (`--ember`, `--cream`, `--wine`…) |
| Address, phone, WhatsApp, hours | `#contact` section (currently demo placeholders) |
| Photos | drop files in `assets/`, update the paths in `P` / `C` |

## Notes

- Cart data lives in the browser under the `bd_prev2` key; clear site data to reset.
- Checkout and newsletter submit are demo stubs — wire them to your backend.
- Food photography: CC-licensed images sourced via Openverse (Flickr) and
  TheMealDB, cropped and optimized for this project. Replace with your own
  photography before commercial launch.
- Tested in Chromium at desktop (1000px+) and mobile (412px) widths: navigation,
  hamburger morph, category filters, quantity steppers, cart math, image loading,
  and console output all verified clean.
