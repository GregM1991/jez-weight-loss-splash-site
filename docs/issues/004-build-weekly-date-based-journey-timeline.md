# Build the weekly date-based journey timeline

## What to build

Turn Jez’s processed daily weight data into a readable date-based timeline. The timeline should avoid daily-entry overload by using weekly entries, while adding monthly callouts, milestones, and fun data points along the line. Timeline entries and milestone values should be precomputed from the canonical CSV and hard-coded into the static page. It should feel like playful storytelling rather than a clinical analytics report.

Use `PRODUCT.md` and `DESIGN.md` as design guardrails. The timeline is the signature component in the seed design system: it should reveal weekly moments with elegant responsive motion, milestone emphasis, clear date anchoring, and a sincere-but-cheeky tone.

## Acceptance criteria

- [ ] The timeline is chronological and date-based.
- [ ] Daily data is reduced into readable weekly entries during one-off processing.
- [ ] Monthly callouts are included where the data supports useful or fun observations.
- [ ] Milestones such as notable kg-loss thresholds or new lows are derived from processed data where practical and embedded as hard-coded page content.
- [ ] Timeline copy stays celebratory and respectful, with humour supporting the achievement rather than mocking Jez.
- [ ] Timeline motion follows the `DESIGN.md` direction: elegant responsive reveals that clarify progress and pacing, with reduced-motion safety.
- [ ] Timeline accents use royal-green pop-out moments for milestones without becoming gym bro, cheesy, or confetti-heavy.
- [ ] The timeline remains readable on mobile and does not require filters or complex controls.

## Blocked by

- 001-extract-jezs-weight-data-into-canonical-csv
- 003-add-processed-journey-insights-and-weight-over-time-chart
