# Agent Report: 001 Extract Jez’s weight data into canonical CSV

## Summary

Implemented the extraction slice. The spreadsheet screenshots in `data/` have been treated as source material only, and canonical CSV outputs have been written under `data/`.

## Files created

- `data/jez-weight-data.csv`
  - Canonical daily data for the site.
  - Columns: `date`, `calories`, `protein_g`, `weight_kg`.
  - Contains all visible dated daily rows from 2026-01-13 through 2026-05-22.
- `data/jez-weekly-averages.csv`
  - Captures visible weekly average rows for calories and protein.
- `data/extraction-notes.md`
  - Concise notes on extraction assumptions, validation, and known suspect non-weight values.

## Validation performed

- Daily row count: 130 rows.
- Date range: 2026-01-13 to 2026-05-22 inclusive.
- Chronological ordering: pass.
- Duplicate dates: none found.
- Date gaps: none across extracted daily rows.
- Numeric weight values: pass for all populated weight entries.
- Weight entries extracted: 20.
- Weight range: 109.85 kg max to 88.3 kg min.
- Total recorded loss: 21.55 kg.
- Weight trend: monotonically decreasing across visible weight entries.
- Missing values: 2026-05-22 has visible weight only; calories/protein are blank in the CSV.

## Notes and risks

- Dates without a visible year were normalised to 2026 based on the visible starting rows.
- OCR read 2026-05-02 and 2026-05-03 as April dates; these were corrected to May because they appear in sequence between 2026-05-01 and 2026-05-04.
- Some protein values appear unusually low and may be OCR/truncation artefacts: 2026-01-30, 2026-02-15, 2026-04-18, and 2026-05-17. They were preserved rather than guessed because the issue is primarily about canonical weight data, and all populated weight values passed sanity checks.

## Acceptance criteria status

- All visible relevant weight data represented in CSV form: complete.
- CSV data uses kilograms only and includes usable date and weight fields: complete.
- Sanity checks performed for row counts, chronological ordering, missing values, duplicate dates, numeric weights, min/max ranges, and obvious outliers: complete.
- Source images treated as extraction material only: complete.
