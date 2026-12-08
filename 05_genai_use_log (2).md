# GenAI Use Log: Youth Unemployment in Pakistan (2020-21 vs. 2024-25)

**Team Members:**
* **Abdullah Kashif** — Team Lead
* **Muhammad Sameed Khalid** — Spokesperson
* **Khawaja Ayaan**
* **Rahma Khawaja**

**Institution:** Institute of Business Administration (IBA), Karachi

---

## 1. Tools Used
* **Claude (Anthropic)**
* **ChatGPT (OpenAI)**
* **Gemini (Google)**

---

## 2. How GenAI Was Used (Assistive Scope Only)
Generative AI tools were used strictly as assistive aids across the workflow:
1. **Code Structuring & Debugging:** Assisting with Python code syntax (`analysis_notebook.ipynb`) to verify published PBS figures, run microdata integrity checks, and format charts (`C1`–`C4`).
2. **Formatting & Copy Tightening:** Structuring text for the six-box research poster, `README.md`, and project documentation so layouts stayed concise and readable.
3. **Scope & Language Verification:** Checking drafts against project rules to ensure zero banned or causal terms (`trend`, `caused`, `forecast`) were used across a two-round cross-sectional comparison, and verifying that rate differences were written in `percentage points`.

---

## 3. Manual Verification & Quality Control Log
Every AI-assisted output was treated as a draft requiring human verification before inclusion:
* **Official PDF Cross-Check:** All unemployment rates (`11.1%` to `12.5%` overall; `10.0%` to `12.3%` male; `14.4%` to `13.2%` female) and labour force participation rates (`43.8%` to `45.5%` overall; `64.7%` to `65.7%` male; `21.9%` to `23.3%` female) were manually verified against the official Pakistan Bureau of Statistics (PBS) *Labour Force Survey 2024-25 (Annual Report)* (Table 9.5, p. 108; Table 3.15, p. 33).
* **Microdata Reconciliation Audit:** When checking `lfs_2024_25_cleaned.csv` (`325,445` person records; `59,491` youth aged 15–24), the group confirmed that the CSV followed the newer **19th ICLS** standard (`77.2 million` employed vs. `79.7 million` under the **13th ICLS**) and lacked an availability-to-start-work flag. We rejected mixing frameworks and relied exclusively on published 13th ICLS tables for all rates.
* **Poster Graphic & Text Verification:** When testing AI image rendering for the poster layout, small text and numbers became distorted. We discarded the AI-rendered image, kept the original vector/high-resolution matplotlib charts, and manually edited the poster text boxes directly in Canva.
* **Notebook Execution:** All Python scripts were executed and inspected line by line by the team, and every team member reviewed and can explain all outputs.
