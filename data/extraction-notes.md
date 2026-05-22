# Jez Weight Data Extraction Notes

## Outputs

- `jez-weight-data.csv` is the canonical daily CSV for the site. It includes all visible dated daily rows from the screenshots with columns: `date`, `calories`, `protein_g`, `weight_kg`.
- `jez-weekly-averages.csv` captures the visible weekly average rows for calories and protein where present.

## Source handling

The three JPEG screenshots in this folder were used only as extraction material. The user-facing site should read the CSV data, not render the screenshots.

## Validation summary

- Daily rows extracted: 130
- Date range: 2026-01-13 to 2026-05-22 inclusive
- Chronological ordering: pass
- Duplicate dates: none
- Date gaps: none across extracted daily rows
- Weight entries extracted: 20
- Weight range: 109.85 kg down to 88.3 kg
- Total recorded loss: 21.55 kg
- Weight trend: monotonically decreasing across visible weight entries
- Missing daily calories/protein: 1 row, 2026-05-22, where only the visible weight value was populated

## Extraction notes

- Dates without an explicit year in the screenshots were normalised to 2026, matching the visible starting rows.
- The OCR read 2026-05-02 and 2026-05-03 as April dates in the third screenshot; these were corrected to May because they appear between 2026-05-01 and 2026-05-04 in the visible spreadsheet sequence.
- A few protein values are unusually low but were kept as visible/OCR-derived values because this issue's canonical requirement is weight data, and the weight entries passed sanity checks. Suspect low protein rows are 2026-01-30, 2026-02-15, 2026-04-18, and 2026-05-17.
