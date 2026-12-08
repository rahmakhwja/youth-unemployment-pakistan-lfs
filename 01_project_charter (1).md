# Project Charter

## Team and project
- **Project title:** Youth Unemployment in Pakistan: Shifts and Gender Gaps (2020-21 vs. 2024-25)
- **Team members:** Abdullah Kashif (Team Lead); Muhammad Sameed Khalid (Spokesperson); Khawaja Ayaan; Rahma Khawaja
- **Course:** Introduction to Computer Applications — Python Data Analytics
- **Institution:** Institute of Business Administration (IBA), Karachi
- **Status:** Completed

## Problem and research question
Youth aged 15–24 recorded the highest unemployment rate (12.5%) of any age group in Pakistan in 2024-25. Understanding how youth employment indicators shifted between survey rounds—and how outcomes differ by sex—is essential for designing targeted workforce policies. Our research question is:

> How did youth (15–24) unemployment in Pakistan differ between LFS 2020-21 and LFS 2024-25, and are young men and women affected differently?

## Objectives
1. Inspect and validate the PBS Labour Force Survey 2024-25 person-level microdata (`lfs_2024_25_cleaned.csv`) using pandas.
2. Perform a reconciliation test between microdata-derived rates and official published PBS 13th ICLS figures (`published_tables_verified.csv`).
3. Quantify percentage-point shifts and gender gaps in youth unemployment (Table 9.5) and labour force participation (Table 3.15) between 2020-21 and 2024-25.
4. Produce clear, properly labeled charts (`C1`–`C4`) and summarize findings on a six-box research poster.
5. Document all data limits, source notes, and GenAI verification checks transparently.

## Scope
**Included:** Two PBS Labour Force Survey rounds (2020-21 and 2024-25); youth aged 15–24; disaggregated comparisons by sex (Total, Male, Female); 13th ICLS standard indicators; descriptive and diagnostic analytics; illustrative policy targets.  
**Excluded:** Annual multi-year series or forecasting models; causal claims; mixing 19th ICLS microdata rates with 13th ICLS historical rates.

## Deliverables
- Reproducible Jupyter notebook (`analysis_notebook.ipynb`)
- Cleaned dataset (`lfs_2024_25_cleaned.csv`) and verified summary tables (`published_tables_verified.csv`, `results_tables.csv`, `sample_counts_youth_2024_25.csv`)
- Project documentation (`README.md`, numbered project logs `01`–`08`, and standalone reflection)
- Six-box research poster (`poster.pdf` / `poster.png`) and class presentation

## Team responsibilities
| Role / Member | Responsibility |
|---|---|
| Abdullah Kashif (Team Lead) | Organizes team coordination, cleans and validates `lfs_2024_25_cleaned.csv`, executes reconciliation checks, and maintains `analysis_notebook.ipynb` |
| Muhammad Sameed Khalid (Spokesperson) | Aligns scope rules with the instructor, verifies findings, and leads presentation delivery |
| Khawaja Ayaan | Computes cross-round comparisons, builds verified summary tables, and generates charts `C1`–`C4` |
| Rahma Khawaja | Synthesizes key findings, drafts and finalizes the six-box poster layout and text, audits wording against scope rules, and compiles repository documentation |

All members reviewed the final claims, visuals, and code.

## Milestones
| Phase | Milestone | Completion evidence |
|---|---|---|
| 1 | Question, scope, and data plan | Charter and scope rules confirmed |
| 2 | Data loaded, checked, and reconciled | Data-quality log and 13th vs. 19th ICLS reconciliation completed |
| 3 | Descriptive and diagnostic analysis | Verified summary tables (`T1`–`T3`, `results_tables.csv`) |
| 4 | Visualizations and interpretation | Four labeled charts (`C1`–`C4`) generated |
| 5 | Poster layout and written documentation | Six-box poster, `README.md`, and logs audited |
| 6 | Final submission and presentation | GitHub repository, LMS files, and Assertion-Evidence presentation |

## Success criteria
- All displayed values trace directly to official PBS tables or verified notebook calculations.
- Charts include clear titles, units (percentage points vs. percent), and source lines.
- Findings distinguish observed differences from causal claims.
- Limitations (two survey rounds only, 13th vs. 19th ICLS separation, sampling variance) are stated explicitly.
- Every team member can explain the methodology and core findings.
