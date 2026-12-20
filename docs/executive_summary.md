# Executive summary

**Klang Valley Rapid Rail Demand Analysis** · 1 January–6 December 2026 · Pyae Khant Kyaw

## Planning decision

**Plan for weekends station by station.** Applying the network's 31.3% weekend decline to Pasar Seni's weekday average would suggest about 16,000 arrivals and departures per weekend day. The station actually averaged **31,554**, up 35.4% from weekdays.

For the network as a whole, compare the Ridge regression forecast for tomorrow with the count from the same weekday last week. Ridge reduced average absolute error by 44.9% but underestimated demand on 22 of 28 test days.

## Where demand changes

The network recorded **206,840,877 journeys over 340 days**, averaging 608,356 per day. Weekdays averaged 668,763 journeys and weekends averaged 459,187. Each journey contributes one departure and one arrival, so station activity counts both ends of a trip.

| Station | Weekday activity per day | Weekend activity per day | Change |
|---|---:|---:|---:|
| Pasar Seni · KJ14 | 23,312 | 31,554 | **+35.4%** |
| Ampang Park · KJ09 | 31,308 | 13,794 | **−55.9%** |
| Bukit Bintang · KG18 | 54,844 | 53,414 | **−2.6%** |

The comparison covers 134 locations with complete daily arrival and departure records. Stations above the dashed line were busier on weekends.

![Weekday and weekend station activity. Pasar Seni lies above the equal-activity line, Ampang Park below it and Bukit Bintang close to it.](../reports/figures/12_station_weekends.png)

The **73 busiest station IDs** out of 166 accounted for 80% of arrivals and departures. Bukit Bintang ranked first. Among station pairs with complete records in both directions, KLCC and Ampang Park formed the busiest corridor with **1,484,994 journeys**.

## How reliable is the next-day forecast?

From 9 November to 6 December, the project tested 28 next-day forecasts. The weekly benchmark repeated the count from seven days earlier. Ridge B used the weekday and recent demand through the previous day.

| Forecast measure | Same weekday last week | Ridge B |
|---|---:|---:|
| Average absolute error per day | 53,257 journeys | **29,349 journeys** |
| Total absolute error as a share of journeys | 8.22% | **4.53%** |
| Days when demand exceeded the forecast | 13 of 28 | **22 of 28** |

Ridge was closer on **19 of 28 days** and reduced the average daily miss by 23,908 journeys. The first two weeks accounted for 99.5% of the net improvement. In the final week, the weekly rule was more accurate.

![Observed journeys and both daily forecasts. Both forecasts overshot demand on 9 November. The weekly rule then repeated that low count on 16 November as demand recovered.](../reports/figures/test_actual_vs_predicted.png)

## Operational priorities

- **Review weekend demand locally.** Compare hourly counts at Pasar Seni and Ampang Park. Identify which hours account for the extra 8,242 arrivals and departures per weekend day at Pasar Seni.
- **Study the busiest corridor.** Collect hourly counts and train loads between KLCC and Ampang Park before considering service changes.
- **Monitor forecast shortfalls.** Track how often and by how much each method underestimates demand. Check unusual dates manually and confirm that yesterday's count is complete before using Ridge.

## Limits on interpretation

Daily journey totals cannot establish peak-hour crowding, staffing requirements or train frequency. The observation period covers less than a year, and the model has no explicit information about holidays, special events or disruptions.

## Next decision

Repeat the comparison across additional months, including holidays. Give Ridge a larger role in planning only if it continues to reduce error and operations staff judge the size and frequency of shortfalls acceptable.

[Project overview](../README.md) · [Technical breakdown](technical_breakdown.md) · [Data sources](../DATA_SOURCES.md) · [Forecast results](../reports/final_evaluation_summary.md)

Author: **[Pyae Khant Kyaw](https://www.linkedin.com/in/pyae-khant-kyaw-591726390/)** 