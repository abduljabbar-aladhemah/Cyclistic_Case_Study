# Cyclistic Case Study – Phase 6: Evidence-Based Recommendations and Experiment Plan

* **Prepared by:** Marketing Analytics Team
* **Submitted to:** Lily Moreno (Director of Marketing) and the Cyclistic Executive Team
* **Validated data scope:** 6,032,471 cleaned trip records covering August 2025 through July 2026
* **Business question:** *How do annual members and casual riders use Cyclistic bikes differently?*
* **Business objective:** Use the descriptive findings to identify and test responsible opportunities to convert casual riders to annual memberships. This analysis does not measure campaign effects or establish expected conversion outcomes.

---

## 1. Executive Summary

The descriptive analysis finds different trip-use patterns between casual riders and annual members. Members account for 64.42% of recorded trips (3,885,833), while casual riders account for 35.58% (2,146,638). Casual trips have longer mean duration, a higher weekend share, and greater seasonal concentration in summer. Most casual trips are on electric bikes, although the difference from members' electric-bike share is modest.

These are **trip-level observations**, not counts of unique people. The data does not establish who is a repeat rider, a local resident, or a likely subscriber. It also does not include campaign exposure, pass type, fares, membership economics, or campaign outcomes. Accordingly, the recommendations below are **testable marketing hypotheses**, not proven conversion strategies. Any offer or savings claim requires pricing and financial validation before customer use.

### Evidence labels used in this report

- **Verified finding:** A descriptive result in the analysis tables or documented Share-phase outputs.
- **Interpretation:** A possible business meaning of a finding; it is not established by trip data alone.
- **Experiment hypothesis:** A proposed intervention to evaluate using a controlled test.
- **Illustrative scenario:** Arithmetic based on explicitly assumed response percentages; not a forecast or measured result.

---

## 2. Verified Evidence Snapshot

Percentages below are within the relevant rider group unless otherwise noted. Counts refer to trips, not people.

| Measure | Casual | Annual member | Evidence / qualification |
|---|---:|---:|---|
| Share of all recorded trips | 35.58% (2,146,638) | 64.42% (3,885,833) | `01_user_type_overview.csv` |
| Mean / median trip duration | 18.26 / 11.03 min | 12.01 / 8.57 min | `02_duration_summary.csv` |
| Trips longer than 30 minutes | 296,648 (13.82%) | 210,075 (5.41%) | `03_duration_distribution.csv`; member rate is calculated from exact counts |
| Weekend share | 37.86% | 23.41% | `04_weekend_weekday.csv` |
| Weekday share | 62.14% | 76.59% | `04_weekend_weekday.csv` |
| Summer share | 46.69% (1,002,169 trips) | 36.48% | `07_seasonal_usage.csv` |
| Winter share | 4.37% | 9.92% | `07_seasonal_usage.csv` |
| Electric-bike share of group trips | 71.68% (1,538,700 trips) | 67.11% | `08_bike_type_usage.csv`; modest share difference, not proof of preference |

The monthly and hourly tables and the day-by-hour summary document the observed timing distributions. In particular, casual activity is concentrated on Saturday afternoons, while member activity is more concentrated on weekday commute-time hours. Ride times do **not** establish trip purpose or advertising receptivity.

### Bike-type dashboard findings

The Share-phase documentation reports the interactive dashboard's bike-type-filtered results: electric-bike trips include 37.11% casual and 62.89% member trips; classic-bike trips include 32.24% casual and 67.76% member trips. Casual mean duration is reported as 14.01 minutes on electric bikes and 29.00 minutes on classic bikes; the corresponding member means are 11.08 and 13.91 minutes. These dashboard results are documented in `05_Share/share_notes.md` and `05_Share/qa_checklist.md`. They are descriptive and do not show that bike type causes conversion intent.

### Source files

- Analysis summary: [`04_Analyze/analysis_summary.md`](../04_Analyze/analysis_summary.md)
- Analysis notes: [`04_Analyze/analysis_notes.md`](../04_Analyze/analysis_notes.md)
- Summary tables: [`04_Analyze/Summary_Tables/`](../04_Analyze/Summary_Tables/)
- Tableau sharing notes: [`05_Share/share_notes.md`](../05_Share/share_notes.md)
- Share QA checklist: [`05_Share/qa_checklist.md`](../05_Share/qa_checklist.md)

---

## 3. Strategic Hypotheses and Target Segments

These segments describe **trip patterns** and are not deduplicated customer audiences.

1. **Casual trips during summer and on weekend afternoons** — a candidate context for testing message timing, given summer accounts for 46.69% of casual trips and weekend share is 37.86%. The data cannot identify local riders, visitors, or the best advertising time.
2. **Casual trips longer than 30 minutes, especially classic-bike trips** — a candidate context for testing a transparent membership-value comparison, provided fare and eligibility rules can be validated. The trip records do not show actual trip charges or whether the same person rides repeatedly.
3. **Casual electric-bike trips** — a potential segment for testing a membership message or offer. Electric bikes account for 71.68% of casual trips versus 67.11% of member trips, a 4.57 percentage-point difference. This does not establish customer preference or incentive effectiveness.

No tourist or transient-rider segment can be identified from the available fields. Do not exclude riders or target them as visitors based only on season, day, or duration.

---

## 4. Prioritized Recommendations: Controlled Marketing Experiments

### Recommendation 1 — Test campaign timing using observed ride patterns as candidate windows

**Verified evidence.** Casual riders have a higher weekend share than members (37.86% versus 23.41%). Summer represents 46.69% of casual trips (1,002,169 trips), and the day-by-hour analysis identifies Saturday afternoon as a high-activity period. Casual trip counts are also concentrated from midday into the afternoon.

**Interpretation.** Summer, weekend, and afternoon activity can inform candidate campaign windows. It does not show when riders are most receptive to messages or whether delivery at a ride-activity peak will perform better.

**Experiment hypothesis.** Among eligible casual app users, a membership message delivered in a candidate window informed by observed activity may produce a different customer-level conversion rate than the same message delivered in an alternative window or a control condition.

**Proposed test.** Compare one or more candidate windows (for example, weekend afternoon versus a separately selected comparison window) while keeping offer, audience eligibility, and message content consistent. Consider seasonal timing as a separate test factor rather than assuming summer is optimal. Do not treat Friday evening as an analysis-identified peak; the available findings do not establish that window.

**Required validation and measurement.** Log eligible customers, assignment, campaign delivery and exposure, any offer shown, and subsequent membership outcome using a privacy-safe customer-level identifier where permitted. Predefine attribution rules and analysis before launch. Measure incremental new annual memberships and customer-level conversion against a randomized control; also track customer acquisition cost (CAC), campaign cost, retention, and notification opt-out rate.

**Risks and decision.** Ride starts are not measures of ad receptivity; one customer may generate many trips and exposures. Monitor notification opt-outs and customer complaints. Scale only if the controlled test shows a credible incremental membership and financial result under the organization's pre-established decision criteria; otherwise revise or stop.

### Recommendation 2 — Validate and test a post-ride membership-value comparison

**Verified evidence.** Casual mean and median durations are 18.26 and 11.03 minutes, versus 12.01 and 8.57 minutes for members. There are 296,648 casual trips over 30 minutes (13.82% of casual trips). The dashboard reports that 25.34% of classic-bike casual trips exceed 30 minutes; this is a filtered dashboard share, not a count of unique customers.

**Interpretation.** Longer casual trips provide a reasonable context in which to investigate whether a membership comparison is useful. Duration alone does not establish extra charges, cumulative spend, or potential savings.

**Experiment hypothesis.** If Cyclistic can calculate an accurate, eligible comparison from actual product rules and transaction data, presenting that comparison after a qualifying trip may affect membership consideration or conversion relative to a control.

**Preconditions.** Before showing any savings statement, validate current membership prices and benefits, single-ride and day-pass rules, e-bike charges, time-extension fees, eligibility, and the customer's actual applicable fare. Do not assume all casual riders use the same pass or pay the same fare. Finance and product owners should validate calculation logic and unit economics. Any ride-credit concept is unvalidated and requires a separate margin and cannibalization review before testing.

**Proposed test and KPIs.** Only after those preconditions are met, compare an accurate post-ride explanation or value calculator with a suitable control among eligible casual customers. Track customer-level incremental membership conversion, offer engagement/redemption if applicable, CAC, incremental revenue, retention, incentive and campaign costs, and net revenue after displaced pass or extension revenue. Do not use a savings claim if a valid customer-specific calculation is unavailable.

**Risks and decision.** A promotion could subsidize purchases that would have occurred anyway or displace existing pass revenue. Monitor net incremental revenue and customer complaints. Scale, revise, or stop according to pre-established conversion, financial, and customer-experience criteria; do not infer success from ride counts or clicks alone.

### Recommendation 3 — Test an e-bike-specific membership message or incentive only after validation

**Verified evidence.** Casual riders made 1,538,700 electric-bike trips, 71.68% of their trips. Members' electric-bike share is 67.11%. In the filtered dashboard, casual electric-bike mean duration is 14.01 minutes, compared with 11.08 minutes for members; 90.73% of casual electric-bike trips are 30 minutes or less. These figures describe rides, not stated preferences.

**Interpretation.** E-bike use is a plausible basis for a message test because it is common in the casual trip data. The 4.57 percentage-point share difference is modest and does not prove that e-bike riders prefer membership or will respond to a perk.

**Experiment hypothesis.** A clearly explained e-bike membership message, or a validated and financially approved incentive, may perform differently from a standard membership message among eligible casual customers.

**Preconditions and test.** Confirm current e-bike membership benefits, fees, offer eligibility, product availability, and expected margin impact before making claims or offering waived fees/bonus minutes. Treat any perk as an experimental concept, not a committed benefit. Where privacy-safe identifiers permit, randomize eligible customers—not individual rides—to message/offer and control groups.

**KPIs and safeguards.** Measure incremental customer-level membership conversion, CAC, offer redemption, incremental revenue after incentive and campaign costs, membership retention, and customer notification opt-outs. Compare e-bike and non-e-bike segments only where customer-level exposure and eligibility are reliably recorded. Monitor cannibalization and fleet availability. Scale only if the test demonstrates incremental value under pre-established criteria.

---

## 5. Marketing Investment Guardrails

1. **Winter investment:** Casual trips make up 4.37% of the casual annual trip total in winter, compared with 46.69% in summer. This supports cautious planning and testing, not a ban on winter acquisition campaigns. Adjust investment based on measured incremental acquisition cost, conversion, revenue, and retention rather than seasonal trip share alone.
2. **Station-based targeting:** Start-station name/ID information is missing for 21.11% of cleaned records and end-station information for 22.07%. This limits reliable station comparisons using this dataset. Do not use these incomplete fields alone to allocate station-specific signage budgets; obtain and validate more complete location data. The analysis does not establish that physical signage is ineffective.
3. **Customer experience and economics:** Do not send unconsented or excessive push notifications. Validate all price statements and incentives, and account for offer expense and revenue cannibalization before launch.

---

## 6. Illustrative Ride-Response Arithmetic — Not Forecasts

The table below retains the former 1%, 2.5%, and 5% rates solely as **illustrative assumptions** applied arithmetically to exact ride pools. These are not observed response rates, forecasts, customer counts, unique engagements, or membership conversions. The same person may generate multiple trips; the pools overlap (for example, summer electric-bike trips may also be long rides); and the dataset cannot deduplicate riders. The figures therefore should not be used as a business outcome forecast or campaign budget case.

| Illustrative trip pool | Exact trip count | 1% assumed ride-response events | 2.5% assumed ride-response events | 5% assumed ride-response events |
|---|---:|---:|---:|---:|
| Casual summer trips | 1,002,169 | ~10,022 | ~25,054 | ~50,108 |
| Casual trips over 30 minutes | 296,648 | ~2,966 | ~7,416 | ~14,832 |
| Casual electric-bike trips | 1,538,700 | ~15,387 | ~38,468 | ~76,935 |

Counts are rounded to the nearest whole event. To estimate customer-level conversion, future measurement requires privacy-safe customer identifiers, deduplicated eligible-customer counts, campaign assignment and exposure records, actual membership conversion outcomes, and defined attribution rules. Even then, incremental conversion must be estimated against an appropriate control group; a response percentage applied to trips is not a substitute.

---

## 7. Measurement Framework and Experiment Governance

Before launch, establish the eligible customer population, customer-level randomization unit where privacy-safe identifiers and consent permit, control condition, campaign exposure logging, outcome definitions, and analysis approach. Define the attribution rules and business decision criteria before reviewing results. This report does not prescribe sample sizes, attribution periods, or financial thresholds because the required inputs are not available here.

| Measurement | Definition / use |
|---|---|
| Incremental new annual memberships | Difference in new memberships between randomized treatment and control, at customer level and net of existing members where identifiable. |
| Customer-level conversion rate | Eligible unique customers who become members divided by eligible unique customers assigned/exposed, with the denominator and attribution rules specified in advance. |
| Customer acquisition cost | Campaign and incentive costs divided by incremental new memberships, not ride responses or clicks. |
| Campaign exposure and attribution | Record assignment, delivery, exposure, and outcome events; define attribution rules in advance and apply consistently. |
| Offer redemption | Track eligible customers and redemptions; redemption is an intermediate measure, not proof of incremental conversion. |
| Membership retention | Follow converted customers using an agreed observation definition; evaluate whether acquired members remain active. |
| Incremental revenue and costs | Measure incremental membership revenue and relevant pass revenue against campaign, incentive, and operating costs using validated financial data. |
| Revenue cannibalization | Assess whether offers replace full-price passes, time-extension revenue, or memberships that would otherwise have occurred. |
| Customer experience | Track push-notification opt-outs, complaints, and other relevant negative responses as safeguards. |

Use a customer-level rather than ride-level randomization unit when a privacy-safe identifier makes it feasible, so a repeat rider is not assigned to conflicting variants. If that is not possible, do not claim customer-level causal conversion results; design an alternative with analytics and privacy review.

**Decision framework:** Scale only when the controlled experiment demonstrates incremental customer-level memberships and acceptable net economics without breaching customer-experience safeguards. Revise when the results are inconclusive or a correctable implementation issue is identified. Stop when results show no incremental benefit, unacceptable revenue cannibalization, invalid price claims, or unacceptable customer harm. Numeric thresholds must be set by the business before testing; none are inferred here.

---

## 8. Data and Analytics Enhancements

The following data would improve targeting and evaluation, subject to privacy, legal, and governance review:

1. **Privacy-safe customer linkage:** A permitted, secure identifier to distinguish repeat customers from trip events and support customer-level experiment assignment and retention measurement. Do not use trip counts as a proxy for unique people.
2. **Product and financial detail:** Pass type, fare paid, time-extension charges, applicable membership price/benefits, discount eligibility, and campaign/incentive costs. These are prerequisites for accurate savings claims and net-revenue analysis.
3. **Campaign instrumentation:** Eligibility, randomized assignment, delivery/exposure, redemption, membership outcome, and notification opt-out events with defined measurement rules.
4. **More complete location records:** Improve or validate station and location data before using this dataset for station-level allocation. Available coordinates and any geocoding method should be validated and governed before operational use.
5. **Source-quality reconciliation:** Retain sufficient duration precision in validation outputs so minimum and zero-duration checks can be reconciled directly rather than inferred from rounded summary values.

---

## 9. Practical Implementation Sequence

| Stage | Work | Gate to proceed |
|---|---|---|
| **1. Validate and instrument** | Confirm pricing, pass, eligibility, margin, privacy, customer identifiers, and campaign-event tracking. Resolve any customer-facing claims with product and finance owners. | No savings or incentive test until offer rules and costs can be computed and reviewed; campaign outcomes must be measurable. |
| **2. Pre-register controlled pilots** | Select one hypothesis at a time; define customer eligibility, randomization, control, exposure logging, KPIs, safeguards, and decision criteria in advance. | Analytics and privacy review confirms a valid evaluation design and measurement approach. |
| **3. Evaluate and decide** | Compare treatment with control on customer-level incremental membership, CAC, revenue, retention, redemption, cannibalization, and experience safeguards. | Scale, revise, or stop using the pre-established decision criteria, not descriptive ride volume alone. |
| **4. Expand cautiously** | If a pilot meets the approved criteria, test broader seasonal or segment applicability and continue monitoring. | Confirm results remain incremental and financially and operationally acceptable in the expanded setting. |

---

## 10. Data Limitations and Reconciliation Notes

- **Trips are not people:** The validated dataset contains 2,146,638 casual trips, not 2,146,638 distinct casual customers. It cannot establish repeat-customer counts or unique membership-conversion potential.
- **Single annual observation window:** Seasonal distributions cover August 2025–July 2026. They describe this period and do not guarantee future seasonal patterns.
- **Ride timing is not purpose or receptivity:** Start timestamps describe bike use; they do not prove commuting, leisure, tourism, or willingness to see marketing.
- **No fare, pass, or campaign outcomes:** The analyzed fields do not provide pass-type and fare details or controlled marketing exposure and conversion outcomes. Financial savings and campaign effectiveness therefore remain unmeasured.
- **Station data completeness:** 21.11% of cleaned start-station fields and 22.07% of end-station fields are missing; station comparisons using only available records may be biased.
- **Minimum-duration discrepancy — unresolved:** `04_Analyze/Summary_Tables/02_duration_summary.csv` displays a minimum duration of `0.0` for both groups, while `04_Analyze/analysis_notes.md` reports zero zero-duration rides. The summary's displayed precision does not establish whether an actual zero-duration record exists. Without checking the underlying duration values at adequate precision, this discrepancy remains unresolved; neither claim is silently substituted for the other.
- **Member >30-minute rounding:** The duration distribution lists 184,714 member rides of 30–60 minutes and 25,361 of 60+ minutes, totaling **210,075**. Dividing by 3,885,833 member rides gives approximately **5.406%**, which rounds to **5.41%** at two decimal places. The 5.40% in the analysis summary is consistent with adding the separately rounded category percentages (4.75% + 0.65%). This report uses the exact-count-derived 5.41% and notes the display-rounding distinction.
- **Exact pool counts:** This report uses exact table counts for casual summer (1,002,169), casual >30-minute (296,648), and casual electric-bike trips (1,538,700). Percentages are rounded to two decimals in the source tables.

---

## 11. Final Assessment

The analysis supports testing marketing messages in contexts associated with casual summer, weekend-afternoon, long-duration, and electric-bike trip activity. It does not establish that any campaign window, savings message, credit, or e-bike incentive will convert riders or improve financial results.

Proceed with controlled, customer-level experiments only after the required pricing, privacy, eligibility, and measurement foundations are in place. Treat all illustrative ride-response arithmetic as non-predictive. The decision to scale should be based on measured incremental memberships, acquisition cost, net revenue, retention, cannibalization, and customer-experience safeguards—not on trip volume alone.
