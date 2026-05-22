# PRD: Jez Weight Loss Splash Site

## Problem Statement

The user wants to celebrate Jez's weight loss journey with a short-lived, shareable splash site for friends. The current source material is three spreadsheet screenshots containing Jez's weight data, but screenshots are not suitable for building charts, milestones, or a clean mobile-first storytelling experience.

The site needs to turn Jez's spreadsheet-derived weight data into an achievement-first, single-page scroll experience that feels premium/minimal with tasteful playful accents. It should celebrate the scale of the journey without body-shaming, over-medicalising, or becoming a clinical analytics dashboard.

## Solution

Build a no-build, static HTML/CSS/JavaScript site that can be hosted through Netlify Drop and remain compatible with GitHub Pages as a fallback.

The implementation will extract all visible spreadsheet data from the three source images into canonical CSV files. The site will load those CSVs, calculate headline stats and milestones, and present Jez's journey as a mobile-first, single-page scroll experience:

- A hero section that leads with the headline achievement.
- A weight-over-time chart using kilograms only.
- Insight cards for total loss, duration, consistency, and standout changes.
- A date-based weekly timeline with monthly callouts, milestones, and fun data points.
- A short celebratory closing section.

The tone should be warm, celebratory, mate-to-mate, and respectful. Humour is allowed only where it supports the achievement rather than mocking Jez. The 1800 calorie daily restriction may be mentioned as context for the discipline involved, but the page should not frame itself as health advice or include a formal disclaimer.

The implementation should use the impeccable context files as design guardrails:

- `PRODUCT.md` defines the strategic brand register, audience, anti-references, tone, and accessibility principles.
- `DESIGN.md` defines the seed visual system: **"The Toast at the Good Table"**, a restrained warm base, royal-green pop-out accent moments, single warm sans typography, responsive timeline motion, and the explicit ban on gym bro, clinical dashboard, corny, or cheesy party styling.
- Once real HTML/CSS exists, `impeccable document` should be re-run to replace the seed visual notes with extracted production tokens and component patterns.

## User Stories

1. As the site owner, I want the three spreadsheet screenshots converted into CSV data, so that the site can render real charts and insights instead of relying on images.
2. As the site owner, I want the CSVs to become the canonical weight data source, so that the original images can be discarded after extraction.
3. As the site owner, I want all weights shown in kilograms only, so that the site stays simple and consistent.
4. As the site owner, I want extracted values sanity-checked, so that obvious OCR or transcription mistakes do not make it into the final page.
5. As the site owner, I want the site to open with Jez's headline achievement, so that visitors immediately understand what is being celebrated.
6. As a friend viewing the page, I want to quickly see how much weight Jez lost, so that the scale of the achievement is obvious.
7. As a friend viewing the page, I want to see Jez's weight trend over time, so that I can understand the journey visually.
8. As a friend viewing the page, I want the timeline to be date-based, so that the story is easy to follow chronologically.
9. As a friend viewing the page, I want weekly timeline entries rather than every daily measurement, so that the page remains readable.
10. As a friend viewing the page, I want monthly callouts and milestones, so that standout moments are easy to notice.
11. As a friend viewing the page, I want fun data points along the timeline, so that the experience feels playful rather than clinical.
12. As the site owner, I want the page to celebrate Jez without mocking him, so that the tone matches the intent of the project.
13. As Jez's friend, I want the copy to feel mate-to-mate, so that the page feels personal rather than corporate.
14. As the site owner, I want polished first-pass copy, so that the page feels complete even before final copy tweaks.
15. As the site owner, I want copy to remain easy to edit, so that tone and jokes can be adjusted quickly.
16. As a mobile viewer, I want the page to be mobile-first, so that it works well when shared in a group chat.
17. As a desktop viewer, I want the page to still look polished on a larger screen, so that it does not feel like a phone-only prototype.
18. As the site owner, I want the site to follow the `PRODUCT.md` and `DESIGN.md` guardrails, so that implementation stays aligned with the agreed brand register and visual direction.
19. As the site owner, I want the site to use a premium/minimal visual style, so that the achievement feels tasteful.
20. As the site owner, I want a restrained warm base with bold royal-green pop-out moments, so that celebration feels polished rather than gym-like or cheesy.
21. As the site owner, I want tasteful playful or party accents, so that the page feels celebratory without becoming childish.
22. As a visitor, I want animated counters or reveal moments, so that the page feels alive without requiring complex interaction.
23. As a visitor, I want chart tooltips where practical, so that I can inspect data points without needing extra controls.
24. As the site owner, I want the site to avoid filters, dashboards, and complex controls, so that it remains a simple scroll experience.
25. As the site owner, I want the site to mention the 1800 calorie restriction only as context, so that it acknowledges the discipline without becoming diet advice.
26. As the site owner, I want no formal health disclaimer, so that the page keeps its informal celebratory tone.
27. As the site owner, I want no progress photo gallery, so that the story stays spreadsheet/data-led.
28. As a visitor, I want the site to end with a short congratulations section, so that the page has a satisfying emotional close.
29. As the site owner, I want the project to use plain HTML, CSS, and JavaScript, so that it can be deployed quickly with no build process.
30. As the site owner, I want Netlify Drop compatibility, so that I can get a shareable URL quickly.
31. As the site owner, I want GitHub Pages compatibility as a fallback, so that hosting does not depend on one free provider.
32. As the site owner, I want relative paths and static assets only, so that the site works across static hosts.
33. As the site owner, I want lightweight CDN libraries allowed where useful, so that charts can be built quickly without a framework.
34. As the site owner, I want no npm, framework, bundler, backend, or app deployment workflow, so that the site remains throwaway and same-day shippable.
35. As the implementer, I want reusable data calculation functions, so that stats, milestones, and timeline entries are derived consistently from the CSV.
36. As the implementer, I want data rendering separated from visual styling, so that calculations can be tested or inspected without changing the UI.
37. As the site owner, I want the final site to be manually testable on mobile, so that I can verify the shared experience before sending it to mates.

## Implementation Decisions

- The product experience will be a single-page scroll, not a multi-page site.
- The site will be static and no-build: HTML, CSS, and JavaScript only.
- Netlify Drop is the primary hosting target; GitHub Pages compatibility is the fallback.
- All asset and data references should use relative paths suitable for static hosting.
- CSV files are the canonical source for weight data after extraction.
- The source images are only temporary extraction material and should not be part of the user-facing site experience.
- No reusable OCR or extraction pipeline is required. Manual or assisted extraction is acceptable as long as the final CSVs are sanity-checked.
- All displayed weight values use kilograms only.
- The implementation should derive core metrics from CSV data, including starting weight, latest/final weight, total lost, date range, milestone dates, and timeline summaries.
- The main data-processing module should be a deep module with a small interface: ingest rows, normalise dates/weights, validate ordering, and return computed stats, chart points, milestones, weekly timeline entries, and monthly callouts.
- The timeline module should consume processed data and produce a weekly date-based story with selected milestones and fun callouts, avoiding daily-entry overload.
- The chart module should render a weight-over-time line chart from the processed data. Chart.js via CDN is acceptable if it speeds delivery.
- The copy/content layer should keep first-pass copy easy to find and edit, either in clear markup sections or a small JavaScript configuration object.
- `PRODUCT.md` is the source of truth for strategic design intent: brand register, users, tone, anti-references, principles, and accessibility.
- `DESIGN.md` is the seed visual system until production CSS exists. It should guide implementation toward "The Toast at the Good Table": restrained warm base, royal-green pop-out accents, single warm sans typography, responsive timeline motion, and cheeky copy over a sincere heartfelt well done.
- The visual system should be premium/minimal with tasteful playful or party accents, not an aggressive gym aesthetic, clinical dashboard, childish party theme, or overly corny/cheesy tribute.
- Interactivity should remain light: scroll, chart tooltips, reveal-on-scroll, animated counters, and elegant timeline reveals are acceptable; filters and complex controls are not.
- The page should follow an achievement-first story: hero achievement, data visualisation and stats, weekly date-based timeline with callouts, then closing congratulations.
- Jez is the canonical display name. Playful titles may appear in headings and callouts.
- The 1800 calorie daily restriction may be referenced as context for discipline, not as guidance or a recommended diet.
- No formal health disclaimer should be included.
- No progress photos or before/after gallery should be included.
- Same-day shippability matters more than exhaustive polish or production-grade architecture.

## Testing Decisions

- Tests, if added, should focus on external behaviour and data outputs rather than DOM implementation details.
- The highest-value test target is the data-processing module because it can be deep, deterministic, and isolated from presentation.
- Data-processing tests should cover date parsing, weight parsing, chronological sorting, total loss calculation, min/max detection, milestone detection, weekly grouping, and monthly callout generation.
- CSV validation should check row count, date ordering, numeric weight values, duplicate dates, missing values, and obvious outliers.
- Timeline tests should verify that daily data is reduced into readable weekly entries and that milestones are placed on appropriate dates.
- Chart rendering does not need heavy automated testing; it is acceptable to manually verify that the expected points render because the chart library itself is external.
- Visual styling and responsive layout should be manually reviewed against `PRODUCT.md` and `DESIGN.md` rather than unit tested.
- The owner will manually test mobile rendering, including readability, chart fit, absence of horizontal scrolling, overall shareability, and whether the design avoids gym bro, clinical dashboard, corny, and cheesy party cues.
- There is no existing test prior art in the repository because the project currently contains only the domain glossary and source images.

## Out of Scope

- Building a backend, API, database, authentication, or deployment pipeline.
- Using a JavaScript framework, npm workflow, bundler, or generated app scaffold.
- Creating a reusable OCR or spreadsheet extraction pipeline.
- Keeping the original screenshots as part of the final user-facing site.
- Supporting pounds, stone, or unit toggles.
- Creating a clinical analytics dashboard with filters and complex controls.
- Creating multiple pages or routes.
- Adding progress photos, before/after images, or a photo gallery.
- Providing diet advice, nutrition guidance, or a formal health disclaimer.
- Publishing the PRD to GitHub or an issue tracker.
- Optimising for long-term maintainability beyond what is useful for a same-day, short-lived static site.

## Further Notes

- The repository currently contains the three source images and a domain glossary.
- The PRD should live in the repository documentation rather than being published to an issue tracker.
- The final page is expected to be shared temporarily with friends and only remain online for a day or two.
- The design should spend effort where it shows most: accurate extracted data, strong hero, readable chart, clear timeline, and celebratory closing copy.
- `PRODUCT.md` and `DESIGN.md` were created via impeccable teach/document and should be treated as required implementation context for design decisions.
- The current `DESIGN.md` is a seed because no site code exists yet. Re-run `impeccable document` after the first production HTML/CSS pass to capture real tokens and component patterns.
- The overall emotional target is: “look what this legend did,” not “weight analytics report.”
