# Data Quality Log

## Files inspected
1. `lfs_2024_25_cleaned.csv` — 325,445 person rows and 43 columns (59,491 youth aged 15–24: 31,421 male and 28,070 female).
2. `published_tables_verified.csv` — 12 rows covering Total, Male, and Female youth rates for 2020-21 and 2024-25 across Tables 9.5 and 3.15.

## Checks and results
| Check | Method / rule | Result | Decision |
|---|---|---|---|
| Row and column count | Inspect `df.shape` | 325,445 rows, 43 columns | Recorded |
| Missing values | Count nulls via `df.isna().sum()` | Structural nulls in employment/earnings fields for children and inactive persons (`employment_status` non-null: 99,785) | Expected skip-pattern; no imputation performed |
| Duplicate person records | Check uniqueness of `['psu_code', 'hh_no', 'person_no']` | 0 duplicate person records | Accepted; no rows dropped |
| Survey weights | Verify `(df['weight'] > 0).all()` | `True` (all 325,445 weights strictly positive; min 87.8, max 3079.9) | Accepted |
| Age plausibility | Check `df['age'].min()` and `max()` | `0` to `99` years; 59,491 records in youth bracket `15`–`24` | Accepted |
| Geographic & time coverage | Inspect unique `province` and `quarter` values | 4 provinces (`Balochistan`, `KP`, `Punjab`, `Sindh`); 4 quarters (`1`–`4`) | Recorded (Islamabad not separated) |
| Unused field formatting | Inspect `can_read_write` value counts | Malformed text (`Yes' 2'No`: 170,233; `2.0`: 106,551; `NaN`: 48,661) | Logged and left untouched since field is unused |
| Framework reconciliation | Compare CSV weighted employed (10+) and youth unemployment against PBS tables | CSV employed (10+) = 77.2M (matches 19th ICLS, not 13th ICLS 79.7M); CSV lacks availability-to-work flag, yielding 14.0% youth unemployment vs. 12.5% in Table 9.5 | **Path B selected:** Use published 13th ICLS tables for all rates; use CSV for sample counts only |

## Cleaning decisions
No records were altered, imputed, or artificially adjusted to force a reconciliation match. Documenting the 13th vs. 19th ICLS questionnaire difference and preserving raw values ensures complete analytical integrity.

## Remaining concerns
- The 2024-25 microdata uses the 19th ICLS definition (which excludes 2.48 million own-use producers counted under the 13th ICLS), preventing direct rate calculation from the CSV for 2020-21 comparison.
- PBS publishes sampling standard errors for overall national rates rather than disaggregated youth-by-sex brackets, so narrow gaps (such as 0.9 percentage points) must be interpreted cautiously.
