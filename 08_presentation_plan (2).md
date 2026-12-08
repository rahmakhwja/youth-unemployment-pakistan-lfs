# Presentation Plan (Assertion-Evidence Format)

**Presenters:**
* **Abdullah Kashif** — Team Lead
* **Muhammad Sameed Khalid** — Spokesperson
* **Khawaja Ayaan**
* **Rahma Khawaja**

---

## Slide 1 — Title Slide
* **Title:** Youth Unemployment in Pakistan: Shifts and Gender Gaps (2020-21 vs. 2024-25)
* **Subtitle:** A Data Story from the Pakistan Bureau of Statistics (PBS) Labour Force Survey
* **Team:** Abdullah Kashif (Team Lead), Muhammad Sameed Khalid (Spokesperson), Khawaja Ayaan, Rahma Khawaja
* **Institution:** Institute of Business Administration (IBA), Karachi

## Slide 2 — Main Question & Context
* **Assertion (Headline):** Youth aged 15–24 face Pakistan's highest unemployment rate, making gender shifts between 2020-21 and 2024-25 critical to examine.
* **Evidence:** Highlight the **12.5%** youth unemployment rate in 2024-25 (highest of any age bracket) and define the two-round comparison (2020-21 vs. 2024-25) under the 13th ICLS framework.

## Slide 3 — Overall & Male Youth Unemployment
* **Assertion (Headline):** Overall youth unemployment rose by 1.4 percentage points, driven by a sharp jump among young men.
* **Evidence:** Display **Chart C1** (*Youth unemployment rate by sex*). State exact figures: Total `11.1% → 12.5%` (`+1.4 pp`), Male `10.0% → 12.3%` (`+2.3 pp`), Female `14.4% → 13.2%` (`−1.2 pp`).

## Slide 4 — Gender Gap & Participation Context
* **Assertion (Headline):** The gender gap narrowed because male joblessness worsened—while fewer than one in four young women are in the labour force.
* **Evidence:** Display **Chart C4** (*Side-by-side heatmaps*). Explain that the female-minus-male unemployment gap shrank from `4.4` to `0.9 percentage points` due to rising male unemployment, while female participation (`23.3%`) remains far below male participation (`65.7%`).

## Slide 5 — Data Discipline & Scope Check
* **Assertion (Headline):** Using published 13th ICLS tables avoids mixing definitions, while two survey rounds limit us to comparisons rather than forecasts.
* **Evidence:** Show that `lfs_2024_25_cleaned.csv` (`59,491` youth records) follows the **19th ICLS** (77.2M employed) and was used strictly for sample checks, never mixed with 13th ICLS rates.

## Slide 6 — Actionable Recommendations
* **Assertion (Headline):** Targeted apprenticeships for young men and safer workforce entry for young women can reverse these shifts.
* **Evidence:** Present the three actions (Who, Where, How we will know) and illustrative goals:
  1. Expand paid apprenticeships via **NAVTTC & provincial labour departments** (illustrative goal: male unemployment `12.3% → 10.0%`).
  2. Address barriers to female workforce entry with **provincial education & labour departments** (illustrative goal: female participation `23.3% → 26.1%`).
  3. Request **PBS** to publish disaggregated youth sampling errors by sex in future reports.

---

## Likely Q&A Preparation
* **Q: Why didn't you calculate the unemployment rates directly from the 2024-25 CSV file?**  
  **A:** Our reconciliation test showed the 2024-25 CSV follows the newer 19th ICLS standard (`77.2 million` employed vs. `79.7 million` under 13th ICLS) and lacks an availability-to-start-work flag. Mixing 19th ICLS CSV rates with 13th ICLS 2020-21 figures would be invalid, so we used official PBS 13th ICLS recalculated tables for all rates.
* **Q: Isn't the smaller gender gap (0.9 percentage points) good news for youth employment?**  
  **A:** No—the gap narrowed primarily because young men's unemployment jumped by 2.3 percentage points (from `10.0%` to `12.3%`), not because employment opportunities improved broadly.
* **Q: Why didn't you build a predictive forecasting model?**  
  **A:** Two cross-sectional survey rounds cannot support a multi-year forecast, and training a model on the 19th ICLS CSV would conflict with our 13th ICLS benchmark indicators.
