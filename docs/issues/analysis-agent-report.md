# Agent Report: Weight Data Analysis Insights

## Summary

Analyzed the canonical CSVs from issue 001 and produced both structured and human-readable analysis outputs for the Jez weight loss splash site. The outputs distinguish sparse populated weight-entry metrics from daily tracking-row metrics so the site can avoid implying daily weights where none were recorded.

## Files created

- `data/analysis-summary.json`
  - Structured metrics for implementation use.
  - Includes data basis, headline metrics, milestones, weigh-in segments, tracking stats, nutrition summaries, monthly summaries, weekly summaries, and fun callouts.
- `data/analysis-report.md`
  - Human-readable analysis and recommended splash-site callouts/headlines.
- `data/timeline-insights.json`
  - Structured story arc, milestone callouts, monthly callouts, and weekly timeline entries for the scroll timeline.

## Key findings

- Daily tracking rows: 130 consecutive calendar days from 2026-01-13 to 2026-05-22.
- Populated weight entries: 20 sparse weigh-ins.
- Starting weight: 109.85 kg.
- Latest recorded weight: 88.3 kg.
- Total recorded loss: 21.55 kg.
- Starting body weight lost: 19.6%.
- Duration from first to latest weigh-in: 130 days / 18.6 weeks.
- Average loss pace: 1.16 kg/week.
- Every populated weigh-in was a new low.
- Milestones reached:
  - 5 kg down on 2026-02-02.
  - 10 kg down on 2026-03-02.
  - 15 kg down on 2026-03-30.
  - 20 kg down on 2026-05-11.
- Biggest weigh-in-to-weigh-in drop: 2.45 kg from 2026-01-13 to 2026-01-19.
- Calories logged: 129 days.
- Average calories: 1884.9 per logged day.
- Days at or under 1800 calories: 63 of 129, or 48.8%.
- Average protein: 145.6 g per logged day, but protein values include known suspect OCR/truncation rows.

## Recommended splash-site callouts

- “21.55 kg down in 130 days.”
- “109.85 kg to 88.3 kg: a proper shift.”
- “130 days tracked. 21.55 kg gone. Absolute commitment.”
- “20 weigh-ins, every one a new low.”
- “About 22 one-kilo bags of potatoes gone.”
- “5 kg, 10 kg, 15 kg, and 20 kg milestones all hit.”

## Validation performed

- Parsed both generated JSON outputs with `python3 -m json.tool` successfully.
- Confirmed source CSV metrics align with issue 001 report: 130 daily rows, 20 populated weight entries, 109.85 kg to 88.3 kg, 21.55 kg total loss.
- Checked calculations are split by basis:
  - Weight-loss metrics use populated weigh-in rows only.
  - Tracking, calorie, and protein metrics use daily rows where fields are present.

## Notes and risks

- Weight entries are sparse, not daily. Charts and timeline copy should not imply interpolated daily weights unless interpolation is visually explicit.
- Protein callouts should be used cautiously because extraction notes identify suspect low OCR/truncation rows.
- The calorie target was 1800/day, but the extracted average is above 1800; frame this neutrally if used, e.g. “logged against an 1800 target,” not as compliance judgement.
- No website implementation was performed.
