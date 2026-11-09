<div align="center">

# Cyclistic Bike-Share Analysis
### A data-driven comparison of annual members and casual riders in Chicago

**Google Data Analytics case study · August 2025–July 2026 · 6,032,471 validated trips**

[Analysis summary](04_Analyze/analysis_summary.md) · [Recommendations](06_Act/recommendations.md) · [Interactive Tableau Executive Story](https://public.tableau.com/views/CyclisticBike-ShareAnalysisAug2025-Jul2026/ExecutiveStory) · [Dashboard previews](05_Share/Exports/)

</div>

---

## Project at a glance

Cyclistic is a fictional Chicago bike-share company in the Google Data Analytics Professional Certificate case study. This project investigates how annual members and casual riders use its bikes differently, then turns the observed differences into testable marketing proposals.

The analysis uses **recorded trips—not unique customers**. It is descriptive: trip timing and duration can inform hypotheses, but do not establish riders’ trip purpose, motivations, profitability, or likelihood of responding to an offer.

| Scope | Result |
| --- | --- |
| Analysis period | August 1, 2025–July 31, 2026 |
| Combined raw records | 6,037,968 trips across 14 columns |
| Cleaned analysis dataset | 6,032,471 trips across 19 columns |
| Groups compared | `member` and `casual` |
| Visual deliverables in this repository | 2 Tableau dashboards, 2 PNG previews, and 1 packaged Tableau workbook |

## Business question

> **How do annual members and casual riders use Cyclistic bikes differently?**

Supporting questions examine ride volume, trip duration, day-of-week and weekday/weekend patterns, hourly and seasonal usage, bicycle type, and whether station information is complete enough for fair geographic comparisons.

The case-study scenario frames annual membership growth as a marketing goal. The project does not independently test the financial premise that annual members are more profitable; fare, pass-type, and customer-level data are not included in the analysis.

## Key findings

All percentages below are **within each rider group** unless stated otherwise. This makes behavior easier to compare despite members accounting for more total trips. Figures are from the published analysis summary tables and are rounded as reported.

| Measure | Annual members | Casual riders | What the data shows |
| --- | ---: | ---: | --- |
| Recorded trips | 3,885,833 (64.42% of all trips) | 2,146,638 (35.58%) | Members generated the larger share of trip volume; casual trips remain a substantial part of activity. |
| Mean trip duration | 12.01 min | 18.26 min | Casual trips averaged about 52% longer. |
| Median trip duration | 8.57 min | 11.03 min | The difference is also present at the median, not just in the mean. |
| Trips under 10 minutes | 57.79% | 45.45% | Short trips made up a larger portion of member trips. |
| Trips over 30 minutes | 5.40%* | 13.82% | Long trips formed a notably larger share of casual trips. |
| Weekend share | 23.41% | 37.86% | Casual usage was more weekend-concentrated; member trips were more weekday-concentrated. |
| Summer share | 36.48% | 46.69% | Casual trips were more concentrated in Summer. Winter accounted for 4.37% of casual trips versus 9.92% of member trips. |
| Electric-bike share | 67.11% | 71.68% | Both groups used electric bikes for most trips; the between-group difference is a supporting, not standalone, insight. |

**Temporal pattern:** Member trip counts concentrate on weekday commute-time windows, especially around 8 a.m. and 4–5 p.m. The top day-hour counts include weekday member rides at 5 p.m.; casual trip counts peak on Saturday afternoon, especially around 3 p.m. These are observed trip-start patterns, not evidence of trip purpose or advertising receptivity.

**Bike-type variation:** The analysis reports casual classic-bike trips averaging 29.00 minutes, compared with 14.01 minutes for casual electric-bike trips. The over-30-minute share is 25.34% for casual classic-bike trips and 9.27% for casual electric-bike trips. These subgroup results are documented in the Phase 6 report and Tableau QA notes.

\* The Python summary table reports 5.40% for member trips over 30 minutes; Tableau displays 5.41% after percentage rounding. The discrepancy is noted in the project’s reconciliation notes and does not change the direction of the comparison. See [Phase 6 technical appendix](06_Act/recommendations.md#10-technical-appendix-data-audit--stage-reconciliation-log).

## Project workflow

The project is organized using the six phases of the Google Data Analytics process:

| Phase | Work completed | Project files |
| --- | --- | --- |
| **1. Ask** | Defined the business task, stakeholders, scope, analytical questions, and limits on what trip records can establish. | [`ask_notes.md`](01_Ask/ask_notes.md) |
| **2. Prepare** | Combined and explored 12 monthly CSV files; reviewed schema, data types, missing values, duplicates, rider groups, and the available date range. | [`01_data_exploration.ipynb`](02_Prepare/01_data_exploration.ipynb) · [`prepare_summary.md`](02_Prepare/prepare_summary.md) |
| **3. Process** | Converted timestamps, filtered records to the target period, removed duplicate ride IDs and invalid/extreme durations, retained short trips and station-missing records, then engineered time and duration fields. | [`02_data_cleaning.ipynb`](03_Process/02_data_cleaning.ipynb) · [`cleaning_log.md`](03_Process/cleaning_log.md) |
| **4. Analyze** | Validated the cleaned data and compared counts, duration, duration bands, weekday/weekend, hourly, monthly, seasonal, and bicycle-type patterns. Station analysis was excluded from the primary story because station names/IDs are incomplete. | [`04_analysis.ipynb`](04_Analyze/04_analysis.ipynb) · [`analysis_summary.md`](04_Analyze/analysis_summary.md) · [`Summary_Tables/`](04_Analyze/Summary_Tables/) |
| **5. Share** | Prepared a chunk-processed Tableau dataset locally, built a packaged workbook with two interactive dashboards and an executive story, and exported dashboard previews. | [`05_share_data_prep.ipynb`](05_Share/05_share_data_prep.ipynb) · [`share_notes.md`](05_Share/share_notes.md) · [`qa_checklist.md`](05_Share/qa_checklist.md) |
| **6. Act** | Converted observed behavior into three prioritized marketing hypotheses, proposed tests and KPIs, spending guardrails, risks, data improvements, and an implementation roadmap. | [`recommendations.md`](06_Act/recommendations.md) |

## Dataset and data preparation

The project documentation describes the source as public historical trip data provided by **Motivate International Inc.** under its public data license. Twelve monthly files cover August 2025 through July 2026. Raw files are local inputs and are not committed to this repository.

The combined input contained **6,037,968 records and 14 columns**. The cleaning log records the following exclusions:

| Cleaning action | Records removed |
| --- | ---: |
| Outside the target period (July 2025) | 128 |
| Duplicate `ride_id` values | 35 |
| Negative trip durations | 29 |
| Durations greater than 24 hours | 5,305 |
| **Total removed** | **5,497 (about 0.09%)** |

The resulting analysis dataset contains **6,032,471 trips and 19 columns**. Trips under one minute (160,902 records) were investigated and retained because they may be valid rides and were distributed relatively evenly between member and casual groups. Records with missing station fields were retained because station data was not needed for the primary rider-behavior analysis.

The workflow creates `ride_length` in minutes and derives `day_of_week`, `month`, `hour`, and `season`. Station names and IDs remain incomplete: the Analyze-phase checks report 21.11% missing for start station fields and 22.07% for end station fields. For that reason, station-level comparisons are not presented as primary findings.

### Data availability and reproducibility

The repository does **not** contain the raw monthly CSVs, the full cleaned CSV, or the Tableau-ready CSV. `.gitignore` excludes `Original_Data/`, `03_Process/Cleaned_Data/`, and `05_Share/Dashboard_Data/cyclistic_tableau_ready.csv`. The notebooks document the workflow but require those local data files to rerun. No Python dependency manifest is present in the repository.

## Tableau dashboards

**[Explore the Interactive Tableau Dashboard](https://public.tableau.com/views/CyclisticBike-ShareAnalysisAug2025-Jul2026/ExecutiveStory)**

This user-provided Tableau Public URL is presented as the project's interactive **Executive Story**. The published workbook and exact page identity could not be independently confirmed through the available URL-search verification; please test the link in a browser before relying on it as a live portfolio destination. The repository also includes the packaged workbook and two static dashboard previews below.

1. **Cyclistic Rider Behavior Overview** — compares trip totals and rider share, average duration, duration bands, and weekday/weekend usage. [View PNG preview](05_Share/Exports/dashboard_1_behavior_overview.png).
2. **When Do Riders Use Cyclistic?** — compares hourly, seasonal, and day-by-hour patterns. [View PNG preview](05_Share/Exports/dashboard_2_temporal_patterns.png).

[Download the packaged Tableau workbook](05_Share/Tableau/Cyclistic%20Bike-Share%20Analysis%20%28Aug%202025%20-%20Jul%202026%29.twbx) · [Share notes and dashboard details](05_Share/share_notes.md) · [Visualization QA checklist](05_Share/qa_checklist.md)

The Share documentation describes eight worksheets, two dashboards, and an executive story within the workbook. The repository itself contains **two static dashboard image exports**. No other dashboard titles or working external Tableau view links are provided in the tracked project files.

## Phase 6: Final Strategic Recommendations

The recommendations below are proposals based on observed trip patterns; they are not results of completed marketing experiments.

1. **Align digital acquisition tests with high casual-ride periods.** The report proposes testing campaign timing around the Spring-to-Summer ramp-up and weekend afternoons, when casual rides are more concentrated. Evaluate conversion and acquisition cost in a controlled test rather than assuming ride peaks are effective ad windows.
2. **Test a post-ride cost comparison for long casual trips.** Casual trips over 30 minutes represent 13.82% of casual trips; the share is 25.34% among casual classic-bike trips. The report proposes a post-ride savings calculator and discusses a ride-credit rollover as an experimental concept, subject to fare rules and revenue-cannibalization checks.
3. **Test an electric-bike membership offer.** Electric bikes account for 71.68% of casual trips. The report proposes testing an e-bike-related membership incentive and measuring offer redemption and subsequent retention; the current trip data cannot establish customer preference independent of fleet availability.

**Guardrails:** The Phase 6 report advises against broad Winter acquisition spending based solely on annual ride volume and recommends deferring station-specific physical signage until geographic coverage is improved. It also recommends collecting fare/pass-type detail and privacy-safe repeat-customer measures before sizing unique-customer conversion opportunities.

See the complete [Phase 6 strategic recommendations and action plan](06_Act/recommendations.md) for supporting evidence, segment hypotheses, proposed experiments and KPIs, opportunity-sizing scenarios, a risk register, a data-enhancement roadmap, and a 90-day plan. Scenario sizes in that report are modeled ride-level responses—not confirmed unique customers or membership conversions.

## Tools and skills demonstrated

**Tools evidenced in project files:** Python, Pandas, NumPy, Jupyter Notebook, Tableau, Markdown, and Git/GitHub. The analysis notebook also imports Matplotlib; the documented executive visualization deliverable is the Tableau workbook and its dashboard exports.

**Portfolio skills demonstrated:**

- Translating a business question into measurable, bounded analytical questions.
- Exploring and validating multi-month trip data, including missingness, duplicate identifiers, date ranges, and duration outliers.
- Documenting cleaning choices and retaining potentially valid short trips rather than applying an arbitrary cutoff.
- Engineering temporal features and comparing group-normalized distributions.
- Communicating findings with summary tables, Tableau dashboards, QA notes, and stakeholder-oriented recommendations.
- Distinguishing observed data from interpretation, hypotheses, limitations, and proposed experiments.

## Repository map

```text
.
├── 01_Ask/
│   └── ask_notes.md
├── 02_Prepare/
│   ├── 01_data_exploration.ipynb
│   └── prepare_summary.md
├── 03_Process/
│   ├── 02_data_cleaning.ipynb
│   └── cleaning_log.md
├── 04_Analyze/
│   ├── Summary_Tables/
│   │   ├── 01_user_type_overview.csv
│   │   ├── 02_duration_summary.csv
│   │   ├── 03_duration_distribution.csv
│   │   ├── 04_weekend_weekday.csv
│   │   ├── 05_hourly_usage.csv
│   │   ├── 06_monthly_usage.csv
│   │   ├── 07_seasonal_usage.csv
│   │   ├── 08_bike_type_usage.csv
│   │   └── 09_top_day_hour_patterns.csv
│   ├── 04_analysis.ipynb
│   ├── analysis_notes.md
│   └── analysis_summary.md
├── 05_Share/
│   ├── Exports/
│   │   ├── dashboard_1_behavior_overview.png
│   │   └── dashboard_2_temporal_patterns.png
│   ├── Tableau/
│   │   └── Cyclistic Bike-Share Analysis (Aug 2025 - Jul 2026).twbx
│   ├── 05_share_data_prep.ipynb
│   ├── qa_checklist.md
│   └── share_notes.md
├── 06_Act/
│   └── recommendations.md
├── .gitignore
└── README.md
```

The local data directories `Original_Data/`, `03_Process/Cleaned_Data/`, and `05_Share/Dashboard_Data/` are excluded from Git; they are not shown as published repository folders. The Tableau-ready CSV is generated by the Share notebook but is not tracked.

## Limitations and interpretation

- **Trips are not unique people.** Public trip records do not identify individual riders, so trip totals and modeled responses must not be interpreted as unique customers or conversions.
- **Usage patterns do not prove purpose or motivation.** Commuting, leisure, tourism, and responsiveness to marketing cannot be inferred conclusively from timestamps alone.
- **No fare or pass-type detail.** The analysis cannot calculate actual profitability or savings; the business premise about member value comes from the case-study scenario. Casual single-ride and full-day pass customers are not separated.
- **Station coverage is incomplete.** Missing station names and IDs could bias a comparison limited to records with known stations.
- **One-year window.** The analysis captures one annual cycle but cannot establish that the same seasonal patterns recur in other years.
- **Descriptive analysis only.** Proposed campaigns, offers, and expected responses require controlled tests and operational/pricing validation.

## Audit and verification notes

This README’s tracked paths were checked against the repository tree. The current published inventory contains the files and exports listed above. A few source artifacts need attention before treating the notebooks as a fully reproducible pipeline: the cleaning notebook has inconsistent saved cell outputs around the final duration-filter sequence, and the Prepare summary’s raw end-station missing-value count differs from the later cleaned-data analysis count. The README uses the documented final cleaning log and the Analyze-phase percentages, and does not present the notebook outputs as freshly rerun.

The project’s public data-license terms and a Tableau Public page were not independently verified from a linked external source in the repository. Refer to the source files and data provider for current licensing details.

## Project credits

- **Case study:** Google Data Analytics Professional Certificate, Case Study 1: *How does a bike-share navigate speedy success?*
- **Scenario:** Cyclistic, a fictional Chicago bike-share company.
- **Trip data attribution in project documentation:** Motivate International Inc.
