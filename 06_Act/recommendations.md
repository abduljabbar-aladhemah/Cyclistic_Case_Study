# Cyclistic Case Study – Phase 6: Final Strategic Recommendations and Action Plan

* **Prepared by:** Marketing Analytics Team
* **Submitted to:** Lily Moreno (Director of Marketing) and the Cyclistic Executive Team
* **Validated Data Scope:** 6,032,471 cleaned and validated trip records (from an initial raw dataset of 6,037,968 records) covering August 2025 through July 2026
* **Strategic Objective:** Answer the primary business question—*"How do annual members and casual riders use Cyclistic bikes differently?"*—and translate empirical behavioral findings and interactive Tableau visualizations into an evidence-based marketing action plan to convert casual riders into annual members.

---

## 1. Executive Summary

Cyclistic's marketing leadership operates on the business premise that maximizing annual memberships is critical to long-term growth, as financial analysts have concluded that annual members are significantly more profitable than casual riders (a scenario-provided business context rather than a metric independently calculated in this dataset). Following a reproducible data cleaning pipeline that removed **5,497 invalid or out-of-scope records (0.09% of raw volume)**—comprising 128 trips outside the target date range in July 2025, 35 duplicate `ride_id` records, 29 negative-duration trips, and 5,305 extreme outlier trips exceeding 24 hours—analysis of the **6,032,471 valid trips** establishes a clear structural divergence between customer groups:

* **Annual Members (Baseline Routine Volume):** Account for **64.42%** of total recorded trips (**3,885,833 rides**). Member activity is heavily concentrated on weekdays from Monday through Friday (**76.59%**), exhibits sharp bimodal daily peaks during morning (**7:00 AM – 9:00 AM**) and late afternoon (**4:00 PM – 5:00 PM**) hours, features shorter trip durations (**12.01 minutes** mean; **8.57 minutes** median), and maintains higher relative stability across all four seasons.
* **Casual Riders (Target Conversion Pool):** Account for **35.58%** of total recorded trips (**2,146,638 rides**). Casual usage concentrates sharply during summer (**46.69%**) and on weekends (**37.86%**), peaks during midday and afternoon windows (**12:00 PM – 5:00 PM**, especially on Saturdays and Sundays), and involves substantially longer trip durations (**18.26 minutes** mean; **11.03 minutes** median).
* **Fleet-Level Behavioral Divergence (Observed via Interactive Tableau Filtering):** Cross-filtering by bicycle type reveals that casual ridership is not monolithic. Casual trips on **classic bikes** average **29.00 minutes** with **25.34%** exceeding 30 minutes and **42.11%** occurring on weekends. Conversely, casual trips on **electric bikes**—which represent **71.68%** of all casual rides—average **14.01 minutes**, with **90.73%** lasting 30 minutes or less and **63.81%** taking place on weekdays.

> **Methodological Distinction:** Throughout this report, observed empirical metrics (trip counts, within-group percentages, durations, and temporal distributions) are strictly separated from strategic hypotheses (e.g., inferred user residency, commuting purpose, or price sensitivity). Because privacy rules prohibit access to personally identifiable information (PII), all figures represent **recorded trips** rather than **unique customers**.

---

## 2. Comprehensive Evidence Matrix & Segment Breakdown

To prevent the higher overall volume of member trips (**64.42%**) from obscuring behavioral patterns among casual riders (**35.58%**), all behavioral comparisons apply **within-group percentage normalization**. The table below consolidates the core analytical outputs alongside the interactive filter states from Tableau (`All Bikes`, `Electric Bikes Only`, and `Classic Bikes Only`):

| Analytical Metric | All Bikes (Combined) | Electric Bikes Only | Classic Bikes Only | Strategic Takeaway for Marketing |
| :--- | :---: | :---: | :---: | :--- |
| **Total Validated Trips** | **6,032,471** (100.00%) | **4,146,635** (68.74%) | **1,885,836** (31.26%) | Electric bikes account for over two-thirds of total fleet activity. |
| **Annual Member Trip Share** | **64.42%** (3,885,833) | **62.89%** (Est. ~2.61M*) | **67.76%** (Est. ~1.28M*) | Members represent the majority of trips across both bicycle types. |
| **Casual Rider Trip Share** | **35.58%** (2,146,638) | **37.11%** (Est. ~1.54M*) | **32.24%** (Est. ~0.61M*) | **71.68%** of all casual trips occur on electric bikes (vs. **67.11%** for members). |
| **Mean Duration (Casual / Member)** | **18.26m** / **12.01m** | **14.01m** / **11.08m** | **29.00m** / **13.91m** | Classic casual trips average **107.0% longer** than electric casual trips (29.00m vs. 14.01m). |
| **Median Duration (Casual / Member)** | **11.03m** / **8.57m** | *Not displayed in dashboard* | *Not displayed in dashboard* | Confirms longer casual duration is structural, not merely outlier-driven. |
| **Long Trips > 30 Mins (Casual / Member)** | **13.82%** / **5.40%** (5.41%*) | **9.27%** / **4.08%** | **25.34%** / **8.12%** | Over one-quarter of classic casual rides exceed 30 minutes. |
| **Short/Moderate Trips <= 30 Mins (Casual / Member)** | **86.18%** / **94.59%** | **90.73%** / **95.92%** | **74.66%** / **91.88%** | **90.73%** of electric casual trips finish within 30 minutes. |
| **Very Short Trips < 10 Mins (Casual / Member)** | **45.45%** / **57.79%*** | *Not segmented in dashboard* | *Not segmented in dashboard* | Members rely more heavily on sub-10-minute point-to-point trips. |
| **Weekend Share (Casual / Member)** | **37.86%** / **23.41%** | **36.19%** / **23.22%** | **42.11%** / **23.80%** | Casual weekend concentration peaks at **42.11%** on classic bikes. |
| **Weekday Share (Casual / Member)** | **62.14%** / **76.59%** | **63.81%** / **76.78%** | **57.89%** / **76.20%** | Member weekday share remains stable (~76.2%–76.8%) across bike types. |
| **Summer Share (Casual / Member)** | **46.69%** / **36.48%** | **46.52%** / **36.84%** | **47.11%** / **35.75%** | Nearly half of all casual trips take place during summer across both bike types. |
| **Fall Share (Casual / Member)** | **27.35%** / **29.04%** | **26.86%** / **28.35%** | **28.61%** / **30.45%** | Fall is the second-largest usage season for both customer segments. |
| **Spring Share (Casual / Member)** | **21.59%** / **24.56%** | **22.11%** / **25.05%** | **20.29%** / **23.55%** | Spring serves as the primary seasonal ramp-up window. |
| **Winter Share (Casual / Member)** | **4.37%** / **9.92%** | **4.51%** / **9.76%** | **4.00%** / **10.25%** | Casual demand drops sharply in winter to less than half the member share. |

*\*See **Section 10 (Technical Appendix & Data Reconciliation Notes)** for exact derivation intervals of percentage-based sub-segment trip estimates (`~1,538.7K–1,538.8K` electric casual, `~2,607.8K–2,607.9K` electric member, `~607.8K–608.0K` classic casual, and `~1,277.8K–1,278.0K` classic member), rounding reconciliation between Python (`5.40%`) and Tableau (`5.41%`), and verification notes on extended duration buckets.*

---

## 3. Target Persona Micro-Segmentation (Analytical Hypotheses)

By cross-tabulating **bicycle type × trip duration × day type** from the Tableau dashboards, the casual trip pool (**2,146,638 rides**) can be organized into three operational targeting segments. *Note: While the behavioral metrics below are observed facts, behavioral characterizations regarding residency, repeat usage, and price sensitivity are strategic hypotheses that require post-ride survey or account-level verification.*

1. **Segment A – Short-Duration Electric Bike & Weekday Casual Trips (Primary Conversion Hypothesis):**
   * **Observed Behavioral Profile:** Electric bikes account for **71.68%** of all casual trips (Est. **~1,538,710–1,538,816 rides** based on rounded shares). Within electric-bike casual trips, the average duration is **14.01 minutes**, **90.73%** finish in 30 minutes or less, and **63.81%** take place on weekdays (Monday–Friday).
   * **Strategic Hypothesis:** Casual riders taking short, weekday electric-bike trips exhibit usage patterns closely aligned with annual members (**11.08-minute** electric average; **76.78%** weekday share). We hypothesize that a substantial portion of these trips are taken by local residents using Cyclistic for routine mobility who could be converted through e-bike fee incentives.
2. **Segment B – Extended-Duration (> 30 Minutes) & Weekend Afternoon Classic Bike Trips (Value-Savings Hypothesis):**
   * **Observed Behavioral Profile:** Trips exceeding 30 minutes represent **13.82%** of all casual rides (Est. **~296,665 trips**) versus **5.40%** (`5.41%` dashboard display) for members. When filtered to **classic bikes**, casual average duration rises to **29.00 minutes**, **25.34%** of trips exceed 30 minutes, and weekend share reaches **42.11%**, peaking on Saturday and Sunday afternoons (**12:00 PM – 5:00 PM**).
   * **Strategic Hypothesis:** Repeat local casual riders within this long-duration segment likely incur higher cumulative pass or time-extension charges under temporary passes and represent prime candidates for cost-savings messaging. *(Verification Requirement: Because the public dataset does not include fare tables or overage fee rules, financial savings claims must be calibrated against Cyclistic's internal pricing schedule before deployment.)*
3. **Segment C – One-Time Summer Tourists & Transient Visitors (Exclusion Hypothesis):**
   * **Observed Behavioral Profile:** Nearly half of all casual rides (**46.69%**, Est. **~1,002,265 trips**) occur during the summer months.
   * **Strategic Hypothesis:** A portion of summer weekend and long-duration casual activity is generated by out-of-town visitors who are unlikely to purchase an annual membership regardless of discounting. Filtering out non-residents via lightweight in-app prompts or billing zip codes is essential to protect marketing efficiency.

---

## 4. Top 3 Prioritized Strategic Recommendations

Each recommendation below is structured to meet executive approval criteria: **Strategic Objective**, **Observed Supporting Evidence**, **Actionable Execution Plan**, **Methodological Boundaries & Limitations**, and **Proposed Experimental Design & KPIs**.

---

### Recommendation 1 (Priority 1): Synchronize Digital Acquisition Campaigns with Peak Summer Demand and Weekend Afternoon Usage Windows

#### 1. Strategic Objective
Concentrate digital marketing spend and in-app conversion prompts during the seasonal, daily, and hourly windows when casual riding activity reaches peak density, while maintaining secondary weekday late-afternoon touchpoints.

#### 2. Observed Supporting Evidence
* **Seasonal Concentration:** Summer accounts for **46.69%** of all casual trips (Est. **~1,002,265 rides**), compared to **36.48%** for annual members. Combined with Fall (**27.35%**) and Spring (**21.59%**), **95.63%** of casual trips occur outside Winter, which drops to **4.37%** (vs. **9.92%** for members).
* **Weekend Divergence:** Weekend trips (Saturday and Sunday) account for **37.86%** of casual usage versus **23.41%** for members, rising to **42.11%** among classic-bike casual trips.
* **Hourly & Day × Hour Heatmap Peaks:** The `Hourly Usage` curve and `Day x Hour Heatmap` confirm that while member activity peaks during weekday morning (**7:00 AM – 9:00 AM**) and late afternoon (**4:00 PM – 5:00 PM**) windows, casual activity builds steadily from **12:00 PM to 5:00 PM**, reaching its highest intensity across the entire year on **Saturday and Sunday afternoons**.

#### 3. Actionable Execution Plan
1. **Weekend Afternoon Dayparting:** Schedule paid social media ads and in-app upgrade prompts across two primary windows: a pre-weekend planning window (**Friday evenings, 6:00 PM – 9:00 PM**) and the peak active riding window (**Saturdays and Sundays, 11:30 AM – 5:00 PM**).
2. **Weekday Late-Afternoon Retargeting:** Because **62.14%** of casual trips still occur across the five weekdays—with heatmap density peaking between **4:00 PM and 6:00 PM**—deploy a secondary weekday late-afternoon campaign targeting casual weekday riders with routine-oriented membership messaging.
3. **Late-Spring to Early-Summer Ramp-Up (May – June):** Launch annual membership acquisition campaigns during late Spring (**21.59%** of casual volume in Spring) and early Summer to capture casual riders at the start of the warm-weather riding cycle rather than waiting until late summer.

#### 4. Methodological Boundaries & Limitations
* **Ride Timing vs. Ad Receptivity:** Trip timestamps (`started_at`) measure when bicycles are physically unlocked, not when users are most receptive to marketing messages or what their trip purpose is (morning and afternoon peaks do not prove commuting).
* **Single-Year Observation Window:** Data covers 12 consecutive months (August 2025 – July 2026); single-year seasonal shares do not guarantee identical monthly proportions in future years.

#### 5. Proposed A/B Test & KPIs
* **Experimental Design:** Conduct a randomized controlled A/B test during Spring and Summer among casual app users, comparing membership upgrade offers delivered during **Saturday afternoon peak hours (12:00 PM – 5:00 PM)** (Treatment) against standard mid-week delivery slots (Control).
* **Primary KPIs:** Click-through rate (CTR), annual membership conversion rate (%), and customer acquisition cost (CAC).
* **Guardrail Metric:** Push-notification opt-out rate to ensure peak-hour messaging does not degrade user experience.

---

### Recommendation 2 (Priority 2): Deploy Post-Ride "Long-Trip Cost-Savings Calculators" Targeting Casual Trips Exceeding 30 Minutes

#### 1. Strategic Objective
Convert long-duration casual riders—particularly those riding classic bikes for over 30 minutes—by demonstrating the cumulative financial value of an annual membership immediately following extended trips.

#### 2. Observed Supporting Evidence
* **Mean and Median Duration Gap:** Casual trips average **18.26 minutes** compared to **12.01 minutes** for members (a **52.04%** longer mean duration), while median duration is **11.03 minutes** for casual riders versus **8.57 minutes** for members.
* **Over-Representation in Long Trips (> 30 Minutes):** Trips lasting longer than 30 minutes represent **13.82%** of casual rides (Est. **~296,665 trips**), more than **2.5 times** the member share of **5.40%** (**5.41%** in dashboard rounding). Conversely, extended analysis notes indicate that short trips under 10 minutes account for **57.79%** of member rides versus **45.45%** of casual rides.
* **Classic Bike Duration Spike:** Filtering `Dashboard 1` to **Classic Bikes** reveals that casual riders average **29.00 minutes** per trip (vs. **13.91 minutes** for members), with **25.34%** of classic casual rides exceeding 30 minutes (compared to **8.12%** for members and **9.27%** for electric casual rides).

#### 3. Actionable Execution Plan
1. **Automated Post-Ride Savings Comparison (Subject to Internal Pricing Rules):** Configure the Cyclistic mobile app to trigger a customized post-ride summary screen whenever a casual trip exceeds **25 to 30 minutes**, comparing the actual pass and time-extension charges incurred against what the trip would have cost under an annual membership.
2. **24-Hour Ride-Credit Rollover Concept:** Test a limited-time promotional mechanism allowing casual riders who complete a trip over 30 minutes to apply a portion of that completed trip's cost as a credit toward an annual membership upgrade within 24 hours.

#### 4. Methodological Boundaries & Limitations
* **Trips vs. Unique Customers (Privacy Constraint):** Due to data-privacy restrictions prohibiting access to credit card numbers or user IDs, the **2,146,638 casual trips** and **~296,665 long casual trips** represent trip events, not unique individuals. The dataset cannot establish how many long trips an individual casual rider takes per month.
* **Unobserved Pricing & Residency Data:** Historical trip logs do not distinguish between single-ride passes and full-day passes, nor do they capture fare amounts paid, overage thresholds, or whether a rider is a Chicago resident versus a tourist.

#### 5. Proposed A/B Test & KPIs
* **Experimental Design:** Deploy a brief, 1-click post-ride in-app survey for casual riders completing trips over 20–30 minutes to identify local residents and assess price sensitivity. Concurrently, run an A/B test among local casual users completing >30-minute trips: Group A receives a standard digital receipt, while Group B receives the personalized **Post-Ride Cost-Savings Calculator + 24-Hour Rollover Offer**.
* **Primary KPI:** Post-ride membership upgrade conversion rate within 24 hours of trip completion, segmented by classic vs. electric bike trips.
* **Guardrail Metric:** Net pass and time-extension revenue per casual user to ensure promotional credits do not cannibalize high-margin tourist day-pass revenue.

---

### Recommendation 3 (Priority 3): Leverage High Electric Bike Adoption as a Membership Upgrade Incentive

#### 1. Strategic Objective
Capitalize on strong electric bike adoption among casual riders (**71.68%** of casual volume) by incorporating e-bike fee incentives into annual membership onboarding packages, specifically targeting weekday and short-duration casual e-bike users.

#### 2. Observed Supporting Evidence
* **Dominant Share of Casual Activity:** Electric bikes account for **71.68%** of all casual trips (Est. **~1,538,710–1,538,816 rides**) compared to **28.32%** for classic bikes.
* **Elevated Casual Representation within the E-Bike Fleet:** When `Dashboard 1` is filtered to `Electric Bike` (**4,146,635 total rides**), casual riders account for **37.11%** of trips, compared to **32.24%** on classic bikes.
* **Member-Like Temporal Profile:** Among casual electric-bike trips, average duration is **14.01 minutes** (vs. **11.08 minutes** for members), **90.73%** last 30 minutes or less, and **63.81%** occur on weekdays.

#### 3. Actionable Execution Plan
1. **E-Bike Onboarding Perk Bundle:** Introduce a promotional membership upgrade offer for casual electric-bike users featuring **"Waived E-Bike Unlock Fees (or Bonus E-Bike Minutes) for the First 30 Days"** upon subscribing to an annual membership (calibrated to internal unit economics).
2. **Preferential E-Bike Rate Messaging:** Highlight member-exclusive per-minute rate advantages on electric bikes inside the app checkout flow whenever a casual rider selects an electric bike on a weekday.

#### 4. Methodological Boundaries & Limitations
* **Modest Between-Group Percentage Difference:** Annual members also use electric bikes for the majority of their trips (**67.11%** vs. **71.68%** for casual riders—a difference of **4.57 percentage points**). Consequently, bicycle type is classified methodologically as a **supporting engagement hook** rather than a primary standalone differentiator.
* **Supply & Fleet Availability Confounding:** Trip logs do not indicate whether higher electric bike usage reflects pure consumer preference or higher physical availability of electric bikes across service zones at the time of rental.

#### 5. Proposed A/B Test & KPIs
* **Experimental Design:** Run a controlled promotional test targeting casual riders immediately after completing a weekday electric-bike trip: Variant A offers a standard flat percentage discount on annual membership, while Variant B offers the **30-Day E-Bike Unlock/Minute Bundle**.
* **Primary KPIs:** Offer redemption rate (%) and 90-day member retention rate.

---

## 5. Budget-Saving Guardrails: What Marketing Should NOT Do

Protecting marketing capital from low-return deployment is as critical as identifying growth channels. Based on the empirical evidence, we recommend two strict spending guardrails:

1. **Do Not Launch Broad Paid-Media Acquisition Campaigns During Winter (December – February):**
   * **Empirical Basis:** Casual riding contracts to just **4.37%** of annual casual volume during Winter (**4.51%** on electric bikes and **4.00%** on classic bikes), compared to **46.69%** in Summer. Because the active pool of casual riders shrinks by more than 90% relative to Summer, deploying large mass-market acquisition budgets in Winter faces severely restricted addressable reach (and risks lower campaign efficiency). Winter marketing efforts should instead focus on low-cost digital retargeting, member retention, and technical preparation for Spring/Summer campaigns.
2. **Do Not Allocate Budget to Station-Specific Physical Signage Based on Current Station Name Logs:**
   * **Empirical Basis:** Data quality audits revealed missing station names and IDs in **21.11%** of cleaned start-station records and **22.07%** of cleaned end-station records (`21.09%` and `22.14%` in the raw dataset prior to cleaning). Selecting physical stations for out-of-home (OOH) advertising based solely on incomplete station-name rankings risks geographic bias. Physical station campaigns should be deferred until GPS coordinate-to-zone mapping is completed (see Section 8.1 and Section 10.3).

---

## 6. Opportunity Sizing & Scenario Sensitivity Matrix

Because the dataset records **individual trips (`n = 2,146,638` casual trips)** rather than **unique customers**, the matrix below models **targeted ride-level campaign responses** across three sensitivity tiers (1.0%, 2.5%, and 5.0% response rates).

> **Strict Interpretation Warning:** The scenario figures below represent **modeled ride-level engagement/response events**, **NOT confirmed unique membership conversions**. Converting ride-level responses into unique new annual members requires dividing by the average trip frequency per casual user once anonymized user-level tracking is established.

| Targetable Casual Pool | Derivation Formula (`Casual Trips × Share`) | Estimated Annual Pool Size (Recorded Trips*) | Conservative Scenario (1.0% Ride Response) | Baseline Scenario (2.5% Ride Response) | Ambitious Scenario (5.0% Ride Response) | Implementation Priority & Effort |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1. Summer Peak Casual Trips (46.69%)** | `2,146,638 × 46.69%` | **~1,002,265 trips** | 10,023 ride responses | 25,057 ride responses | 50,113 ride responses | **Priority 1** (High Volume / Low Technical Effort) |
| **2. Long-Duration Casual Trips > 30 Mins (13.82%)** | `2,146,638 × 13.82%` | **~296,665 trips** | 2,967 ride responses | 7,417 ride responses | 14,833 ride responses | **Priority 2** (High Value / Moderate App Engineering Effort) |
| **3. Electric-Bike Casual Trips (71.68%)** | `2,146,638 × 71.68%` | **~1,538,710 trips*** | 15,387 ride responses | 38,468 ride responses | 76,936 ride responses | **Priority 3** (Broad Reach / Requires Perk Margin Calibration) |

*\*Note on Pool Estimates & Overlap: Pool sizes are derived from rounded percentage shares (`~1,538,710` when calculated as `2,146,638 × 71.68%`, or `~1,538,816` when calculated as `4,146,635 × 37.11%`; see Section 10.1). Because these three behavioral pools overlap substantially (e.g., summer trips that also use electric bikes or exceed 30 minutes), rows must not be summed together.*

---

## 7. Strategic Risk Register & Mitigation Plan

| Identified Strategic Risk | Potential Business Impact | Proactive Mitigation & Control Mechanism |
| :--- | :--- | :--- |
| **1. Revenue Cannibalization from Tourists & High-Margin Pass Buyers** | Offering aggressive upgrade discounts or rollover credits to short-term visitors or infrequent riders who would otherwise pay full day-pass and time-extension rates. | Gate promotional conversion offers behind a local billing zip-code check, an in-app residency prompt, or a multi-trip threshold (e.g., triggered only after a user's second or third trip). |
| **2. Seasonal Winter Churn Among Summer Converts** | Newly converted summer members may perceive low utility during Winter (when casual share drops to **4.37%**) and cancel auto-renewal. | Structure offers around **annual commitments** (rather than monthly passes) and emphasize year-round value across Spring (**21.59%**) and Fall (**27.35%**) shoulder seasons. |
| **3. Geographic Bias from Incomplete Station Name Logs** | Misallocating local marketing budgets if station-level rankings are used without accounting for the **21.11%** start-station and **22.07%** end-station missingness. | Restrict initial campaigns to digital and in-app channels until GPS coordinate-to-zone spatial mapping (`start_lat`/`start_lng`) is completed by data engineering. |

---

## 8. Data Engineering & Analytics Enhancement Roadmap

To address the fourth guiding question of the Act phase (*"Is there additional data you could use to expand on your findings?"*), we recommend three high-priority data infrastructure enhancements, subject to technical and privacy review:

1. **Spatial Geofencing & Reverse-Geocoding for Missing Station Records:**
   * **Current Gap:** **21.11%** of start stations and **22.07%** of end stations are missing in the cleaned dataset, whereas `start_lat` and `start_lng` are fully populated and `end_lat`/`end_lng` have only minimal missingness.
   * **Recommended Action & Technical Caveat:** Implement spatial geofencing in the data pipeline to map raw latitude/longitude coordinates to Cyclistic docking station polygons or neighborhood service grids. *Technical Validation Note:* Because electric bikes can be legitimately locked to public racks outside physical docking stations, spatial clustering should distinguish between "docked station proximity" and "out-of-station e-bike lock-up zones."
2. **Privacy-Safe Anonymized Rider Identifiers (Hashed User Tokens):**
   * **Current Gap:** Public trip records cannot link multiple single-ride or full-day passes to the same individual.
   * **Recommended Action & Privacy Governance:** Subject to legal and data-privacy review under Cyclistic's data governance policy, generate a non-reversible, salted cryptographic hash (`hashed_user_id`) in the internal analytics warehouse to measure casual trip frequency per user, customer lifetime value (LTV), and true user-level conversion rates without exposing PII.
3. **Pass-Type Disaggregation (`Single-Ride` vs. `Full-Day` Pass Split) & Fare Logging:**
   * **Current Gap:** Both temporary pass types are merged under the single `casual` label, and fare/overage amounts are not recorded.
   * **Recommended Action:** Separate `casual` records into `single_ride_pass` and `full_day_pass` subcategories and log actual fare/extension charges so marketing can determine how each pass type contributes to the **13.82%** of casual trips exceeding 30 minutes.

---

## 9. 90-Day Phased Implementation Roadmap

| Phase & Timeline | Core Workstreams & Deliverables | Target Segment / Owner | Key Milestone & Success Gate |
| :--- | :--- | :--- | :--- |
| **Days 1–30: Technical Foundation & Experiment Setup** *(Late Winter / Early Spring)* | - Build in-app **Post-Ride Cost-Savings Calculator** trigger for casual trips > 25–30 mins (calibrated to internal fare rules).<br>- Add 1-click in-app survey (local resident vs. visitor; trip motivation).<br>- Initiate GPS coordinate-to-zone spatial mapping for missing station records (**21.11% / 22.07%**). | Marketing Analytics, Mobile App Engineering, & Data Engineering | Tracking instrumentation, survey prompts, and A/B test cohorts verified in staging prior to Spring ramp-up. |
| **Days 31–60: Controlled Pilot & A/B Testing** *(Spring Ramp-Up – 21.59% Casual Share)* | - Launch **Test 1:** Saturday afternoon (**12:00 PM – 5:00 PM**) vs. weekday campaign delivery.<br>- Launch **Test 2:** Long-duration (> 30 mins) cost-savings receipt vs. standard receipt.<br>- Launch **Test 3:** Weekday e-bike unlock fee waiver vs. standard discount. | Marketing Analytics & Digital Acquisition Team | 4-week statistical readout identifying winning creative, timing window, and promotional structure by CAC and conversion lift. |
| **Days 61–90+: Full-Scale Summer Deployment** *(Summer Peak – 46.69% Casual Share)* | - Scale winning campaign variants across full summer casual volume.<br>- Concentrate classic-bike savings offers on **Saturday/Sunday afternoon peaks (12:00 PM – 5:00 PM)** and e-bike perks on **weekday casual riders**. | Director of Marketing (Lily Moreno) & Growth Marketing Team | Maximize net annual membership conversions during the peak summer demand window while maintaining target CAC guardrails. |

---

## 10. Technical Appendix: Data Audit & Stage Reconciliation Log

To ensure complete auditability across all six project directories (`01_Ask` through `06_Act`), this appendix documents the mathematical reconciliations between raw exploration (`02_Prepare`), data cleaning (`03_Process`), statistical summaries (`04_Analyze`), and Tableau visualizations (`05_Share`):

1. **Sub-Segment Trip Count Estimation (`member_casual` × `rideable_type`):**
   * In `Dashboard 1`, filtering to `Electric Bike` (`4,146,635` trips) displays `37.11%` Casual (`~1,538,816` implied trips) and `62.89%` Member (`~2,607,819` implied trips), while `04_Analyze` / `05_Share` notes report that electric bikes represent `71.68%` of all `2,146,638` casual trips (`~1,538,710` implied trips) and `67.11%` of all `3,885,833` member trips (`~2,607,783` implied trips).
   * Mathematically, both 2-decimal rounded percentages are simultaneously satisfied by any exact integer count of electric-bike casual trips within the interval **`[1,538,609, 1,538,817]`** (and electric-bike member trips within **`[2,607,612, 2,607,976]`**). Exact unrounded integers can be queried directly from the cleaned dataframe via `pd.crosstab(df['member_casual'], df['rideable_type'], margins=True)`.
2. **Stage Transition Differences (`02_Prepare` Raw vs. `03_Process` / `04_Analyze` Cleaned):**
   * **Rider Share Shift (`64.37% / 35.63%` Raw -> `64.42% / 35.58%` Cleaned):** Removing `5,497` invalid/outlier records (specifically the `5,305` extreme trips exceeding 24 hours, which occurred disproportionately among casual classic-bike rentals) increased the cleaned member share by `0.05` percentage points.
   * **Bike Type Totals (`4,146,731` Electric / `1,891,237` Classic Raw -> `4,146,635` Electric / `1,885,836` Classic Cleaned):** Exactly `96` electric-bike records and `5,401` classic-bike records were removed during cleaning ($96 + 5,401 = 5,497$ total exclusions).
   * **Missing Station Percentages (`21.09%` Start / `22.14%` End Raw -> `21.11%` Start / `22.07%` End Cleaned):** Retaining `1,273,200` missing start-station records across the smaller cleaned denominator (`6,032,471` vs. `6,037,968` raw) shifts the start-station missing percentage from `21.0866%` (`21.09%`) to `21.1058%` (`21.11%`). Conversely, end-station missingness decreased from `22.14%` (`1,336,777` raw rows) to `22.07%` (`~1,331,366` cleaned rows) because the majority of the `5,305` removed >24-hour trips also lacked end-station names.
3. **Rounding & Additional Bucket Reconciliations:**
   * **Member `> 30 Mins` Share (`5.40%` vs. `5.41%`):** Python summary tables report `5.40%` for member trips over 30 minutes, whereas Tableau's 100% stacked bar chart displays `5.41%` alongside `94.59%` (`<= 30 Mins`) so the displayed labels sum to `100.00%`.
   * **Classic Casual Seasonal Sum (`100.01%`):** In `Dashboard 2` (`Classic Bike` filter), the four casual seasonal percentages (`20.29%` Spring + `47.11%` Summer + `28.61%` Fall + `4.00%` Winter) sum to `100.01%` due to independent 2-decimal rounding of each bar label.
   * **Verification Checklist for Notebook Repository:** Prior to final release, confirm in `04_Analyze` that the extended `< 10 Mins` duration bucket (`45.45%` casual vs. `57.79%` member) and the missing-station breakdown by `rideable_type` are included in the exported summary tables.