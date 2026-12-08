# Final Report: Youth Unemployment in Pakistan: Shifts and Gender Gaps (2020-21 vs. 2024-25)

**Team Members:**
* **Abdullah Kashif** — Team Lead
* **Muhammad Sameed Khalid** — Spokesperson
* **Khawaja Ayaan**
* **Rahma Khawaja**

**Institution:** Institute of Business Administration (IBA), Karachi

---

## 1. Main Question & Motivation
**Main Question:** How did youth (ages 15–24) unemployment in Pakistan change between the Pakistan Bureau of Statistics (PBS) *Labour Force Survey (LFS)* rounds of **2020-21** and **2024-25**, and are young men and young women affected differently?

**Why It Matters:** In 2024-25, young people aged 15–24 recorded the **highest unemployment rate (12.5%)** of any age bracket in Pakistan. Examining overall changes alongside sex-disaggregated unemployment and labour force participation rates clarifies who faces the sharpest job-entry pressures and prevents misinterpreting headline gender gaps.

---

## 2. Data Sources & Methodology
* **Published Benchmark Tables (13th ICLS Framework):**
  * **Table 9.5 (p. 108), PBS LFS 2024-25 Annual Report:** Youth (15–24) unemployment rates by sex for 2020-21 and 2024-25.
  * **Table 3.15 (p. 33), PBS LFS 2024-25 Annual Report:** Youth (15–24) refined labour force participation rates by sex for 2020-21 and 2024-25.
  * **Table 9.4 (p. 107), Executive Summary (pp. VII–VIII), & Definitions (pp. VI, 12):** Used for benchmark totals and 13th vs. 19th ICLS framework verification.
* **Microdata Verification (`lfs_2024_25_cleaned.csv`):**
  * Covers **53,974 households** surveyed from July 2024 to June 2025 (**325,445** total person records; **59,491** sampled youth aged 15–24: **28,070** female and **31,421** male).
  * **Framework Separation (Path B):** Because the 2024-25 microdata follows the **19th ICLS** standard (excluding 2.48 million own-use producers included under the 13th ICLS) and lacks an availability-to-start-work flag, CSV-derived rates run 1 to 3 percentage points higher than the 13th ICLS historical series. All reported rates come strictly from the published 13th ICLS tables; the CSV is used for sample counts and weighted population checks only.

---

## 3. Summary of Verified Results (13th ICLS)

| Indicator (Ages 15–24) | 2020-21 | 2024-25 | Change (Percentage Points) |
| :--- | :---: | :---: | :---: |
| **Total Youth Unemployment Rate** | 11.1% | 12.5% | **+1.4 pp** (+12.6% relative) |
| **Male Youth Unemployment Rate** | 10.0% | 12.3% | **+2.3 pp** (+23.0% relative) |
| **Female Youth Unemployment Rate** | 14.4% | 13.2% | **−1.2 pp** |
| **Female − Male Unemployment Gap** | 4.4 pp | 0.9 pp | **−3.5 pp** (narrowed) |
| **Total Youth Participation Rate (LFPR)** | 43.8% | 45.5% | **+1.7 pp** |
| **Male Youth Participation Rate (LFPR)** | 64.7% | 65.7% | **+1.0 pp** |
| **Female Youth Participation Rate (LFPR)** | 21.9% | 23.3% | **+1.4 pp** |
| **Male − Female Participation Gap** | 42.8 pp | 42.4 pp | **−0.4 pp** |

---

## 4. Key Findings & Interpretation
1. **Overall Youth Unemployment Increased:** Youth unemployment rose from **11.1%** in 2020-21 to **12.5%** in 2024-25 (**+1.4 percentage points**), making 15–24-year-olds the age group with the highest unemployment rate in Pakistan.
2. **Young Men Experienced the Sharpest Rise:** Male youth unemployment jumped from **10.0% to 12.3%** (**+2.3 percentage points**), while female youth unemployment edged down from **14.4% to 13.2%** (**−1.2 percentage points**).
3. **A Narrowing Gender Gap Does Not Mean Broad Improvement:** The female-minus-male unemployment gap shrank from **4.4 to 0.9 percentage points** primarily because young men's unemployment worsened—not because job opportunities improved broadly across the youth labour market. Moreover, a 0.9 percentage-point difference lies close to survey sampling variance.
4. **Low Female Participation Shapes the Unemployment Base:** Only **23.3%** of young women participate in the labour force compared to **65.7%** of young men (~2.8 times as many; a **42.4 percentage-point** gap). Because far fewer young women are economically active, the female unemployment rate describes a much smaller group.
5. **No Forecast Model Applied:** Because the dataset compares two cross-sectional survey snapshots rather than a multi-year time series—and because 19th ICLS microdata cannot be mixed with 13th ICLS historical rates—no predictive forecasting model was built.

---

## 5. Recommendations & Illustrative Targets
1. **Target Youth Job Entry (Especially Young Men):** Expand paid apprenticeships and job-matching programs through **NAVTTC** and provincial labour departments nationwide, focusing on young men (rate up +2.3 percentage points) and young women (rate still above men at 13.2%).
   * *How We Will Know:* Monitor youth unemployment in the next PBS LFS round against illustrative goals of reducing male youth unemployment from **12.3% to 10.0%** and overall youth unemployment from **12.5% to 11.1%** (2020-21 levels).
2. **Address Barriers to Female Labour Force Entry:** Expand safe transport, skills training, and workplace inclusion initiatives via provincial labour, education, and skills departments for women aged 15–24.
   * *How We Will Know:* Track female youth participation in Table 3.15 against an illustrative goal of lifting female LFPR from **23.3% to 26.1%** (twice the +1.4 percentage-point gain recorded between rounds).
3. **Publish Disaggregated Youth Sampling Errors:** **PBS** should report sampling errors separately by sex for the 15–24 age bracket in future LFS reports (currently published only for the overall rate) so small gender gaps can be evaluated with precision.

---

## 6. Data Limits
* **Two Survey Rounds Only:** Compares 2020-21 and 2024-25 snapshots, not a yearly series or a forecast.
* **Observational Links Only:** Identifies group differences and associations across survey rounds, not causal mechanisms.
* **Sampling Error:** Survey estimates carry sampling variance; small gaps (~0.9 percentage points) require cautious interpretation.
