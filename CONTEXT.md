# Weight Loss Splash Site

A short-lived celebratory splash site documenting a friend's weight loss journey through timeline storytelling, callouts, and playful data visualisation.

## Language

**Jez**:
The friend whose weight loss journey the site celebrates. Use Jez as the canonical display name, with playful titles reserved for headings and callouts.
_Avoid_: Jeremy, anonymised subject, generic participant

**Journey**:
Jez's overall weight loss story across the recorded period, represented through spreadsheet-derived data rather than progress photos. The site should celebrate weight changes, milestones, visible effort, and progress over time using data-led storytelling.
_Avoid_: Transformation as a gimmick, before/after spectacle, progress photo gallery

**Tone**:
Celebratory, warm, and mate-to-mate without body-shaming or humiliation. Humour is welcome when it supports the achievement rather than mocking the person. Copy should have a polished first pass while remaining easy to edit for tone changes; no mandatory in-jokes are required.
_Avoid_: Roast, ridicule, shame

**Weight data**:
The recorded daily weight measurements shared by the friend as part of his journey, expressed in kilograms only. The image screenshots are only source material for extracting this data into CSV files; once CSVs exist, the CSVs are canonical and the images are not part of the site experience. Extracted values should be sanity-checked for ordering, row counts, min/max ranges, and obvious outliers; no reusable extraction pipeline is required.
_Avoid_: Sensitive medical record, private health file, screenshot artefact, runtime OCR source, pounds, stone

**Calorie restriction**:
Jez's stated daily intake target of 1800 calories during the journey. It may be mentioned as context for the discipline involved, but the site should not frame it as diet advice or include a formal disclaimer.
_Avoid_: Diet plan, recommendation, nutrition guidance, disclaimer copy

**Achievement-first story**:
The page narrative that opens with the headline weight loss achievement before walking through the journey chronologically. After the hero, the main scroll should be a date-based timeline with weekly entries, plus monthly callouts, milestones, and fun data points placed along the line. The page should end with a short celebratory closing section that reinforces the final achievement.
_Avoid_: Slow reveal, report-style chronology, abstract chapter-only structure, daily-entry timeline, abrupt ending

**Playful storytelling**:
A presentation style that uses scrollable chapters, celebratory copy, visual callouts, and simple data visualisations to make the journey feel fun and memorable. Data should remain accurate, but the experience should feel like a tribute rather than an analytics dashboard. Core visualisations are the total-lost hero stat, weight-over-time line chart, milestone markers, and a small set of fun insight cards. Interactivity should stay light: scroll, chart tooltips, reveal animations, and animated counters are enough. The visual style should be premium/minimal overall, with tasteful playful or party accents.
_Avoid_: Polished dashboard, clinical report, novelty-only page, filter-heavy analytics tool, childish party theme, aggressive gym aesthetic

**Shareable static site**:
A no-build HTML, CSS, and JavaScript site intended to be hosted temporarily through Netlify Drop, while remaining compatible with GitHub Pages as a fallback. Lightweight CDN libraries such as Chart.js are acceptable when they speed up visualisation work, but frameworks, bundlers, and npm workflows are outside the intended shape. The experience is a single-page scroll, mobile-first because it will mostly be shared through a link to friends; the owner will manually test mobile rendering. The site should prioritise same-day shippability over perfection.
_Avoid_: App deployment, backend service, build pipeline, framework app, desktop-only page, over-engineered production app, multi-page site

**Example dialogue**:
Dev: “Should we hide exact weights?”
Domain expert: “No, he’s been openly sharing daily weights with us. The important thing is that the site celebrates the journey rather than making him the butt of the joke.”
Dev: “So the tone can be funny, but the achievement is always treated with respect.”
Domain expert: “Exactly.”
