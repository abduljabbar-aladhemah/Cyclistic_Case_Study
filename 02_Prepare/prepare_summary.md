# Cyclistic Case Study - Prepare Phase Summary

## 1. Data Source

The dataset consists of 12 monthly Cyclistic trip data files covering the period from August 2025 to July 2026.

The original CSV files were stored in the Original_Data/CSV folder and combined into a single dataset for exploration.

---

## 2. Dataset Overview

After combining all monthly files:

- Total trips: 6,037,968
- Total columns: 14

The dataset contains information about:

- Trip identifiers
- Bike type
- Trip start and end timestamps
- Start and end station information
- Geographic coordinates
- Rider membership type

---

## 3. Data Structure Assessment

The dataset contains the following main fields:

- ride_id: Unique identifier for each trip
- rideable_type: Type of bicycle used
- started_at: Trip start timestamp
- ended_at: Trip end timestamp
- start_station_name / end_station_name: Station information
- start_lat / start_lng and end_lat / end_lng: Geographic coordinates
- member_casual: Rider category (Member or Casual)

Initial inspection showed that:
- Geographic coordinates were stored as numerical values.
- Date columns were stored as text and require conversion during the Process phase.
- The dataset size was approximately 645 MB.

---

## 4. Missing Values Assessment

Missing values were mainly found in station-related columns:

| Column | Missing Values | Percentage |
|---|---:|---:|
| end_station_id | 1,336,777 | 22.14% |
| end_station_name | 1,336,777 | 22.14% |
| start_station_name | 1,273,200 | 21.09% |
| start_station_id | 1,273,200 | 21.09% |

A small number of missing values were found in:

- end_lat
- end_lng

The main analytical columns:
- ride_id
- started_at
- ended_at
- rideable_type
- member_casual

did not contain missing values.

Station-related missing values will be evaluated during the Process phase because they do not directly prevent answering the main business question.

---

## 5. Date Range Assessment

The expected analysis period is:

August 2025 to July 2026.

During exploration, 128 trips from July 2025 were identified.

These records represent an insignificant portion of the dataset but will be removed during the Process phase to maintain the required analysis period.

---

## 6. Duplicate Records Assessment

No fully duplicated rows were found:

- Duplicate rows: 0

However, 35 duplicated ride_id values were identified.

Manual inspection showed that these records represent repeated trip identifiers rather than independent rides.

These duplicate identifiers will be handled during the Process phase to maintain one unique record per trip.

---

## 7. Rider Type Distribution

The dataset contains two customer groups:

| Rider Type | Percentage |
|---|---:|
| Member | 64.37% |
| Casual | 35.63% |

This distribution provides an initial understanding of the customer segments that will be compared during the analysis phase.

---

## 8. Bike Type Distribution

The dataset contains two bike types:

| Bike Type | Count |
|---|---:|
| Electric bike | 4,146,731 |
| Classic bike | 1,891,237 |

Electric bikes represent the majority of recorded trips.

---

## 9. Prepare Phase Conclusion

The dataset was successfully collected, combined, and explored.

The main data quality observations identified during this phase are:

- Date fields require conversion.
- A small number of records exist outside the target date range.
- Duplicate ride identifiers require handling.
- Station information contains missing values.
- Core analytical fields are complete and suitable for further processing.

No data was removed during the Prepare phase.

All identified issues will be addressed and documented during the Process phase.