# Add processed journey insights and weight-over-time chart

## What to build

Add the data-processing layer and weight-over-time visualisation for Jez’s journey. The data-processing behaviour should take the canonical CSV rows, normalise them, derive reliable stats and chart points, and feed the page’s insight cards and line chart. The chart should remain simple, readable, kilograms-only, and aligned with `PRODUCT.md` and the seed `DESIGN.md`.

The chart and insights should support the impeccable direction: data-led celebration, not clinical dashboard. Use royal-green emphasis for meaningful progress or milestone highlights, with restrained warm neutrals for the surrounding surface.

## Acceptance criteria

- [ ] CSV rows are normalised into ordered date/weight records.
- [ ] Derived stats include starting weight, latest/final weight, total loss, date range, min/max weights, and useful journey summary values.
- [ ] A weight-over-time line chart renders from processed CSV data.
- [ ] Chart styling follows `DESIGN.md`: restrained warm base, royal-green progress emphasis, no harsh gym-green or dashboard-blue defaults.
- [ ] Chart labels/tooltips use kilograms only.
- [ ] Insight cards are populated from processed data rather than hard-coded values.
- [ ] Insight presentation avoids the generic hero-metric/card-grid feel where practical and keeps celebration tied to the real data.
- [ ] Data-processing behaviour is separated enough from rendering to be inspected or tested independently.

## Blocked by

- 001-extract-jezs-weight-data-into-canonical-csv
- 002-render-first-static-achievement-page-from-csv
