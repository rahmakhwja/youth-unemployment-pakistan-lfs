# youth-unemployment-pakistan-lfs

# Youth Unemployment in Pakistan: Shifts and Gender Gaps (2020-21 vs. 2024-25)

**Team Members:**
* **Abdullah Kashif** — Team Lead
* **Muhammad Sameed Khalid** — Spokesperson
* **Khawaja Ayaan**
* **Rahma Khawaja**

**Institution:** Institute of Business Administration (IBA), Karachi  
**Main Question:** How did youth (ages 15–24) unemployment in Pakistan change between LFS 2020-21 and LFS 2024-25, and are young men and women affected differently?

---

## 1. Team Contributions

* **Abdullah Kashif (Team Lead):** Managed overall team coordination, cleaned and validated the PBS LFS 2024-25 microdata (`lfs_2024_25_cleaned.csv`), ran the 13th vs. 19th ICLS reconciliation checks, and built the Python analysis notebook (`analysis_notebook.ipynb`).
* **Muhammad Sameed Khalid (Spokesperson):** Coordinated project scope alignment with the instructor, reviewed findings for accuracy, and led the group presentation delivery.
* **Khawaja Ayaan:** Computed the group comparisons across survey rounds, generated the verified summary tables, and produced the final charts (`C1`–`C4`) for the poster.
* **Rahma Khawaja:** Synthesized the key findings, drafted and finalized the six-box poster layout and text, checked all deliverables for scope and wording compliance, and compiled the `README.md` and submission repository.

---

## 2. Key Findings

All published rates follow the **13th International Conference of Labour Statisticians (ICLS)** framework from the Pakistan Bureau of Statistics (PBS) *Labour Force Survey (LFS) 2024-25* (Table 9.5, p. 108; Table 3.15, p. 33).

1. **Overall Youth Unemployment Rose:**  
   The youth (ages 15–24) unemployment rate increased from **11.1%** in 2020-21 to **12.5%** in 2024-25—an increase of **+1.4 percentage points** (+12.6% relative rise). In 2024-25, the 15–24 age bracket recorded the highest unemployment rate of any age group in Pakistan.

2. **Diverging Shifts by Sex:**  
   * **Young Men (15–24):** Unemployment rose from **10.0%** in 2020-21 to **12.3%** in 2024-25 (**+2.3 percentage points**, or +23.0% relative rise).
   * **Young Women (15–24):** Unemployment fell from **14.4%** in 2020-21 to **13.2%** in 2024-25 (**−1.2 percentage points**).

3. **The Gender Gap Narrowed Because Male Joblessness Rose—Not Because Conditions Improved Broadly:**  
   The female-minus-male youth unemployment gap narrowed from **4.4 percentage points** in 2020-21 to **0.9 percentage points** in 2024-25. Because this convergence was driven by rising male unemployment alongside falling female unemployment, a smaller gap does not indicate overall improvement in the youth labour market. *(Note: A 0.9 percentage-point difference lies close to survey sampling variance and should be interpreted cautiously.)*

4. **Modest Labour Force Participation Gains:**  
   Youth labour force participation rose from **43.8%** in 2020-21 to **45.5%** in 2024-25 (+1.7 percentage points overall), increasing from **64.7% to 65.7%** (+1.0 percentage points) for young men and from **21.9% to 23.3%** (+1.4 percentage points) for young women.

5. **Low Female Participation Shapes the Unemployment Base:**  
   In 2024-25, only **23.3%** of young women were in the labour force compared to **65.7%** of young men (~2.8 times as many; a **42.4 percentage-point** gap, virtually unchanged from 42.8 percentage points in 2020-21). Because far fewer young women participate in the labour force, the female unemployment rate describes a much smaller active group.

6. **Microdata Framework Separation (13th vs. 19th ICLS):**  
   The 2024-25 person-level microdata (`lfs_2024_25_cleaned.csv`, containing **325,445** total person records and **59,491** sampled youth aged 15–24) matches PBS’s **19th ICLS** employed total (77.2 million vs. 79.7 million under 13th ICLS) and omits an availability-to-start-work flag. Accordingly, all reported rates come strictly from the published 13th ICLS tables, while the CSV is used for sample and population checks only.

---

## 3. Source Notes & Data Limits

### Primary Data Sources
* **Published Statistical Tables:** Pakistan Bureau of Statistics (PBS), *Pakistan Labour Force Survey 2024-25 (Annual Report)*:
  * **Table 9.5 (p. 108):** Youth (15–24) unemployment rates by sex for 2020-21 and 2024-25 (13th ICLS framework).
  * **Table 3.15 (p. 33):** Youth (15–24) refined labour force participation rates by sex for 2020-21 and 2024-25 (13th ICLS framework).
  * **Table 9.4 (p. 107), Executive Summary (pp. VII–VIII), & Definitions (pp. VI, 12):** Used to verify 13th vs. 19th ICLS definitions and benchmark totals.
* **Microdata File:** PBS LFS 2024-25 microdata (`lfs_2024_25_cleaned.csv`, 325,445 rows, 43 columns; covering 53,974 households surveyed from July 2024 to June 2025).

### Data Quality & Verification Checks
* Zero duplicate person records verified across household and person identifiers (`psu_code`, `hh_no`, `person_no`).
* All survey weights verified as strictly positive.
* Four provinces represented in the microdata (Punjab, Sindh, Khyber Pakhtunkhwa, Balochistan; Islamabad is not separated).
* Malformed text entries in the unused literacy column (`can_read_write`) were documented and left unaltered.

### Data Limits
1. **Two Survey Rounds Only:** Compares two cross-sectional survey snapshots (2020-21 and 2024-25), not a yearly series or a future prediction.
2. **No Causal Claims:** Observational survey tables capture group-level differences and associations across rounds, not the underlying causes of those shifts.
3. **Questionnaire & Definition Revision:** The 2024-25 LFS shifted to the 19th ICLS framework (which excludes 2.48 million own-use producers counted under the 13th ICLS). Mixing 19th ICLS microdata rates with 13th ICLS historical rates would be invalid, so published 13th ICLS recalculated tables are used throughout.
4. **Sampling Variance:** Survey estimates carry sampling error, and PBS publishes standard errors for overall rates rather than disaggregated youth-by-sex rates—meaning small differences (such as 0.9 percentage points) require cautious interpretation.

---

## 4. Note on GenAI Use

Generative AI tools (**Claude** by Anthropic, **ChatGPT**, and **Gemini**) were used strictly as assistive aids—to help structure Python scripts (`analysis_notebook.ipynb`)  and review text against project scope guidelines. Rather than relying on AI for answers, every output was treated as a draft requiring careful verification.

All published statistics were manually cross-checked against the official PBS *Labour Force Survey 2024-25* report, every line of notebook output was inspected by the group, and every number on the poster traces back to a primary source.

---

## 5. Repository Structure

* `poster.pdf` / `poster.png` — Final six-box research poster.
* `lfs_2024_25_cleaned.csv` — Cleaned PBS LFS 2024-25 person-level microdata used for sample verification.
* `analysis_notebook.ipynb` — Python notebook verifying all published PBS numbers, running microdata reconciliation checks, and generating all poster figures.
* `sample_counts_youth` — Unweighted and weighted sample count verification table for youth aged 15–24.
* `results_tables` — Computed summary tables comparing youth unemployment and participation rates across survey rounds and sex.
* `published_tables_verified` — Verified benchmark figures extracted from PBS LFS 2024-25 (Tables 9.5 and 3.15).
* `README.md` — Project overview, team contributions, key findings, source notes, data limits, and GenAI disclosure.

