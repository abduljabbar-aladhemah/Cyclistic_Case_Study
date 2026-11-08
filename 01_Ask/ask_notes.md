# Cyclistic Case Study: Ask Phase

## 1. Project Context

Cyclistic is a fictional bike-share company in Chicago used in the Google Data Analytics Professional Certificate case study. In the scenario, its marketing team seeks to increase annual memberships by encouraging casual riders to become annual members. The case study states that annual members are more profitable; this is business context provided by the scenario, not a finding established by this analysis.

## 2. Business Task

Analyze 12 complete, consecutive months of historical bike-trip data to identify differences in usage patterns between annual members and casual riders. Translate these differences into evidence-based insights and three actionable recommendations that can inform marketing strategies aimed at encouraging casual riders to purchase annual memberships.

The exact analysis period will be selected and documented during the Prepare phase after checking data availability and completeness.

## 3. Primary Business Question

**How do annual members and casual riders use Cyclistic bikes differently?**

## 4. Customer Groups

| Group | Definition in the case study | Expected dataset label |
| --- | --- | --- |
| Annual members | Customers who purchase annual memberships | `member` |
| Casual riders | Customers who purchase single-ride or full-day passes | `casual` |

The membership field and its actual values will be verified during data preparation.

## 5. Key Stakeholders

| Stakeholder | Role in the project |
| --- | --- |
| Lily Moreno, Director of Marketing | Defines the marketing objective and uses insights to guide campaign planning. |
| Cyclistic marketing analytics team | Reviews the analysis and translates findings into marketing proposals. |
| Cyclistic executive team | Evaluates the evidence and decides whether to approve the proposed marketing program. |

## 6. Supporting Analysis Questions

1. How many recorded trips does each customer group account for, and what is each group's share of total trips?
2. How do mean and median trip durations differ between the groups?
3. How does usage differ by day of the week and between weekdays and weekends?
4. At which hours does each group take the most trips?
5. How does usage vary across months within the selected year?
6. How does bicycle-type usage differ between the groups?
7. If station coverage is sufficient, which starting stations account for the most casual trips, and how does their usage compare with member trips?

## 7. Scope and Planned Measures

This project will use descriptive analysis of historical trip records. The unit of analysis is an individual trip, not a unique customer.

Planned measures include trip counts, trip shares, mean and median duration in minutes, and usage distributions by weekday, hour, month, and bicycle type. Station analysis is conditional on data quality and business relevance.

Within-group percentages will be used where appropriate so that differences in total trip volume do not obscure differences in usage patterns. Cleaning rules and exclusions will be documented before interpreting results.

## 8. How the Analysis Can Support Decisions

The findings can help the marketing team identify usage patterns that may inform campaign timing, locations, and messages. For example, a concentration of casual trips at particular times could suggest a campaign opportunity to test.

Advertising during peak casual-use hours is an initial idea to investigate, not an established recommendation. Trip timing alone cannot establish the best advertising exposure time, the most effective channel, or whether an advertisement will cause someone to purchase a membership.

## 9. Boundaries and Limitations

- Trip counts must not be described as counts of unique riders.
- Public trip records cannot, on their own, establish individual purchase histories, membership-conversion behavior, or motivations for buying a membership.
- Trip patterns do not prove trip purpose. For example, weekday morning activity may be consistent with commuting but does not confirm that riders are traveling to work.
- This analysis will not independently measure customer profitability or the causal effectiveness of marketing campaigns.
- One year can describe monthly variation within that period, but it cannot establish that the same seasonal pattern repeats every year.
- Missing values, unusual durations, and station-data coverage may affect comparisons. Their treatment and impact will be documented.
- Additional evidence, such as surveys or controlled campaign tests, would be needed to evaluate motivations and marketing effectiveness.

## 10. Expected Deliverables

1. A clear business-task statement and stakeholder overview.
2. A description of the data source, selected period, licensing, and limitations.
3. A reproducible record of data preparation and cleaning decisions.
4. A summary of the analysis comparing members and casual riders.
5. Clear visualizations with evidence-based findings.
6. Three prioritized recommendations, each linked to findings and accompanied by limitations and a proposed next step or test.

The final project will be organized for a GitHub portfolio, with a README explaining the business question, methods, findings, and recommendations.

## 11. Criteria for Successful Completion

- The analysis directly answers the primary business question.
- Reported figures can be reproduced from the documented workflow.
- Findings clearly distinguish observed evidence from interpretation and hypotheses.
- Recommendations are supported by results rather than assumptions made before analysis.
- The final explanation is understandable to a nontechnical marketing audience.

## 12. Case Study Reference

Google Data Analytics Professional Certificate. *Case Study 1: How does a bike-share navigate speedy success?* User-provided case study brief.

The brief defines the fictional scenario, assigned question, stakeholders, and required deliverables. Dataset-specific references and license details will be documented in `02_Prepare/data_description.md` during the Prepare phase.
