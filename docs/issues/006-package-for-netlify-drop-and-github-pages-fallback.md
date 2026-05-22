# Package for Netlify Drop and GitHub Pages fallback

## What to build

Prepare the finished splash site for direct static hosting. The project should be deployable by dropping the folder into Netlify Drop, while remaining compatible with GitHub Pages as a fallback. No build, backend, framework, npm workflow, or app deployment process should be required.

Before packaging, confirm the final site has been reviewed against `PRODUCT.md` and `DESIGN.md`. If the visual implementation has moved beyond the seed design doc, re-run `impeccable document` or note the deferral in deployment notes.

## Acceptance criteria

- [ ] The site runs as static files with no build step.
- [ ] All paths are relative and work from a static host subpath.
- [ ] The site can be opened locally for a quick smoke test without a local server.
- [ ] The deployable page does not fetch CSV data at runtime; final metrics, chart points, and timeline values are hard-coded from the canonical CSV.
- [ ] The deployable folder includes the HTML, CSS, canonical CSV evidence, and any required static assets. JavaScript is included only if used for optional enhancement.
- [ ] No framework, bundler, backend, or npm workflow is required to view or deploy the site.
- [ ] Basic deployment notes explain Netlify Drop as the primary path and GitHub Pages as the fallback.
- [ ] Deployment notes mention `PRODUCT.md` and `DESIGN.md` as the design context used for final review.
- [ ] If `DESIGN.md` is still marked as a seed, the notes state whether `impeccable document` was re-run after CSS existed or intentionally deferred.

## Blocked by

- 005-polish-celebratory-visual-design-and-closing-experience
