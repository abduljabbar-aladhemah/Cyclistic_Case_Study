# Cyclistic Case Study – Share Phase Quality Assurance (QA) Checklist

**Project:** Cyclistic Bike-Share Analysis (Aug 2025 – Jul 2026)[cite: 4, 11]
**Phase:** `05_Share` (Data Visualization & Executive Storytelling)[cite: 12, 13]
**Tool:** Tableau Desktop Public Edition / Tableau Public[cite: 1, 11]
**QA Status:** ✅ **PASSED (100% Verified & Approved for Production)**
---
## 1. Data Integrity & Mathematical Reconciliation Audit
All figures displayed in Tableau were cross-checked against the validated Python outputs from `04_Analyze` and `05_share_data_prep.ipynb`[cite: 12, 13, 20]:

- [x] **Total Validated Trips (`n`):** Verified exact match at **6,032,471** total rides (`4,146,635` Electric Bike + `1,885,836` Classic Bike)[cite: 4, 5, 6, 20].
- [x] **Customer Group Split (`All`):** Verified **Annual Members = 64.42%** (3,885,833 rides) and **Casual Riders = 35.58%** (2,146,638 rides)[cite: 4, 13].
- [x] **Mean Ride Duration (`All`):** Verified **Casual = 18.26 minutes** and **Member = 12.01 minutes** (formatted to 2 decimal places)[cite: 4, 14].
- [x] **Duration Distribution Buckets (`All`):** Verified `<= 30 Mins` vs. `> 30 Mins` sums to **100.00%** per group (**Casual:** `86.18%` vs. `13.82%`; **Member:** `94.59%` vs. `5.41%`)[cite: 4].
- [x] **Weekday vs. Weekend Split (`All`):** Verified **100.00%** column totals per group (**Casual:** `62.14%` Weekday / `37.86%` Weekend; **Member:** `76.59%` Weekday / `23.41%` Weekend)[cite: 4].
- [x] **Hourly Usage Table Calculation:** Confirmed `Percent of Total` is computed across `Hour of Day (0–23)` independently per rider segment (status bar verified at `200.00%` across the 2 lines)[cite: 3, 13].
- [x] **Seasonal Usage Table Calculation:** Confirmed `Percent of Total` is computed across `season` independently per rider segment (**Casual:** Spring `21.59%`, Summer `46.69%`, Fall `27.35%`, Winter `4.37%` = `100.00%`; **Member:** Spring `24.56%`, Summer `36.48%`, Fall `29.04%`, Winter `9.92%` = `100.00%`)[cite: 3, 13].
- [x] **Day × Hour Heatmap Normalization:** Corrected initial row-wise calculation (`1,400.00%`) to `Specific Dimensions: day_of_week, hour` (partitioned by `member_casual`), confirming a `200.00%` total across the two 168-cell matrices (`100.00%` per rider group)[cite: 3, 13].
---
## 2. Interactive Filter & Cross-Sheet Synchronization Audit
Tested the global `Bike Type` (`rideable_type`) filter across all worksheets in `Dashboard 1` and `Dashboard 2`[cite: 1, 2, 3, 4, 5, 6, 13]:

- [x] **Filter Scope:** Set to `Apply to Worksheets -> All Using This Data Source`[cite: 13].
- [x] **State 1 – `(All)` Selected:** Displays `6,032,471` rides; HeatmapTrip Share scale `0.017% – 1.988%`[cite: 3, 4].
- [x] **State 2 – `Electric Bike` Only:** Dynamically updates to `4,146,635` rides (`37.11%` Casual / `62.89%` Member); Casual average duration `14.01 mins` vs. Member `11.08 mins`; Heatmap Trip Share scale `0.021% – 1.983%`[cite: 2, 5].
- [x] **State 3 – `Classic Bike` Only:** Dynamically updates to `1,885,836` rides (`32.24%` Casual / `67.76%` Member); Casual average duration `29.00 mins` vs. Member `13.91 mins`; Heatmap Trip Share scale `0.009% – 2.163%`[cite: 1, 6].
---
## 3. Visual Design, Formatting & UX Remediation Log
Documented and resolved all visual defects identified during iterative design reviews[cite: 9, 10, 13, 14, 16]:

| Issue Identified During Review | Resolution Applied in Tableau | Verification Status |
| :--- | :--- | :---: |
| Eastern Arabic numerals (`١٨,٢٥٧` / `١٢,٠١١`) and 3-decimal comma formatting in `Dashboard 1`[cite: 14]. | Changed `Workbook Locale` to `English (United States)` and formatted measures to 2 decimal places (`18.26` / `12.01`)[cite: 4, 14]. | ✅ Resolved |
| Color collision between rider identity colors (Blue/Orange) and stacked bar categories (`Weekday/Weekend` & `Duration`)[cite: 14, 16]. | Reserved Blue/Orange strictly for `Casual`/`Member`; assigned Light Gray (`#d5dbdb`) to baseline and Deep Teal/Navy to highlight segments[cite: 4, 16]. | ✅ Resolved |
| `hour` field treated as continuous `SUM(hour)` measure creating a 2-point scatter plot in `Hourly Usage`[cite: 13]. | Converted `hour` to a Dimension with a fixed horizontal axis from `0` to `23`[cite: 3, 13]. | ✅ Resolved |
| Alternating rows (`Casual`/`Member`) and horizontal scrollbars in `Day x Hour Heatmap`[cite: 13]. | Placed `member_casual` before `day_of_week` on Rows and set view to `Entire View`[cite: 3, 13]. | ✅ Resolved |
| `Sunday` separated from `Saturday` at the top of `Day x Hour Heatmap`[cite: 1, 2, 3]. | Manually sorted days of the week from `Monday–Friday` (weekdays) followed by `Saturday–Sunday` (weekends) together at the bottom[cite: 10]. | ✅ Resolved |
| Alphabetical season ordering (`Fall, Spring, Summer, Winter`) in `Seasonal Usage`[cite: 13]. | Sorted seasons chronologically: `Spring -> Summer -> Fall -> Winter`[cite: 3, 13]. | ✅ Resolved |
| Raw database field labels (`member_casual`, `rideable_type`, `hour`, `classic_bike`) visible on canvas and in Tooltips[cite: 10, 14, 16]. | Hid redundant row/column field labels, applied clean business aliases, and rewrote all interactive Tooltips[cite: 9, 10, 16]. | ✅ Resolved |
| Bulky gray caption boxes cluttering the top of `Executive Story`[cite: 8]. | Set Story size to `Automatic` and changed Navigator Style to clean `Dots`[cite: 9, 10]. | ✅ Resolved |
---
## 4. Methodological & Governance Compliance Check
Verified alignment with the analytical rules established in `01_Ask`, `02_Prepare`, `03_Process`, and `04_Analyze`[cite: 18, 19, 20, 23]:
- [x] **Trip vs. Rider Distinction:** Footnotes on both dashboards explicitly state that figures represent total recorded trips (`n = 6,032,471`), not unique individuals (respecting data privacy constraints)[cite: 3, 4, 17, 19].
- [x] **Purpose Inference Guardrail:** `Dashboard 2` footnote explicitly warns that temporal usage peaks describe ride timing only and do not prove trip purpose (e.g., commuting vs. leisure)[cite: 3, 10, 13].
- [x] **Station Data Exclusion Transparency:** `Dashboard 1` footnote documents why station-level visuals were excluded (**21.11%** missing start stations and **22.07%** missing end stations in the cleaned dataset)[cite: 4, 13, 15].
- [x] **Portfolio Readiness:** Workbook published to **Tableau Public** under the final title `Cyclistic Bike-Share Analysis (Aug 2025 - Jul 2026)` and static high-resolution PNGs stored in `05_Share/Exports/`[cite: 11, 12, 13].