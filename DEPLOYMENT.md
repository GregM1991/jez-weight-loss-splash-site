# Deployment notes

## Primary: Netlify Drop

This is a static site. No build step, backend, framework, package install, or npm workflow is required.

1. Download or clone the repository.
2. Keep these deployable files together:
   - `index.html`
   - `styles.css`
   - `data/jez-weight-data.csv`
   - `data/jez-weekly-averages.csv`
   - supporting evidence in `data/analysis-summary.json`, `data/timeline-insights.json`, `data/analysis-report.md`, and `data/extraction-notes.md`
   - `PRODUCT.md` and `DESIGN.md` for review context
3. Drag the project folder into Netlify Drop.

The page does not fetch CSV or JSON at runtime. Final numbers, timeline entries, and display values are hard-coded in `index.html`, with optional inline JavaScript used only for reveal and counter enhancement.

## Fallback: GitHub Pages

GitHub Pages can serve the repository root directly:

1. Push the repository to GitHub.
2. In repository settings, enable Pages from the `main` branch and `/` root.
3. Wait for GitHub to publish the static page.

All page paths are relative (`styles.css`), so the site works from a GitHub Pages project subpath as well as a root domain.

## Local smoke test

Open `index.html` directly in a browser. A local server is not required. The page should render with styles and optional JavaScript enhancements from local files only.

## Final design review context

The final packaging review used:

- `PRODUCT.md`: brand register, audience, tone, anti-references, strategic principles.
- `DESIGN.md`: current design tokens, component rules, closing-card guidance, and implementation notes.

`DESIGN.md` is not a seed placeholder; it has already been updated to describe the production HTML/CSS direction, including the closing-card component. Re-running `impeccable document` is therefore deferred for this packaging slice.
