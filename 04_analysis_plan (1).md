# Analysis Plan

## Questions
1. How did the overall youth (ages 15–24) unemployment rate in Pakistan change between LFS 2020-21 and LFS 2024-25?
2. How did youth unemployment and labour force participation shift separately for young men and young women, and what happened to the gender gap?
3. Can the 2024-25 microdata CSV (`lfs_2024_25_cleaned.csv`) reproduce the published 13th ICLS youth unemployment rates within a pre-set tolerance of ±0.5 percentage points?

## Planned steps
1. Load `lfs_2024_25_cleaned.csv` and `published_tables_verified.csv` in `analysis_notebook.ipynb` and verify dimensions, data types, duplicate keys, and positive survey weights.
2. Build **Table T1** summarizing unweighted youth sample counts (`59,491`) and weighted population estimates (`46.3 million`) by sex.
3. Verify **Table T2** containing the 12 published 13th ICLS values from PBS Table 9.5 (unemployment) and Table 3.15 (participation).
4. Run the **13th vs. 19th ICLS reconciliation test** (Path A vs. Path B decision rule with ±0.5 pp tolerance) to confirm whether CSV-derived rates match published 13th ICLS rates.
5. Compute **Table T3** (`results_tables.csv`) with percentage-point (`pp`) changes, relative percentage changes, female-minus-male unemployment gaps, and male-minus-female participation gaps.
6. Generate four publication-ready visuals (`C1` grouped bar chart of unemployment by sex, `C2` percentage-point change bar chart, `C3` participation by sex bar chart, and `C4` side-by-side heatmaps).
7. Define illustrative, data-anchored policy targets (non-predictive goals) and link recommendations to specific institutional actors and indicators.

## Interpretation rules
- Report all differences between rates in **percentage points (pp)** rather than percentages.
- Never mix **13th ICLS** published rates with **19th ICLS** microdata calculations.
- Compare **two cross-sectional survey rounds only**—do not describe results as an annual multi-year series or forecast.
- State associations and group differences without making unsupported causal claims.
- Interpret the narrowing unemployment gender gap (`4.4 pp` to `0.9 pp`) alongside rising male unemployment (`+2.3 pp`) and low female participation (`23.3%`).
