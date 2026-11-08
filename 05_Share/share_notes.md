# Cyclistic Case Study – Share Phase Notes & Visual Storytelling Documentation

## 1. Share Phase Objective
The objective of the **Share Phase** is to translate the analytical findings from **6,032,471 cleaned and validated trip records** (August 2025 – July 2026) into an executive-ready visual narrative in **Tableau Public**[cite: 4, 8, 13, 19, 20]. The visualizations are specifically designed for **Lily Moreno (Director of Marketing)**, the **Marketing Analytics Team**, and the **Cyclistic Executive Team** to clearly answer the primary business question[cite: 17, 19]:
> **"How do annual members and casual riders use Cyclistic bikes differently?"**[cite: 19, 23]

---

## 2. Directory & Asset Architecture (`05_Share/`)
To maintain a clean, reproducible portfolio structure, the Share phase directory is organized as follows[cite: 12, 19]:
* **`05_share_data_prep.ipynb`**: Jupyter Notebook preparing and exporting the aggregated dataset (`cyclistic_tableau_ready.csv`) optimized for Tableau performance[cite: 12, 15].
* **`Dashboard_Data/`**: Stores the clean data extracts used as the data source for Tableau visualizations.
* **`Tableau/`**: Contains the packaged Tableau workbook (`Cyclistic Bike-Share Analysis (Aug 2025 - Jul 2026)`) featuring 8 worksheets, 2 interactive dashboards, and 1 executive story[cite: 4, 8, 11, 12].
* **`Exports/`**: High-resolution static PNG exports of the final dashboards and filter states for GitHub documentation[cite: 12, 13].
* **`share_notes.md`**: Comprehensive documentation of visual design architecture, storytelling structure, and analytical findings[cite: 12, 22].
* **`qa_checklist.md`**: Rigorous Quality Assurance (QA) verification log auditing data accuracy, cross-filter behavior, visual hierarchy, and methodological footnotes.

---

## 3. Visual Design Principles & Standards Applied
1. **Within-Group Percentage Normalization:** Because annual members generate nearly twice the trip volume of casual riders (**64.42%** vs. **35.58%**), raw trip counts would visually dwarf casual rider patterns[cite: 4, 13, 15]. All behavioral and temporal comparisons (duration buckets, weekday/weekend split, hourly curves, seasonal bars, and day × hour heatmaps) use **within-group percentages** so each customer segment sums to **100%** independently[cite: 1, 3, 4, 13].
2. **Strategic Color Encoding (3-Tier Functional Palette):**
   * **Customer Identity Palette:** Consistent **Blue** for **Casual Riders** and **Orange** for **Annual Members** across all direct group comparisons (`Rider Share`, `Average Ride Duration`, `Hourly Usage`, and `Seasonal Usage`)[cite: 3, 4, 13, 16].
   * **Contextual Spotlight vs. Baseline Neutral:** In 100% stacked comparisons, a muted **Light Gray (`#d5dbdb`)** represents baseline routine activity (`<= 30 Mins` and `Weekday`), while high-contrast dark tones—**Deep Teal/Green (`#117a65`)** for long rides (`> 30 Mins`) and **Deep Navy (`#1f4e78`)** for `Weekend`—draw immediate executive focus to the key behavioral divergences[cite: 4, 16].
   * **Sequential Heatmap Gradient:** A continuous blue-teal gradient in the `Day x Hour Heatmap` scaled independently per group (`Compute Using: day_of_week, hour`) highlights peak intensity windows without cross-group distortion[cite: 3, 13].
3. **Executive Typography & Non-Technical Labeling:**
   * Enforced `English (United States)` workbook locale and standardized 2-decimal precision[cite: 4, 14].
   * Replaced all raw database field names (`member_casual`, `rideable_type`, `day_type`, `% of Total trip_count`) with clean business aliases (`Rider Type`, `Bike Type`, `Classic Bike`, `Electric Bike`, `Percentage of Rides`, `Trip Share`)[cite: 3, 4, 13, 14, 16].
   * Customized interactive **Tooltips** across all worksheets into clean, business-readable summaries[cite: 15, 16].

---

## 4. Dashboard & Story Architecture

### A. Dashboard 1: Cyclistic Rider Behavior Overview
**Purpose:** Establishes the structural baseline differences in trip volume, ride length, and weekly usage preferences between customer groups[cite: 4, 15, 22].
* **Top KPI Banner (`Total Rides` & `Rider Share`):** Displays the total analyzed volume (**6,032,471 rides**) alongside a proportional pie chart showing that **Annual Members** account for **64.42%** (3,885,833 trips) and **Casual Riders** represent **35.58%** (2,146,638 trips)[cite: 4, 13].
* **Duration Distribution (`<= 30 Mins` vs. `> 30 Mins`):** A 100% stacked bar chart demonstrating that **13.82%** of casual trips exceed 30 minutes—more than **2.5x** the member rate (**5.41%** / 5.40% unrounded)[cite: 4, 13, 22].
* **Average Ride Duration:** Compares mean trip lengths directly, showing casual riders average **18.26 minutes** per trip compared to **12.01 minutes** for members (supported by analytical medians of **11.03 mins** vs. **8.57 mins**)[cite: 4, 15, 22].
* **Weekday vs. Weekend Split:** A 100% stacked bar chart revealing that **37.86%** of casual trips occur on weekends (vs. **62.14%** on weekdays), whereas member usage is heavily anchored to weekdays at **76.59%** (vs. **23.41%** on weekends)[cite: 4, 22].
* **Methodological Footnote:** Explicitly states that figures represent total recorded trips rather than unique riders and documents the exclusion of station-level visuals due to missing data (**21.11%** start stations; **22.07%** end stations)[cite: 4, 13, 15].

---

### B. Dashboard 2: When Do Riders Use Cyclistic?
**Purpose:** Pinpoints the exact hourly, daily, and seasonal windows where casual and member riding patterns diverge to guide marketing campaign scheduling[cite: 3, 13, 22].
* **Hourly Usage (`Hour of Day 0–23`):** A dual-line chart illustrating bimodal weekday-style peaks for **Members** in the morning (**7:00 AM – 9:00 AM**, peaking at 8:00 AM) and late afternoon (**4:00 PM – 5:00 PM**, peaking at 5:00 PM), contrasted against a single sustained afternoon curve for **Casual Riders** building from **12:00 PM to 5:00 PM**[cite: 3, 13, 22].
* **Seasonal Usage (`Spring, Summer, Fall, Winter`):** Chronologically ordered grouped bar chart showing sharp summer concentration among **Casual Riders** (**46.69%** in Summer, **27.35%** in Fall, **21.59%** in Spring, and **4.37%** in Winter) versus more resilient year-round usage among **Members** (**36.48%** in Summer, **29.04%** in Fall, **24.56%** in Spring, and **9.92%** in Winter)[cite: 3, 13, 22].
* **Day × Hour Heatmap (`Monday – Sunday` × `Hours 0–23`):** Full-width comparative matrix ordering weekdays (`Monday–Friday`) above weekends (`Saturday–Sunday`)[cite: 10, 13]. It visually proves that casual ridership reaches its highest annual intensity on **Saturday and Sunday afternoons (12:00 PM – 5:00 PM)**, whereas member density locks into **Monday–Friday commute-hour bands (7:00–9:00 AM and 4:00–6:00 PM)**[cite: 10, 13, 22].
* **Methodological Footnote:** Clarifies that ride timing describes temporal activity patterns only and does not prove trip purpose (morning/afternoon peaks do not definitively confirm commuting)[cite: 3, 10, 13].

---

### C. Interactive Bike-Type Filtering (`All` vs. `Electric Bike` vs. `Classic Bike`)
Both dashboards feature a synchronized global filter on **`Bike Type`** (`Apply to All Using This Data Source`), enabling stakeholders to dynamically inspect segments across the fleet[cite: 1, 2, 3, 4, 5, 6, 13]:

| Metric / Segment | All Bikes (Combined) | Electric Bikes Only | Classic Bikes Only |
| :--- | :---: | :---: | :---: |
| **Total Recorded Rides** | **6,032,471** (100%)[cite: 4] | **4,146,635** (68.74%)[cite: 5] | **1,885,836** (31.26%)[cite: 6] |
| **Rider Share (Member / Casual)** | 64.42% / 35.58%[cite: 4] | 62.89% / 37.11%[cite: 5] | 67.76% / 32.24%[cite: 6] |
| **Average Duration (Casual / Member)** | 18.26m / 12.01m[cite: 4] | 14.01m / 11.08m[cite: 5] | 29.00m / 13.91m[cite: 6] |
| **Trips > 30 Mins (Casual / Member)** | 13.82% / 5.41%[cite: 4] | 9.27% / 4.08%[cite: 5] | 25.34% / 8.12%[cite: 6] |
| **Weekend Share (Casual / Member)** | 37.86% / 23.41%[cite: 4] | 36.19% / 23.22%[cite: 5] | 42.11% / 23.80%[cite: 6] |
| **Summer Share (Casual / Member)** | 46.69% / 36.48%[cite: 3] | 46.52% / 36.84%[cite: 2] | 47.11% / 35.75%[cite: 1] |
| **Winter Share (Casual / Member)** | 4.37% / 9.92%[cite: 3] | 4.51% / 9.76%[cite: 2] | 4.00% / 10.25%[cite: 1] |

*Key Insight from Interactive Filtering:* Core behavioral differences hold across both bicycle types, while classic bikes exhibit substantially longer casual trip durations (**29.00 mins** average; **25.34%** exceeding 30 mins) and electric bikes account for the vast majority of casual volume (**1,538,728 trips**, or **71.68%** of all casual rides)[cite: 5, 6, 13, 15].

---

### D. Executive Story (`Cyclistic Bike-Share: Casual vs. Member Usage Analysis`)
To provide a seamless presentation flow for executive review, both dashboards were unified into an automatic-sized **Tableau Story (`Executive Story`)** using clean dot navigation (`Navigator Style: Dots`)[cite: 8, 9, 10]:
* **Story Point 1:** *Cyclistic Rider Behavior Overview* (`Dashboard 1`) – Establishes **who** rides and **how** trip duration and weekend preferences separate casual riders from annual members[cite: 8, 9].
* **Story Point 2:** *When Do Riders Use Cyclistic?* (`Dashboard 2`) – Establishes **when** each group rides across hours, days of the week, and seasons to guide marketing action in the **Act Phase**[cite: 10, 13].