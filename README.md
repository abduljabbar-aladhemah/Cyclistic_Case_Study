# Cyclistic Bike-Share Analysis Case Study

## 1. Project Overview and Business Problem

**Cyclistic** is a fictional bike-share company operating in Chicago with a fleet of 5,824 geotracked bicycles and a network of 692 docking stations. This project serves as the capstone case study for the **Google Data Analytics Professional Certificate** (*Case Study 1: How does a bike-share navigate speedy success?*).

### Business Problem

Cyclistic offers flexible pricing plans consisting of single-ride passes, full-day passes (**casual riders**), and annual subscriptions (**annual members**). In the case study scenario, Cyclistic’s finance analysts have concluded that annual members are significantly more profitable than casual riders. Rather than targeting all-new customers, the Director of Marketing (**Lily Moreno**) aims to maximize future growth by converting existing casual riders—who are already aware of Cyclistic—into annual members. To design an evidence-based conversion strategy, the marketing analytics team must analyze historical trip logs to understand how annual members and casual riders use Cyclistic bikes differently.

---

## 2. Project Objectives and Key Questions

### Primary Objective

Analyze 12 consecutive months of historical trip data (**August 2025 – July 2026**) to identify behavioral differences between annual members and casual riders, communicate those findings through interactive Tableau dashboards, and deliver three prioritized, data-driven marketing recommendations to support membership conversion.

### Primary Business Question

> **"How do annual members and casual riders use Cyclistic bikes differently?"**

### Supporting Analysis Questions

1. How many recorded trips does each customer group account for, and what is each group's share of total trips?
2. How do mean and median trip durations differ between the groups?
3. How does usage differ by day of the week and between weekdays and weekends?
4. At which hours does each group take the most trips?
5. How does usage vary across months and seasons within the selected year?
6. How does bicycle-type usage (`electric_bike` vs. `classic_bike`) differ between the groups?
7. Is station-level data complete enough to support unbiased geographic comparisons?

---

## 3. Tools and Technologies Used

* **Python (Pandas, NumPy, Jupyter Notebook):** Data ingestion, merging 12 monthly CSV files, data cleaning, validation gates, feature engineering, descriptive statistical analysis, and preparing Tableau-ready datasets.
* **Tableau Public:** Interactive data visualization, behavioral and temporal dashboards (`Dashboard 1` and `Dashboard 2`), and executive visual storytelling.
* **Markdown & Git/GitHub:** Structured project documentation across all six analytical phases, quality assurance checklists, data cleaning logs, and version control.

---

## 4. Project Workflow

This project is organized around the six phases of the Google Data Analytics framework:

* **[`01_Ask`](./01_Ask/):** Defined the business task, key stakeholders (Lily Moreno, the Marketing Analytics Team, and the Executive Team), supporting questions, and analytical boundaries in [`ask_notes.md`](./01_Ask/ask_notes.md).
* **[`02_Prepare`](./02_Prepare/):** Combined 12 monthly raw CSV files (`6,037,968` records across `14` columns) and conducted initial schema, data-type, duplicate, and missing-value exploration in [`01_data_exploration.ipynb`](./02_Prepare/01_data_exploration.ipynb).
* **[`03_Process`](./03_Process/):** Executed a reproducible cleaning pipeline in [`02_data_cleaning.ipynb`](./03_Process/02_data_cleaning.ipynb) and documented every transformation and exclusion rule in [`cleaning_log.md`](./03_Process/cleaning_log.md). Converted timestamps, removed `5,497` invalid or out-of-scope rows (`0.09%` of raw volume), and engineered `5` analytical columns (`ride_length`, `day_of_week`, `month`, `hour`, `season`), producing `6,032,471` validated records across `19` columns.
* **[`04_Analyze`](./04_Analyze/):** Verified the cleaned dataset through an analytical validation gate and ran descriptive and within-group comparative analyses in [`04_analysis.ipynb`](./04_Analyze/04_analysis.ipynb), with findings recorded in [`analysis_notes.md`](./04_Analyze/analysis_notes.md), [`analysis_summary.md`](./04_Analyze/analysis_summary.md), and [`Summary_Tables/`](./04_Analyze/Summary_Tables/).
* **[`05_Share`](./05_Share/):** Prepared the visualization dataset ([`cyclistic_tableau_ready.csv`](./05_Share/Dashboard_Data/cyclistic_tableau_ready.csv)) via [`05_share_data_prep.ipynb`](./05_Share/05_share_data_prep.ipynb), documented visual design rules in [`share_notes.md`](./05_Share/share_notes.md), verified output accuracy with [`qa_checklist.md`](./05_Share/qa_checklist.md), and exported dashboard visuals to [`Exports/`](./05_Share/Exports/).
* **[`06_Act`](./06_Act/):** Translated empirical findings into three prioritized marketing recommendations, budget-saving guardrails, opportunity-sizing scenarios, a strategic risk register, a data engineering roadmap, and a 90-day implementation plan in [`act_recommendations.md`](./06_Act/act_recommendations.md).

---

## 5. Dataset Description and Time Period

* **Data Source & License:** Public historical bike-share trip data provided by **Motivate International Inc.** under its public data license.
* **Analysis Period:** 12 consecutive months from **August 1, 2025 through July 31, 2026**.
* **Data Volume & Cleaning Summary:**
  * **Initial Raw Dataset:** `6,037,968` records (`14` columns) combined from 12 monthly CSV files (stored locally in `Original_Data/`, excluded from GitHub via `.gitignore`).
  * **Records Removed (`5,497` total / `0.09%`):**
    * `128` records outside the target analysis period (July 2025)
    * `35` duplicate `ride_id` records
    * `29` records with negative trip durations (`ended_at < started_at`)
    * `5,305` extreme outlier trips exceeding 24 hours (`> 1,440` minutes)
  * **Final Validated Dataset:** **`6,032,471` valid trips** (`19` columns) used across all `04_Analyze`, `05_Share`, and `06_Act` deliverables (full cleaned dataset stored locally in `03_Process/Cleaned_Data/`, excluded from GitHub via `.gitignore`).
* **Core Variables:**
  * *Original Fields:* `ride_id`, `rideable_type` (`electric_bike`, `classic_bike`), `started_at`, `ended_at`, `start_station_name`, `start_station_id`, `end_station_name`, `end_station_id`, `start_lat`, `start_lng`, `end_lat`, `end_lng`, `member_casual` (`member`, `casual`).
  * *Engineered Fields:* `ride_length` (in minutes), `day_of_week`, `month`, `hour`, `season` (`Spring`, `Summer`, `Fall`, `Winter`).

---

## 6. Key Findings and Business Recommendations

### Summary of Behavioral Findings (`n = 6,032,471` Validated Trips)

To prevent the larger volume of member trips (`64.42%`) from obscuring behavioral patterns among casual riders (`35.58%`), comparisons use **within-group percentage distributions**:

| Analytical Dimension | Annual Members | Casual Riders | Key Behavioral Difference |
| :--- | :--- | :--- | :--- |
| **Total Recorded Trips** | **3,885,833** (`64.42%`) | **2,146,638** (`35.58%`) | Members drive baseline volume; casual trips represent a large targetable pool. |
| **Mean Ride Duration** | **12.01 mins** | **18.26 mins** | Casual trips are **52.04% longer** on average (`29.00 mins` on classic bikes vs. `14.01 mins` on electric bikes). |
| **Median Ride Duration** | **8.57 mins** | **11.03 mins** | Confirms longer casual duration is structural, not solely driven by extreme outliers. |
| **Long Trips (`> 30 Mins`)** | **5.40%** *(5.41% in Tableau\*\*)* | **13.82%** | Casual riders take `> 30 min` trips at **>2.5x** the member rate (`25.34%` on classic bikes). |
| **Short Trips (`< 10 Mins`)** | **57.79%** | **45.45%** | Members rely more heavily on short, sub-10-minute point-to-point trips. |
| **Weekday vs. Weekend Share** | **76.59%** Weekday / **23.41%** Weekend | **62.14%** Weekday / **37.86%** Weekend | Casual usage shifts substantially toward weekends (`42.11%` weekend share on classic bikes). |
| **Peak Riding Windows** | **Weekdays: 7–9 AM & 4–5 PM** | **Weekends: 12 PM – 5 PM** | Members follow bimodal weekday peaks; casual rides peak on Saturday and Sunday afternoons. |
| **Seasonal Distribution** | **36.48%** Summer / **9.92%** Winter | **46.69%** Summer / **4.37%** Winter | Nearly half of all casual rides occur in Summer; Winter casual share drops to `4.37%`. |
| **Bicycle Type Split** | **67.11%** Electric / **32.89%** Classic | **71.68%** Electric / **28.32%** Classic | Both groups favor electric bikes (`68.74%` of total fleet rides), with casual riders `4.57` percentage points higher. |

*\*Note on `5.40%` vs. `5.41%` Member Long-Duration Share: Python summary outputs in [`04_Analyze/`](./04_Analyze/) report `5.40%` for member trips exceeding 30 minutes, whereas Tableau's 100% stacked bar chart in Dashboard 1 displays `5.41%` alongside `94.59%` (`<= 30 Mins`) due to two-decimal display rounding so the stacked bar totals `100.00%`.*

### Top 3 Prioritized Business Recommendations

1. **Priority 1 – Synchronize Digital Acquisition Campaigns with Peak Summer Demand and Weekend Afternoon Windows:**
   * **Action:** Concentrate paid digital marketing and in-app conversion prompts during the late-Spring ramp-up (`21.59%` casual share in Spring) and Summer peak (`46.69%` casual share), dayparted around **Saturday and Sunday afternoons (`12:00 PM – 5:00 PM`)** alongside a secondary weekday late-afternoon retargeting window (`4:00 PM – 6:00 PM`).
2. **Priority 2 – Test Post-Ride "Long-Trip Cost-Savings Calculators" Targeting Casual Trips Exceeding 30 Minutes:**
   * **Action:** Target the `13.82%` of casual trips lasting over 30 minutes (`25.34%` among classic-bike casual rides, where average duration reaches `29.00 minutes`) with an automated post-ride in-app comparison showing estimated annual membership savings.
   * **Experimental Concept Note:** As part of this test, evaluate a proposed **24-hour ride-credit rollover** experiment (allowing eligible casual riders to apply a portion of a completed `> 30 min` trip charge toward an annual membership upgrade within 24 hours). Both the calculator and rollover credit are **proposed experimental concepts**, not existing Cyclistic features, and must be calibrated against Cyclistic's internal fare and overage schedules prior to launch.
3. **Priority 3 – Leverage High Electric Bike Adoption as a Membership Upgrade Incentive:**
   * **Action:** Capitalize on strong electric bike usage among casual riders (`71.68%` of casual trips, where `63.81%` occur on weekdays and `90.73%` finish in `<= 30 minutes`) by testing a 30-day e-bike unlock fee waiver or bonus-minute bundle upon annual membership signup.

* **Budget-Saving Guardrails:**
  * Avoid broad mass-market acquisition spend during Winter (when casual volume contracts to `4.37%` of annual casual rides, limiting maximum addressable reach).
  * Defer station-specific physical signage campaigns until missing station names/IDs (`21.11%` start / `22.07%` end) are resolved via GPS coordinate spatial mapping.

📄 *For complete strategic details, segment hypotheses, opportunity-sizing sensitivity tables, the strategic risk register, and the 90-day implementation roadmap, see [`06_Act/act_recommendations.md`](./06_Act/act_recommendations.md).*

---

## 7. Interactive Tableau Visualizations

The visual storytelling layer in [`05_Share/`](./05_Share/) consists of two interactive dashboards designed for non-technical marketing and executive stakeholders. Supporting files include the Tableau-ready dataset ([`cyclistic_tableau_ready.csv`](./05_Share/Dashboard_Data/cyclistic_tableau_ready.csv)), data preparation notebook ([`05_share_data_prep.ipynb`](./05_Share/05_share_data_prep.ipynb)), design notes ([`share_notes.md`](./05_Share/share_notes.md)), quality assurance log ([`qa_checklist.md`](./05_Share/qa_checklist.md)), and the packaged workbook in [`05_Share/Tableau/`](./05_Share/Tableau/) ([`Cyclistic Bike-Share Analysis (Aug 2025 - Jul 2026).twbx`](<./05_Share/Tableau/Cyclistic Bike-Share Analysis (Aug 2025 - Jul 2026).twbx>)).

### Dashboard 1: Cyclistic Rider Behavior Overview

Compares total trip volume (`6,032,471` rides), customer group share (`64.42%` Member vs. `35.58%` Casual), mean and median ride durations, trip duration distribution (`<= 30 Mins` vs. `> 30 Mins`), and weekday versus weekend usage splits, with interactive filtering by bicycle type (`All`, `Electric Bike`, `Classic Bike`).

![Dashboard 1 - Cyclistic Rider Behavior Overview](./05_Share/Exports/dashboard_1_behavior_overview.png)
*Figure 1: Dashboard 1 – Cyclistic Rider Behavior Overview (`./05_Share/Exports/dashboard_1_behavior_overview.png`).*

### Dashboard 2: When Do Riders Use Cyclistic?

Examines temporal riding patterns using within-group percentages, including hourly riding curves (highlighting bimodal weekday peaks for members at `7:00–9:00 AM` and `4:00–5:00 PM` versus midday/afternoon peaks for casual riders at `12:00–5:00 PM`), seasonal concentration (`46.69%` Summer casual share vs. `4.37%` Winter), and a Day × Hour heatmap showing Saturday and Sunday afternoon casual density.

![Dashboard 2 - When Do Riders Use Cyclistic?](./05_Share/Exports/dashboard_2_temporal_patterns.png)
*Figure 2: Dashboard 2 – When Do Riders Use Cyclistic? (`./05_Share/Exports/dashboard_2_temporal_patterns.png`).*

---

## 8. Repository Structure

The tree below reflects the published structure of the repository on GitHub:

```text
Cyclistic_Case_Study/
│
├── 01_Ask/
│   └── ask_notes.md
├── 02_Prepare/
│   └── 01_data_exploration.ipynb
├── 03_Process/
│   ├── 02_data_cleaning.ipynb
│   └── cleaning_log.md
├── 04_Analyze/
│   ├── Summary_Tables/
│   ├── 04_analysis.ipynb
│   ├── analysis_notes.md
│   └── analysis_summary.md
├── 05_Share/
│   ├── Dashboard_Data/
│   │   └── cyclistic_tableau_ready.csv
│   ├── Exports/
│   │   ├── dashboard_1_behavior_overview.png
│   │   └── dashboard_2_temporal_patterns.png
│   ├── Tableau/
│   │   └── Cyclistic Bike-Share Analysis (Aug 2025 - Jul 2026).twbx
│   ├── 05_share_data_prep.ipynb
│   ├── qa_checklist.md
│   └── share_notes.md
├── 06_Act/
│   └── act_recommendations.md
├── .gitignore
├── cyclistic_case_study_readme.md
└── README.md
```

> **Note on Excluded Local Directories (`.gitignore`):** To comply with repository size limits and environment best practices, the local virtual environment (`.venv/`), raw monthly CSV files (`Original_Data/`), full row-level cleaned dataset (`03_Process/Cleaned_Data/`), and local working portfolio assets (`Portfolio/`) are excluded from the published GitHub repository via [`.gitignore`](./.gitignore) and are not downloadable from this repository.

---

## 9. Project Limitations and Assumptions

* **Recorded Trips vs. Unique Customers (Privacy Constraint):** Public data-privacy rules prohibit access to personally identifiable information (PII), user IDs, or payment card numbers. Consequently, all counts represent **recorded trip events (`n = 6,032,471`)** rather than unique individuals. The dataset cannot measure repeat trip frequency per casual rider or distinguish local Chicago residents from visiting tourists.
* **Trip Patterns Do Not Prove Trip Purpose or Ad Receptivity:** Weekday morning and late-afternoon peaks are consistent with routine mobility or commuting, and weekend afternoon peaks are consistent with leisure riding, but trip timestamps alone do not confirm rider motivation or prove optimal advertising exposure times.
* **Scenario-Provided Profitability Premise & Missing Fare Data:** The premise that annual members are more profitable than casual riders is business context established by the case study scenario, not a financial metric calculated from this dataset. Public trip logs do not include fare schedules, overage charges, or pass sub-types (`single-ride` vs. `full-day` passes).
* **Incomplete Station Information:** In the cleaned dataset, `21.11%` of start-station records (`start_station_name`, `start_station_id`) and `22.07%` of end-station records (`end_station_name`, `end_station_id`) are missing. To avoid introducing geographic bias, station rankings were excluded from the primary findings and marketing recommendations.
* **Single-Year Observation Window:** While the 12-month dataset (`August 2025 – July 2026`) captures a complete annual cycle, a single year of historical data does not guarantee that identical monthly or seasonal proportions will repeat in future years.

---

## 10. Author and Project Credits

* **Author:** Data Analyst – Cyclistic Marketing Analytics Case Study Portfolio Project
* **Case Study Scenario:** Google Data Analytics Professional Certificate (*Case Study 1: How does a bike-share navigate speedy success?*)
* **Data Source & License:** Historical trip data made available by **Motivate International Inc.** under its public data license.