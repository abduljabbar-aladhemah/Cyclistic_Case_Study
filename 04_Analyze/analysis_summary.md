# Cyclistic Analysis Summary

## Business Question

How do annual members and casual riders use Cyclistic bikes differently?


## Dataset

6,032,471 rides analyzed.

Analysis period:

August 2025 - July 2026


# Key Insights


## 1. User Type Distribution

Annual members represented 64.42% of total rides,
while casual riders represented 35.58%.

Members therefore accounted for the larger share of total ride activity,
while casual riders represented a substantial portion of overall usage.


## 2. Ride Duration Differences

Casual riders had longer trips than annual members.

Average duration:

- Casual: 18.26 minutes
- Member: 12.01 minutes

Median duration:

- Casual: 11.03 minutes
- Member: 8.57 minutes

The difference was also reflected in the distribution of trip durations.

Trips longer than 30 minutes represented:

- Casual: 13.82%
- Member: 5.40%

This indicates that casual riders generally had longer individual trips
than annual members.


## 3. Weekly Usage Patterns

Casual riders had a higher weekend usage share:

- Casual: 37.86%
- Member: 23.41%

Weekday rides represented:

- Casual: 62.14%
- Member: 76.59%

This indicates that casual riders had a more weekend-focused usage pattern,
while member rides were more concentrated during weekdays.


## 4. Hourly and Peak Time Usage Patterns

Members showed stronger concentration during morning hours,
particularly between 7 AM and 9 AM, as well as during the late afternoon.

Casual riders showed higher concentration from midday through afternoon,
particularly between 12 PM and 5 PM.

The Day × Hour analysis provided additional detail:

- Member activity was concentrated mainly on weekdays around 4 PM–5 PM,
  with additional concentration around 8 AM.
- Casual activity was particularly concentrated on Saturday afternoons,
  especially between approximately 12 PM and 5 PM.

These results show different timing patterns between the two user groups.


## 5. Seasonal Usage Patterns

Casual riders showed stronger seasonal concentration than annual members.

Summer accounted for:

- Casual: 46.69%
- Member: 36.48%

Winter accounted for:

- Casual: 4.37%
- Member: 9.92%

Overall, casual usage was more concentrated during summer,
while member usage was distributed more evenly across the seasons.


# Supporting Analysis


## Bike Type Usage

Both user groups showed a higher share of electric-bike usage.

Electric bikes represented:

- Casual: 71.68%
- Member: 67.11%

Classic bikes represented:

- Casual: 28.32%
- Member: 32.89%

The difference between the two groups was relatively small,
so bike type preference is treated as a supporting finding
rather than a primary insight.


# Analysis Limitations


## Station Data

Station-based analysis was not included as a primary analysis because
approximately 21–22% of station information was missing.

Missing station information:

- Start station: 21.11%
- End station: 22.07%

Using only records with available station information could introduce
bias into station-level comparisons.

Therefore, station data was retained but excluded from the primary
analytical story.


# Final Analysis Status

The descriptive analysis has been completed for the period
August 2025 to July 2026.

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
- Day × hour usage patterns

Station analysis was assessed but excluded from the primary analysis
because of missing station information.

The resulting insights and summary tables are ready for the Share phase
and dashboard development.