# Add processed journey insights and weight-over-time chart

## What to build

Add the data-processing output and weight-over-time visualisation for Jez’s journey. The one-off data-processing behaviour should take the canonical CSV rows, normalise them, derive reliable stats and chart points, and produce values that are hard-coded into the page’s insight cards and line chart. The chart should remain simple, readable, kilograms-only, and aligned with `PRODUCT.md` and the seed `DESIGN.md`.

The chart and insights should support the impeccable direction: data-led celebration, not clinical dashboard. Use royal-green emphasis for meaningful progress or milestone highlights, with restrained warm neutrals for the surrounding surface.

## Acceptance criteria

- [ ] CSV rows are normalised once into ordered date/weight records for calculation/verification.
- [ ] Derived stats include starting weight, latest/final weight, total loss, date range, min/max weights, and useful journey summary values.
- [ ] A weight-over-time line chart renders from hard-coded processed values, not runtime CSV fetching.
- [ ] Chart styling follows `DESIGN.md`: restrained warm base, royal-green progress emphasis, no harsh gym-green or dashboard-blue defaults.
- [ ] Chart labels/tooltips use kilograms only.
- [ ] Insight cards are populated with hard-coded values derived from the processed CSV.
- [ ] Insight presentation avoids the generic hero-metric/card-grid feel where practical and keeps celebration tied to the real data.
- [ ] Data-processing behaviour or notes are separated enough from rendering to be inspected independently and used to verify the embedded values.

## Blocked by

- 001-extract-jezs-weight-data-into-canonical-csv
- 002-render-first-static-achievement-page-from-csv
