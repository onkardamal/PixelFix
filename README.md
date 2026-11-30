<p align="center"><img src="./assets/readme-banner.svg" alt="PixelFix: unofficial redesign concept. A front-end redesign of the NCES EduLocator, on sample data" width="100%"></p>

<p align="center"><a href="https://pixel-fix.vercel.app"><img alt="Live demo: pixel-fix.vercel.app" src="https://img.shields.io/badge/Live%20demo-pixel--fix.vercel.app-111A2E?style=flat-square&labelColor=0B1220"></a></p>

PixelFix is an independent front-end redesign of the NCES EduLocator search experience, built with plain HTML, CSS and vanilla JavaScript. There is no framework, no build step and no backend.

> **Status:** personal design exercise. It is not an NCES or U.S. government website, it is not affiliated with NCES, and it does not use official NCES data. The demo shows 75 hand-written sample records.

[Problem](#problem) · [Features](#features) · [Architecture](#architecture) · [Tech stack](#tech-stack) · [Demo](#demo) · [Getting started](#getting-started) · [Testing](#testing) · [Known limitations](#known-limitations) · [Security](#security) · [Contributing](#contributing) · [License](#license) · [Acknowledgments](#acknowledgments)

## Problem

The [NCES school and college locator](https://nces.ed.gov/globallocator/) is a search tool for finding schools and colleges. PixelFix explores how that kind of locator could look and behave with a modern, USWDS-inspired interface. It is a front-end concept only and does not replace or connect to the real service.

## Features

**Search and filtering**
- Name search with autocomplete, plus city, state, ZIP radius and institution-type filters.
- An interactive state tile map that filters results by state.
- Sticky filters, active filter chips and pagination (12 results per page).
- Search state saved in the URL hash, so a search can be bookmarked or shared.

**Results**
- Grid, list and sortable table views.
- A detail dialog for each institution.
- Side-by-side comparison of up to 3 institutions.
- CSV export of the current results.
- A print-friendly results view.

**Keyboard and screen-reader support**
- Recent searches stored in `localStorage` (key `el_recent`).
- Keyboard shortcuts: `/` focuses search, `?` opens the shortcut help, `Esc` closes dialogs.
- ARIA roles, labels and dialog semantics on interactive regions. The interface has not had a formal accessibility audit.

## Architecture

```mermaid
flowchart TD
  UI["Search inputs and type tabs"] --> SEARCH
  DATA["INSTITUTIONS<br/>75 sample records"] --> SEARCH
  MAP["renderStateCartogram<br/>filterByState"] --> SEARCH
  SEARCH["runSearch<br/>filter and sort"] --> REC["saveRecent<br/>localStorage el_recent"]
  SEARCH --> RES["renderResults"]
  SEARCH --> HASH["saveHashState<br/>URL hash"]
  SEARCH --> CSV["exportCSV<br/>CSV download"]
  RES --> VIEWS["gridCard, listCard,<br/>renderTableView"]
  RES --> DETAIL["openModal<br/>detail dialog"]
  RES --> CMP["toggleCompare<br/>openCompareModal"]
```

- `index.html` holds the markup, ARIA attributes and page metadata. It loads `styles.css` and `script.js`, plus a small inline script that fills the hero state dropdown.
- `script.js` contains the `STATES` list, the `STATE_GRID` tile-map positions and the `INSTITUTIONS` sample array. A `DOMContentLoaded` handler wires up the controls, restores any URL-hash search (`loadHashState`) and runs the first search.
- `runSearch` filters and sorts `INSTITUTIONS` into the current result set, then calls `renderResults`, which renders the grid (`gridCard`), list (`listCard`) or table (`renderTableView`) view. `sortTable` re-sorts the table by column. The Export button calls `exportCSV`, which downloads the current result set.
- Comparison (`toggleCompare`, `openCompareModal`), CSV export (`exportCSV`), recent searches (`saveRecent`, `renderRecentSearches`) and printing (`window.print()`) all run in the browser.
- `styles.css` holds all styles, including sticky filters and an `@media print` block.

### Sample data

All records live in the `INSTITUTIONS` array in `script.js`. It holds 75 hand-written entries across 23 states and the District of Columbia: 30 colleges, 20 public schools and 25 private schools. Nothing is fetched from NCES or any API.

The counts shown in the hero, the stats bar and the about section are taken from this sample (for example 20 public schools, 24 locations counting DC, and 865,980 students as the sum of the sample's enrollment values). They are not national figures. The enrollment values were entered by hand and have not been checked against NCES.

### Project structure

```
index.html          Markup, page metadata
styles.css          Styles
script.js           Sample data, search, filters, map, compare, export
favicon.svg
site.webmanifest
robots.txt
sitemap.xml
assets/             README banner only
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Markup | HTML5 |
| Styles | CSS3 (custom properties, grid and flexbox, responsive layout) |
| Scripting | Vanilla JavaScript (ES6+), no framework or build step |
| Icons | Font Awesome Free 6.5.1 (cdnjs CDN) |
| Fonts | Google Fonts: Merriweather and Public Sans |
| Hosting | Static files; the live demo is on Vercel |

## Demo

Live demo: [https://pixel-fix.vercel.app](https://pixel-fix.vercel.app). No screenshots are included yet.

## Getting started

**Prerequisites:** a modern browser and any static file server, for example Python 3.

**Run locally:**

```bash
python -m http.server 5500
```

Then open http://localhost:5500. VS Code Live Server also works. There is nothing to install or configure.

**Deploy:** the site is static and works on any static host. The deployed URL appears in three files: `index.html` (canonical link, Open Graph URL and JSON-LD), `robots.txt` (sitemap line) and `sitemap.xml`. If you host it elsewhere, update those three files. There is no `og-image.png` in the repository, so no Open Graph image is declared.

## Testing

There is no automated test suite, linter or CI in this repository. Changes are checked by hand. Useful manual checks after serving the site with `python -m http.server 5500`:

- Type in the name field and confirm autocomplete suggestions appear and can be chosen with the keyboard.
- Click a state on the tile map, then click it again, and confirm the filter is applied and cleared.
- Switch between grid, list and table views, and sort the table by a column.
- Add institutions to the comparison and confirm a fourth one is refused with a message.
- Export CSV and open the downloaded file.
- Run a search, reload the page, and confirm the search is restored from the URL hash and listed under recent searches.
- Press `/`, `?` and `Esc`, and use the browser's print preview.
- Check the browser console for errors.

None of this covers cross-browser behavior or a formal accessibility audit.

## Known limitations

- The data is a 75-record hand-written sample, not official NCES data, and the on-page counts describe only that sample.
- The ZIP radius filter is a rough ZIP-prefix heuristic, not a distance calculation. It applies only when both a ZIP code and a radius are chosen. `zipInRadius` in `script.js` keeps institutions whose ZIP code starts with the same digits as the entered ZIP: the first 2 digits for the 10, 25 and 50 mile options, and the first 3 digits for 100 miles. The larger radius therefore gives the narrower match.
- Recent searches are stored only in the current browser's `localStorage`.
- No automated tests.

## Security

- Static site: no backend, no accounts, no API calls and no secrets in the repository.
- User input is kept in the browser. Recent searches go to `localStorage` under `el_recent`, and the current search is written to the URL hash.
- Third-party assets are loaded at runtime from CDNs: Font Awesome from cdnjs and fonts from Google Fonts. The Font Awesome stylesheet is loaded without a Subresource Integrity (`integrity`) hash.

## Contributing

This is a personal design concept. Issues and pull requests are welcome. There is no formal contribution guide yet.

## License

No license has been chosen yet, so default copyright applies.

PixelFix is a design and development demonstration. It is not an official NCES publication. NCES and related names belong to their owners.

## Acknowledgments

- NCES reference: https://nces.ed.gov/globallocator/
- USWDS inspiration: https://designsystem.digital.gov/
- Fonts: Google Fonts (Merriweather, Public Sans)
- Icons: Font Awesome Free
