# Cyclistic Case Study - Data Cleaning Log

## 1. Initial Dataset

The original dataset consisted of 12 monthly Cyclistic trip data files covering the period from August 2025 to July 2026.

Initial dataset size:

- Total records: 6,037,968
- Total columns: 14

The files were combined into a single dataset for processing and analysis.

---

# 2. Data Type Conversion

The following columns were converted from text format to datetime format:

- started_at
- ended_at

This conversion was required to enable accurate calculations of:

- Trip duration
- Date-based analysis
- Time-based analysis

Data validation confirmed that no invalid datetime values were created.

---

# 3. Date Range Filtering

The analysis period was defined as:

August 2025 to July 2026.

During exploration, 128 records were identified outside the required analysis period.

Cleaning action:

- Removed 128 trips outside the target date range.

---

# 4. Duplicate Ride ID Handling

Duplicate analysis was performed to ensure that each trip represented a unique ride.

Results:

- Fully duplicated rows: 0
- Duplicate ride_id values identified: 35

After reviewing these records, duplicated ride identifiers were removed to maintain one unique record per trip.

Cleaning result:

- Remaining duplicated ride_id values: 0

---

# 5. Ride Length Creation

A new variable named:

ride_length

was created by calculating the difference between:

ended_at - started_at

and converting the result into minutes.

This variable is essential for comparing riding behavior between:

- Annual members
- Casual riders

---

# 6. Ride Length Quality Checks

The ride duration was evaluated for invalid and extreme values.

Identified issues:

| Issue | Records |
|---|---:|
| Negative duration | 29 |
| Zero duration | 0 |
| Longer than 24 hours | 5,305 |

Cleaning decisions:

## Negative durations

Removed because they represent invalid timestamps where the end time occurs before the start time.

Removed records:

- 29 trips


## Trips longer than 24 hours

Removed because extreme durations could distort descriptive statistics and affect comparison between rider groups.

Removed records:

- 5,305 trips

---

# 7. Short Trip Evaluation

Trips shorter than one minute were investigated.

Total identified:

- 160,902 trips

Distribution:

| Rider Type | Percentage |
|---|---:|
| Member | 51.63% |
| Casual | 48.37% |

Decision:

These trips were retained because:

- They represent only a small portion of the dataset.
- They are distributed almost equally between both rider groups.
- They may represent valid bike-share behavior.

---

# 8. Missing Values Handling

Missing values were mainly found in station-related columns:

- start_station_name
- start_station_id
- end_station_name
- end_station_id

These records were retained because station information is not required to answer the main business question:

"How do annual members and casual riders use Cyclistic bikes differently?"

The main analytical variables remained complete.

---

# 9. Duplicate Row Check

A complete duplicate row check was performed.

Result:

- Duplicate rows found: 0

No action was required.

---

# 10. Feature Engineering

The following analytical variables were created:

## ride_length
Trip duration in minutes.

## day_of_week
The weekday when the trip started.

Purpose:
To analyze differences in usage patterns between weekdays and weekends.

## month
The month when the trip started.

Purpose:
To analyze seasonal trends.

## hour
The starting hour of the trip.

Purpose:
To identify peak usage periods.

## season
Trips were categorized into:

- Winter
- Spring
- Summer
- Fall

Purpose:
To analyze seasonal riding behavior.

---

# 11. Final Clean Dataset

After cleaning and transformation:

Final dataset:

- Records: 6,032,471
- Columns: 19

Final analytical columns include:

- ride_id
- rideable_type
- started_at
- ended_at
- member_casual
- ride_length
- day_of_week
- month
- hour
- season

The cleaned dataset is ready for the Analyze phase.

---

# 12. Summary of Cleaning Actions

| Action | Records affected |
|---|---:|
| Removed records outside analysis period | 128 |
| Removed duplicate ride_id records | 35 |
| Removed negative duration trips | 29 |
| Removed trips longer than 24 hours | 5,305 |
| Final dataset size | 6,032,471 |