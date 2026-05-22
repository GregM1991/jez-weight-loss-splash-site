# Render the first static achievement page from hard-coded CSV-derived values

## What to build

Create the first end-to-end static version of the single-page Jez weight loss splash site. The page should use values precomputed from the canonical CSV, hard-code the basic headline stats in the HTML, show an achievement-first hero, and use warm celebratory first-pass copy. It should be mobile-first, desktop-compatible, suitable for static hosting without a build step, and open locally without needing a server.

Use `PRODUCT.md` and the seed `DESIGN.md` as required design context. The first pass should already aim for the impeccable direction: brand register, "The Toast at the Good Table", restrained warm base, royal-green pop-out accents, single warm sans typography, and cheeky copy over a sincere heartfelt well done.

## Acceptance criteria

- [ ] The site is a single-page static HTML/CSS experience with no build step; JavaScript is only used if it adds optional enhancement.
- [ ] The page does not fetch the canonical CSV at runtime; CSV-derived values are hard-coded into the static page.
- [ ] The hero section leads with Jez’s headline weight loss achievement.
- [ ] Basic stats such as starting weight, latest/final weight, total lost, and journey duration are displayed as hard-coded CSV-derived values.
- [ ] Copy uses Jez as the canonical display name and stays celebratory, respectful, mate-to-mate, and aligned with `PRODUCT.md`.
- [ ] The page uses the seed `DESIGN.md` direction: restrained warm base, royal-green accent moments, and a single warm sans approach.
- [ ] The page avoids gym bro aesthetics, clinical dashboard framing, childish party styling, and overly corny or cheesy copy.
- [ ] The page has a mobile-first layout and remains readable on desktop.

## Blocked by

- 001-extract-jezs-weight-data-into-canonical-csv
