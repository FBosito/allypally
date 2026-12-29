# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A mobile-first single-page birthday surprise site (German, Austrian usage — "Jänner", `de-AT`) revealing a trip to the PDC Darts World Championship at Alexandra Palace ("Ally Pally"), London. Plain HTML/CSS/vanilla JS — no build step, no package manager, no tests, no linter. Hosted on GitHub Pages from `main`, root folder (`.nojekyll` present).

## Run locally

```
python -m http.server 8000
```

Then open http://localhost:8000. To replay the intro, clear `localStorage` (key `allypally.seen`).

## Architecture

- **`js/config.js` holds all content** as `window.ALLYPALLY` (texts, sessions, hotel, images with credits, map places, routes, wishlist, packing list, travel/flights). Content changes go here, not into `index.html` or `app.js`. It is loaded as a plain script before `app.js`.
- **`js/app.js`** renders everything from the config into placeholder containers in `index.html` (`#sessions`, `#wishlist`, `#packing`, `#travel`, …) using a tiny `h(tag, attrs, ...children)` DOM helper. `index.html` also uses `data-bind="path.in.config"` for text and `data-img="imageKey"` for figures from `cfg.images`.
- **Routing**: each `<section class="scene">` is a page; hash routes `#/<id>` are switched by `show()`/`route()`. New pages must be added to the `PAGES` array in `app.js`, plus a tile in the `tiles` list. Optional sections (e.g. `travel`) are hidden when their config key is absent.
- **Intro flow**: first visit shows `intro` → dart-throw animation (`throw`, SVG board drawn in JS) → `home` with confetti and countdown (`countdownTo`).
- **Persistence**: `localStorage` keys `allypally.seen`, `allypally.london` (wishlist ids), `allypally.packing` (packing ids). Wishlist/packing `id`s must stay unique and stable, otherwise saved checks are lost.
- **Times**: session times are stored in UTC and formatted for both `Europe/London` and `Europe/Vienna`.
- **Map**: Leaflet 1.9.4 is lazy-loaded from unpkg only when the `karte` page is opened.
- **Image credits**: every entry in `cfg.images` (Wikimedia Commons) needs `credit`, `license`, `url` — the credits page is generated from them. Hotel photos are local in `img/hotel/` (webp).

## Constraints

- The site is **public** (GitHub Pages): never put booking codes, surnames, prices or other personal data into the repo.
- `_quellen/` holds source images and is gitignored — don't publish or commit it; convert assets to webp into `img/` instead.
- User-facing text is German; keep the tone and Austrian vocabulary.
