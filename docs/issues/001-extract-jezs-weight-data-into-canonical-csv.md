# Extract Jez’s weight data into canonical CSV

## What to build

Extract all visible spreadsheet-derived weight data from the three source images into canonical CSV files. The CSVs should become the source of truth for the site, with all weights expressed in kilograms only. The extraction should be sanity-checked for obvious errors before any site work depends on it.

## Acceptance criteria

- [ ] All visible relevant weight data from the three source images is represented in CSV form.
- [ ] CSV data uses kilograms only and includes usable date and weight fields.
- [ ] Extracted data is sanity-checked for row counts, chronological ordering, missing values, duplicate dates, numeric weights, min/max ranges, and obvious outliers.
- [ ] The source images are treated as extraction material only, not as user-facing site assets.

## Blocked by

None - can start immediately
