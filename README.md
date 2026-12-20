# Klang Valley Rapid Rail Demand Analysis

**206,840,877 recorded journeys · 166 station IDs · 1 January–6 December 2026**

Average daily demand on weekends was **31.3% lower** across the network, yet Pasar Seni recorded **35.4% more** arrivals and departures. This analysis maps those differences and tests whether historical demand can improve next-day forecasts.

Over four test weeks, Ridge regression cut average absolute error by **44.9%** compared with copying last week’s count. It still underestimated demand on **22 of 28 days**.

[Demand findings](reports/eda_findings.md) · [Spatial findings](reports/geospatial_findings.md) · [Forecast evaluation](reports/final_evaluation_summary.md) · [Data sources](DATA_SOURCES.md) · [Run the analysis](#running-the-project)

## Where demand changes

The network averaged **668,763 journeys per weekday** and **459,187 per weekend day**. Here is how three of the busiest locations compared.

| Station | Weekend change in daily activity | What stands out |
|---|---:|---|
| Ampang Park · KJ09 | −55.9% | The largest absolute weekend decline among the ten busiest eligible locations |
| Pasar Seni · KJ14 | +35.4% | About 8,242 more arrivals and departures per weekend day |
| Bukit Bintang · KG18 | −2.6% | The busiest station ID remained close to its weekday level |

![Daily station activity on weekdays and weekends. Pasar Seni sits above the equal-activity line, while Ampang Park sits below it.](reports/figures/12_station_weekends.png)

A journey contributes one departure and one arrival. Station activity counts both endpoints, while the network total counts the journey once. The weekday–weekend comparison uses the 134 locations with complete endpoint coverage.

**KLCC and Ampang Park** formed the busiest of 6,631 comparable two-way station pairs. Riders made 798,322 journeys from KLCC to Ampang Park and 686,672 in reverse, for **1,484,994 journeys** in total.

Explore the [station activity](reports/maps/station_demand.html), [weekend change](reports/maps/weekend_demand.html) and [origin–destination flow](reports/maps/od_flow_map.html) maps. Open the HTML files locally in a browser with internet access for the map tiles and Leaflet. Lines connect journey endpoints and do not trace the trains’ paths.

## Can a model beat last week’s count?

From 9 November to 6 December, each method forecast the next day’s network total. Ridge B used the weekday and six measures of past demand. It reduced mean absolute error (MAE) by **23,908 journeys per day** compared with the same weekday one week earlier.

| Test measure | Same weekday last week | Ridge B |
|---|---:|---:|
| Mean absolute error, journeys per day | 53,257 | **29,349** |
| Root mean squared error, journeys per day | 80,324 | **55,047** |
| Absolute error as a share of total journeys | 8.22% | **4.53%** |
| Days with demand above the forecast | 13 of 28 | 22 of 28 |

![Observed network journeys and both next-day forecasts from 9 November to 6 December. Both methods forecast too many journeys on 9 November.](reports/figures/test_actual_vs_predicted.png)

**Two Mondays help explain the result.** On 9 November, Ridge predicted 731,089 journeys against 470,696 observed. A week later, the weekly rule repeated that unusually low count as demand recovered to 693,842. Ridge missed by just 13,415 journeys on the second Monday.

**Planning recommendation.** Use Ridge as a next-day estimate alongside the weekly benchmark. Review unusual dates manually. Ridge underestimated demand on 22 days, and the first two weeks accounted for 99.5% of its net improvement. Four weeks provide limited evidence about performance across a full year. Daily totals cannot determine hourly train capacity or station crowding.

[Daily predictions](reports/tables/test_predictions.csv) · [Weekly comparison](reports/tables/weekly_test_performance.csv) · [Model metrics](reports/tables/test_model_metrics.csv)

## How the analysis works

| Phase | Notebooks | Key decision |
|---|---|---|
| 1 · Foundation and acquisition | [00 Setup](notebooks/00_project_setup.ipynb) · [01 Acquisition](notebooks/01_data_acquisition.ipynb) | Record both source files, their schemas and checksums. |
| 2 · Data quality | [02 Validation](notebooks/02_data_validation.ipynb) · [03 Cleaning](notebooks/03_data_cleaning.ipynb) | Separate 102,000 published summaries from 5,798,700 detailed records. All summary checks agreed. Retain 35 unusual days. |
| 3 · Integration | [04 Station matching](notebooks/04_data_integration.ipynb) | Match all 166 ridership IDs to GTFS and verify that both endpoint joins preserve the row and journey totals. |
| 4 · Analysis | [05 Demand patterns](notebooks/05_exploratory_analysis.ipynb) · [06 Geography](notebooks/06_geospatial_analysis.ipynb) | Compare time periods, stations and corridors. Use the daily series from 05 for forecasting. |
| 5 · Forecasting | [07 Features](notebooks/07_feature_engineering.ipynb) · [08 Training](notebooks/08_model_training_and_tuning.ipynb) · [09 Evaluation](notebooks/09_model_evaluation_and_interpretation.ipynb) | Tune on earlier dates, select on validation and evaluate on the final 28 days. |

<details>
<summary>Forecast design and leakage checks</summary>

The first 28 days supply history for the longest lag and rolling mean. The remaining 312 dates stay in chronological order.

| Period | Dates in 2026 | Days | Use |
|---|---|---:|---|
| Training | 29 Jan–11 Oct | 256 | Compare linear models and tune Ridge and random forest models across three expanding time splits. |
| Validation | 12 Oct–8 Nov | 28 | Compare candidates and baseline rules by MAE. Select Ridge B with a penalty of 0.1. |
| Test | 9 Nov–6 Dec | 28 | Compare the selected pipeline with the seven-day baseline. |

The inputs are the weekday, counts from 1, 7, 14 and 28 days ago, and the preceding 7- and 28-day means. Both means end yesterday. The model uses no holiday flag or station coordinates.

Notebook 08 refits the chosen pipeline on all 284 training and validation dates. Notebook 09 holds its weights fixed. Each forecast assumes yesterday’s total is available. The actual count for today enters the history only after today’s forecast. Earlier descriptive analysis covered the full series. The final 28 dates were excluded from fitting and model selection.

[Feature definitions](reports/tables/feature_dictionary.csv) · [Validation comparison](reports/tables/model_validation_comparison.csv) · [Model metadata](models/model_metadata.json) · [Evaluation manifest](reports/evaluation_manifest.json)

</details>

## Running the project

The published run used Python 3.9.6 and scikit-learn 1.6.1. The forecasting workflow also reproduced the results with Python 3.12 and the pinned [dependencies](requirements.txt). The example below uses Python 3.12 on macOS or Linux.

```bash
git clone https://github.com/pyaekhantkyaw/kl-rapid-rail-demand-analysis.git
cd kl-rapid-rail-demand-analysis
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m jupyter lab
```

**Repeat the forecasting experiment.** In a fresh clone, use the committed [daily features CSV](data/processed/daily_features.csv). Run all cells in 08, then 09, using the same kernel. This trains a local model and regenerates the evaluation reports. Expect 28 forecasts and a Ridge MAE near 29,349 journeys per day. If a local `daily_features.parquet` also exists, confirm both feature files come from the same run of 07. Notebook 08 prefers Parquet when available, while 09 prefers CSV.

**Rebuild from the original sources.** Run 00–09 in order. After 01, compare the files with the [recorded snapshot](DATA_SOURCES.md#which-snapshot-produced-these-results). The source URLs can return updated data. A different snapshot may require revised dates, station mappings and audit totals. Use a separate working copy to preserve the published outputs.

## Sources and author

Ridership and station data come from Prasarana Malaysia and the Ministry of Transport via [data.gov.my](https://data.gov.my/data-catalogue/ridership_od_rapidrail_daily) and the [GTFS Static API](https://developer.data.gov.my/realtime-api/gtfs-static). Both sources use [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [data sources and verification](DATA_SOURCES.md) for attribution, transformations and scope.

**[Pyae Khant Kyaw](https://www.linkedin.com/in/pyae-khant-kyaw-591726390/)** · Python, pandas, NumPy, PyArrow, Matplotlib, Leaflet and scikit-learn
