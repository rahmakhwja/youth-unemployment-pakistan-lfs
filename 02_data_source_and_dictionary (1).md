# Data Source and Data Dictionary

## Dataset provenance
- **Primary Published Source:** Pakistan Bureau of Statistics (PBS), *Pakistan Labour Force Survey 2024-25 (Annual Report)*:
  - **Table 9.5 (printed p. 108):** Youth (15–24) unemployment rates by sex for 2020-21 and 2024-25 (13th ICLS framework).
  - **Table 3.15 (printed p. 33):** Youth (15–24) refined labour force participation rates by sex for 2020-21 and 2024-25 (13th ICLS framework).
  - **Table 9.4 (p. 107), Executive Summary (pp. VII–VIII), & Definitions (pp. VI, 12):** Used for 13th vs. 19th ICLS diagnostic reconciliation.
- **Verified Benchmark File:** `published_tables_verified.csv` (12 published 13th ICLS benchmark values verified against the official PBS PDF).
- **Microdata File:** `lfs_2024_25_cleaned.csv` — Derived from PBS Labour Force Survey 2024-25 person-level microdata (325,445 person records across 53,974 households surveyed from July 2024 to June 2025; 59,491 sampled youth aged 15–24).
- **Collection / Reference Period:** July 2024 to June 2025 (compared against 2020-21 survey round).
- **License / Permission:** Official public statistical release by the Pakistan Bureau of Statistics (PBS) used for academic coursework.
- **Important:** `lfs_2024_25_cleaned.csv` follows the **19th ICLS** questionnaire framework and is used exclusively for unweighted sample counts, weighted population estimates (46.3 million youth), data quality checks, and reconciliation testing. All reported unemployment and participation rates come strictly from the published **13th ICLS** tables.

## Data dictionary (key fields in `lfs_2024_25_cleaned.csv`)
| Field | Meaning | Type | Unit / allowed values |
|---|---|---|---|
| `psu_code` | Primary Sampling Unit identifier | Integer | Survey cluster code |
| `eb_code` | Enumeration Block code | Float | Geographic block code |
| `hh_no` | Household number within PSU | Float | Household identifier |
| `person_no` | Person serial number within household | Float | Individual identifier |
| `weight` | Survey sampling weight (population multiplier) | Float | Positive float (mean 769.8; range 87.8–3079.9) |
| `province` | Province of residence | Text | `Balochistan`, `KP`, `Punjab`, `Sindh` (Islamabad not separated) |
| `region` | Urban or rural classification | Text | `Urban`, `Rural` |
| `quarter` | Survey enumeration quarter | Integer | `1`, `2`, `3`, `4` |
| `gender` | Sex of respondent | Text | `Male`, `Female` |
| `age` | Age in completed years | Float | `0.0` to `99.0` (Youth subset filtered to `15`–`24`) |
| `employment_status` | Employment classification (populated for employed persons) | Text | Categorical status or `NaN` |
| `sought_work_flag` | Whether respondent actively looked for work | Text | `Yes`, `No`, or `NaN` |
| `available_for_work_flag` | Duration of availability to start work (populated for job seekers) | Text | Duration categories (`Less than one month`, etc.) or `NaN` |
| `can_read_write` | Literacy indicator (unused in project; logged for quality audit) | Text | Contains malformed strings (`Yes' 2'No`, `2.0`) and `NaN` |

## Data handling
All microdata records are anonymized statistical survey observations containing no personally identifiable information (names, CNICs, or street addresses). Sampling weights are applied whenever estimating national youth population totals (24.2M male, 22.1M female, 46.3M total).
