# Analysis Notes

# Step 01: Analysis Setup

The cleaned dataset from the Process phase was successfully loaded
into the analysis notebook.

Dataset size:

- Rows: 6,032,471
- Columns: 19

The dataset contains the required variables for:

- User segmentation analysis
- Ride duration analysis
- Day and time analysis
- Monthly and seasonal analysis
- Bike type analysis
- Station data quality assessment

Status:

Completed


# Step 02: Analysis Validation Gate

Validation checks were completed before beginning the analysis.

## User Type Check

- Member rides: 3,885,833
- Casual rides: 2,146,638
- Missing user type values: 0

## Duplicate Check

- Duplicate ride IDs: 0

## Date Range Check

- Start date: 2025-08-01
- End date: 2026-07-31

## Ride Length Quality

- Negative durations: 0
- Zero durations: 0

## Missing Values

Core analysis variables contain no missing values.

Station-related fields contain missing records:

- Start station name: 21.11%
- Start station ID: 21.11%
- End station name: 22.07%
- End station ID: 22.07%

Station analysis was therefore not used as a primary analysis because
using incomplete station records could introduce bias.

Status:

Validation Passed


# Analysis 1: User Type Overview

Total rides analyzed:

6,032,471

Members:

3,885,833 rides (64.42%)

Casual:

2,146,638 rides (35.58%)

## Key Insight

Annual members accounted for the majority of total ride activity,
while casual riders represented a substantial share of overall usage.


# Analysis 2: Ride Duration

Casual riders recorded longer trip durations than annual members.

Average duration:

- Casual: 18.26 minutes
- Member: 12.01 minutes

Median duration:

- Casual: 11.03 minutes
- Member: 8.57 minutes

## Key Insight

Casual riders generally had longer individual trips than annual members,
and the difference was observed in both the average and median duration.


# Analysis 3: Ride Duration Distribution

Trips longer than 30 minutes represented:

- Casual: 13.82%
- Member: 5.40%

Trips under 10 minutes represented:

- Casual: 45.45%
- Member: 57.79%

## Key Insight

Casual riders had a higher proportion of longer-duration trips,
while members had a higher concentration of short-duration trips.

This supports the difference observed in the average and median
ride durations.


# Analysis 4: Day of Week and Weekend Usage

Weekend rides represented:

- Casual: 37.86%
- Member: 23.41%

Weekday rides represented:

- Casual: 62.14%
- Member: 76.59%

## Key Insight

Casual riders showed a higher concentration of weekend usage,
while member rides were more concentrated during weekdays.

The detailed day-of-week analysis also showed that Saturday
represented the largest share of casual rides.


# Analysis 5: Hourly Usage Pattern

Member rides showed stronger concentration during morning hours,
particularly between 7 AM and 9 AM, as well as during the late afternoon.

Casual rides showed higher concentration from midday through afternoon,
particularly between 12 PM and 5 PM.

## Key Insight

The two user groups showed different patterns in the timing of rides
throughout the day.

The analysis describes usage timing only and does not identify
the purpose of individual trips.


# Analysis 6: Monthly and Seasonal Usage

Monthly analysis showed stronger concentration of casual rides
during the summer months.

Seasonal analysis showed:

### Casual

- Summer: 46.69%
- Fall: 27.35%
- Spring: 21.59%
- Winter: 4.37%

### Member

- Summer: 36.48%
- Fall: 29.04%
- Spring: 24.56%
- Winter: 9.92%

## Key Insight

Casual riders showed stronger seasonal concentration,
particularly during summer, while member rides were distributed
more evenly across the seasons.


# Analysis 7: Bike Type Usage

Electric bikes represented:

- Casual: 71.68%
- Member: 67.11%

Classic bikes represented:

- Casual: 28.32%
- Member: 32.89%

## Supporting Insight

Both user groups showed a higher share of electric-bike usage.

The difference between the two groups was relatively small,
so bike type preference is treated as a supporting finding rather
than a primary insight.


# Analysis 8: Day × Hour Usage Pattern

The combined day-of-week and hour analysis was used to identify
the strongest time combinations for each user group.

## Members

The strongest combinations were concentrated on weekdays,
particularly around 4 PM–5 PM, with additional concentration
around 8 AM.

## Casual Riders

The strongest combinations were concentrated on weekend afternoons,
particularly on Saturday between approximately 12 PM and 5 PM.

## Key Insight

Members and casual riders showed different combinations of
day and time for their highest ride activity.

This analysis provides a more detailed view of the temporal
patterns identified in the separate day-of-week and hourly analyses.


# Station Analysis Decision

Station analysis was not included as a primary analysis.

Approximately 21–22% of station information was missing:

- Start station: 21.11%
- End station: 22.07%

Using only the available station records could introduce bias
into comparisons of station usage.

The station fields were therefore retained in the dataset but excluded
from the primary analytical story.


# Final Key Insights

The analysis identified the following major differences between
annual members and casual riders:

1. Members accounted for the majority of total ride activity.

2. Casual riders had longer average and median ride durations.

3. Casual riders had a higher proportion of rides longer than 30 minutes.

4. Casual riders had a higher share of weekend usage.

5. Members and casual riders showed different hourly usage patterns.

6. Casual riders showed stronger seasonal concentration,
   particularly during summer.

7. Members and casual riders showed different day-and-hour
   peak patterns.

Bike type preference was retained as a supporting finding because
the difference between the two groups was relatively small.


# Analysis Completion Status

The primary descriptive analysis has been completed.

The analysis covered:

- User type distribution
- Ride duration
- Ride duration distribution
- Day-of-week usage
- Weekend versus weekday usage
- Hourly usage
- Monthly usage
- Seasonal usage
- Bike type usage
- Day × hour patterns

Station analysis was assessed but excluded from the primary analysis
because of missing station information.

The resulting summary tables and insights are ready for the
Share phase and dashboard development.