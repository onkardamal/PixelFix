# PixelFix: NCES EduLocator Redesign

An independent front-end redesign of the NCES locator experience, built with plain **HTML, CSS and vanilla JavaScript**. No framework, no build step, no backend.

> **This is a design exercise. It is not an NCES or U.S. government website, it is not affiliated with NCES, and it does not use official NCES data.** The records in the demo are a small hand-written sample.

Live demo: https://pixel-fix.vercel.app

---

## What it demonstrates

- A USWDS-inspired visual style.
- Search with autocomplete, plus filters for state and institution type.
- An interactive state tile map that filters results.
- Grid, list and sortable table views, with sticky filters and pagination.
- Side-by-side comparison of up to 3 institutions.
- CSV export of the visible results.
- Recent searches stored in `localStorage` (key `el_recent`).
- A print-friendly results view.
- Keyboard support: `/` focuses search, `?` opens the shortcut help, `Esc` closes dialogs.
- ARIA roles, labels and dialog semantics on interactive regions.

## Data

All records live in the `INSTITUTIONS` array in `script.js`. It holds 75 hand-written entries across 23 states and the District of Columbia: 30 colleges, 20 public schools and 25 private schools. Nothing is fetched from NCES or any API.

The counts shown in the hero, the stats bar and the about section are taken from this sample (for example 20 public schools, 24 locations counting DC, and 865,980 students as the sum of the sample's enrollment values). They are not national figures. The enrollment values were entered by hand and have not been checked against NCES.

## Tech stack

- HTML5
- CSS3 (custom properties, grid and flexbox, responsive layout)
- Vanilla JavaScript (ES6+)
- Font Awesome 6 Free (CDN icons)
- Google Fonts: Merriweather and Public Sans

## Project structure

```
index.html          Markup, page metadata
styles.css          Styles
script.js           Sample data, search, filters, map, compare, export
favicon.svg
site.webmanifest
robots.txt
sitemap.xml
```

## Run locally

```bash
python -m http.server 5500
```

Then open http://localhost:5500. VS Code Live Server also works.

## Deployment

The site is static and works on any static host. The deployed URL, https://pixel-fix.vercel.app/, appears in three files: `index.html` (canonical link, Open Graph URL and JSON-LD), `robots.txt` (sitemap line) and `sitemap.xml`. If you host it elsewhere, update those three files. There is no `og-image.png` in the repository, so no Open Graph image is declared.

## Credits

- NCES reference: https://nces.ed.gov/globallocator/
- USWDS inspiration: https://designsystem.digital.gov/
- Fonts: Google Fonts (Merriweather, Public Sans)
- Icons: Font Awesome Free

## Disclaimer

PixelFix is a design and development demonstration. It is not an official NCES publication. NCES and related names belong to their owners.
