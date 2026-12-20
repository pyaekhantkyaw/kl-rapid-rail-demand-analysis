# Technical breakdown

**Klang Valley Rapid Rail Demand Analysis** · 1 January–6 December 2026 · Pyae Khant Kyaw

[Project overview](../README.md) · [Data sources](../DATA_SOURCES.md) · [Demand findings](../reports/eda_findings.md) · [Spatial findings](../reports/geospatial_findings.md) · [Forecast evaluation](../reports/final_evaluation_summary.md)

**How can 5.9 million records support only 256 days of model training?** Each detailed record describes one direction of travel between two stations on one date. The forecast asks for one number per day across the whole network. Getting from one to the other requires separating published summaries, checking station joins and reserving enough history to make a fair forecast.

This analysis counts **206,840,877 journeys** across 340 days. Its strongest forecasting result needs context. Ridge B reduced mean absolute error by **44.9%** against the same weekday last week. Nearly all of that advantage came from the first half of a four-week test. [Two Mondays](#two-mondays-explain-the-result) illustrate both the benefit and the risk.

## Reading guide

| Phase | Notebook sections | Question to resolve |
|---|---|---|
| [1 · Foundation and acquisition](#phase-1-foundation-and-acquisition) | [00 Setup](#00-project-setup) · [01 Acquisition](#01-data-acquisition) | Which source snapshot produced these results? |
| [2 · Data quality](#phase-2-data-quality) | [02 Validation](#02-data-validation) · [03 Cleaning](#03-data-cleaning) | Can every published total be traced to detailed journeys? |
| [3 · Integration](#phase-3-integration) | [04 Station matching](#04-station-matching) | Can coordinates be added without multiplying journeys? |
| [4 · Analysis](#phase-4-analysis) | [05 Demand](#05-demand-patterns) · [06 Geography](#06-geospatial-analysis) | Which stations, periods and directions can be compared fairly? |
| [5 · Forecasting](#phase-5-forecasting) | [07 Features](#07-feature-engineering) · [08 Training](#08-model-training-and-tuning) · [09 Evaluation](#09-evaluation-and-interpretation) | What was known at forecast time, and did it beat a weekly rule? |

[Data flow](#data-flow) · [Reproduction checks](#reproduction-checks) · [Limits and next steps](#limits-and-next-steps)

## Data flow

```mermaid
flowchart TD
    A["00 · Project setup"] --> B["01 · Acquire both sources"]
    B --> C["02 · Validate counts and stops"]
    C --> D["03 · Separate detail and summaries"]
    D --> E["04 · Match both station endpoints"]
    D --> Q["Reconciliation reports"]
    E --> F["05 · Aggregate demand"]
    F -->|Station and pair tables| G["06 · Compare locations and corridors"]
    F -->|Daily network totals| H["07 · Build historical features"]
    H -->|Training and validation| I["08 · Tune, select and refit"]
    H -->|Test dates and history| J["09 · Evaluate next-day forecasts"]
    I -->|Fitted pipeline and metadata| J
```

Notebook 05 produces two branches. The spatial analysis needs station identities and coordinates. The forecast needs the daily network series. The geographic results help interpret demand, but no map, distance or station ranking enters the model.

| Unit | One observation represents | Counting rule |
|---|---|---|
| Detailed origin–destination (OD) row | One date and one ordered pair of stations | Sum the recorded `ridership` values. |
| Station activity | Departures plus arrivals at a station | Each journey contributes two endpoints across the network. |
| Corridor | Two distinct locations, both directions combined | Add the directional counts once, preserving each direction for checks. |
| Forecast target | One calendar date | Sum detailed journeys across all pairs for that date. |

A trip from KLCC to Ampang Park contributes one network journey, one KLCC departure and one Ampang Park arrival. The return trip is a second journey in the same corridor. None of these measures identifies unique passengers.

## Phase 1. Foundation and acquisition

### 00. Project setup

[Open Notebook 00](../notebooks/00_project_setup.ipynb) · [Environment requirements](../requirements.txt)

The project asks how daily demand varies, where journeys begin and end, how activity is distributed geographically and whether recent demand helps predict tomorrow's total. These questions need different levels of detail. Aggregating the raw records to one row per day at the start would permanently remove the station pairs needed for the maps.

The setup notebook records the Python environment and establishes paths. The same relative paths work from the repository root and from `notebooks/`.

```python
PROJECT_ROOT = Path.cwd().resolve()
if PROJECT_ROOT.name == "notebooks":
    PROJECT_ROOT = PROJECT_ROOT.parent
```

The directory layout separates evidence from transformations. Downloads and their verification log stay under `data/raw/`. Notebook 03 writes cleaned detail, published summaries, quarantined rows and stops separately under `data/interim/`. The reusable tables go into `data/processed/`. Reports hold audits, figures, maps and evaluation tables. The fitted pipeline and its metadata travel together under `models/`.

**First check.** Confirm the resolved directory contains the project's `notebooks/` folder. Starting Jupyter from an unrelated working directory can create a second output tree and leave older results in view.

### 01. Data acquisition

[Open Notebook 01](../notebooks/01_data_acquisition.ipynb) · [Source URLs, attribution and checksums](../DATA_SOURCES.md#which-snapshot-produced-these-results)

The daily OD Parquet file supplies the counts. The Prasarana General Transit Feed Specification (GTFS) static ZIP supplies the station reference. The analysis uses `stops.txt` from the ZIP. Timetables alone cannot establish which train a passenger took or whether it ran on time.

| Snapshot input | Recorded size | What to verify |
|---|---:|---|
| `rapidrail_2026_daily.parquet` | 5,810,253 bytes | 5,900,700 rows with `date`, `origin`, `destination` and `ridership` |
| `gtfs_rapidrail.zip` | 80,964 bytes | Eight GTFS tables, including `stops.txt` with 187 stop records |

Notebook 01 streams downloads to a temporary file before moving them into place. A failed download should never look like a complete source on the next run. The acquisition checks inspect the Parquet metadata and ZIP contents. Eight additional `__MACOSX` entries are archive metadata.

The local `acquisition_metadata.json` records verification on **7 December 2026 at 18:44 MYT**. The download may have happened earlier because the notebook can reuse existing files. Both source URLs can change. Compare the recorded SHA-256 checksums before claiming an exact reproduction. If a check differs, inspect the date range, table schemas and station list before interpreting any change in demand.

## Phase 2. Data quality

### 02. Data validation

[Open Notebook 02](../notebooks/02_data_validation.ipynb) · [Quality report](../reports/data_quality_report.csv) · [Unmatched labels](../reports/unmatched_stations.csv)

Validation tests whether the files meet the assumptions that later calculations require. A valid journey count is finite, whole and non-negative. The combination of date, origin and destination must be unique. A repeated key can still have two different counts, which is why an exact duplicate check alone is insufficient.

The snapshot covered **340 consecutive dates**. The required fields were present, counts passed the numeric checks and no daily pair appeared twice. Four checks required judgement.

| Review item | Observation | Decision |
|---|---|---|
| Same origin and destination | 45,560 rows | Preserve the published counts and flag the rows. Treat travel between different stations separately. |
| Unusual daily totals | 35 dates | Inspect the dates, then retain them in the series. |
| Repeated coordinates | 11 additional stop records shared an earlier coordinate pair | Preserve stop IDs and investigate the geography after matching. |
| Unmatched station labels | 167 of 167 raw labels failed the initial comparison | Separate the summary label and compare codes and names independently. |

**Why compare Mondays with other Mondays?** A typical Sunday can look unusually quiet beside a typical Tuesday. For each day of the week, the notebook calculates the first and third quartiles, Q1 and Q3. The interquartile range, IQR, is Q3 − Q1. A date is flagged outside the interval from Q1 − 1.5 × IQR to Q3 + 1.5 × IQR, provided at least eight observations are available for that weekday.

The first check uses raw totals, which include summaries. Notebook 03 repeats the check on detail alone. In this snapshot, each raw daily total is three times its detailed counterpart. Scaling every value by three also scales the quartiles and fences by three, so the same dates are flagged. A future file with partial summaries could break that relationship.

### 03. Data cleaning

[Open Notebook 03](../notebooks/03_data_cleaning.ipynb) · [Cleaning audit](../reports/cleaning_audit.csv) · [Summary reconciliation](../reports/aggregate_reconciliation.csv) · [Daily review](../reports/daily_demand_review.csv)

The most consequential cleaning decision concerns `A0: All Stations`. Its position changes the meaning of a row. A detail record for KLCC → Ampang Park contributes to two published summaries, one for all departures from KLCC and another for all arrivals at Ampang Park.

| Row type | Example | Rows | Use |
|---|---|---:|---|
| Detailed OD | KLCC → Ampang Park | 5,798,700 | Compute journey totals |
| Origin summary | KLCC → A0 | 56,440 | Verify departures by date and origin |
| Destination summary | A0 → Ampang Park | 45,560 | Verify arrivals by date and destination |
| Quarantine | Invalid or conflicting keys | 0 | Keep exceptions available for investigation |
| **Input accounted for** | | **5,900,700** | |

The source contained no separate A0 → A0 network summary. Both summary families independently total **206,840,877**. Adding them to detail would report **620,522,631** journeys, exactly triple the correct count. Removing duplicate rows would not catch this mistake because the three views have different keys.

**Reconcile at the level of the published total.** For departures, group detail by date and origin. For arrivals, group by date and destination. On the published side, keep both the summed count and the number of rows for each key. The core comparison is short.

```python
result = left.join(right, how='outer').reset_index()
result['difference'] = result.published - result.detailed
result['agrees'] = result.difference.eq(0) & result.summary_rows.eq(1)
```

An inner join would hide a missing group. Filling missing counts with zero before comparing would also make an absent group look like an explicitly reported zero. The outer join keeps either failure visible. All **102,000** published comparisons had one summary and a difference of zero. This is stronger evidence than matching the overall sum, where errors at different stations could cancel out.

The clean detail preserves **991,373 zero-count rows**. It also preserves **6,102,613 same-station journeys** across the 45,560 flagged rows. These records tell us where a journey began and ended, but provide no evidence about the reason for the return. The other **200,738,264** journeys connect different station IDs.

All 35 unusual days remain. Deleting a genuine low-demand Monday would remove information and could shift later row-based lags away from their intended calendar dates. The audit records these decisions before the cleaned Parquet tables pass to integration.

## Phase 3. Integration

### 04. Station matching

[Open Notebook 04](../notebooks/04_data_integration.ipynb) · [Matching review](../reports/station_matching_review.csv) · [Mapping decisions](../reports/station_mapping_audit.csv) · [Integration audit](../reports/integration_audit.csv)

A ridership label such as `AG01: Sentul Timur` combines a code and a name. GTFS stores the fields separately and uses `AG1`. Comparing the full label directly to a stop ID explains the initial match failure. Parsing the label also removes the summary code from the population of physical station IDs.

**Why do the match counts change?** After parsing, 97 of 166 ridership codes appeared literally in GTFS. Eight of those 97 still needed name review. The final mapping therefore has 89 automatic exact matches.

| Resolution | IDs | Evidence required |
|---|---:|---|
| Exact | 89 | The code and the normalised name agree. |
| Standardised | 67 | A unique code remains after rules such as `AG01` → `AG1` or `PYL` → `PY`, and the name agrees. |
| Reviewed | 10 | Eight name differences and two other code cases have explicit decisions, including Bukit Bintang `KG18` → `KG18A`. |
| **Resolved** | **166** | **Every ridership ID has a lookup entry with coordinates.** |

Two controls address different risks. First, a unique lookup prevents a station from matching multiple rows. Second, a left join retains every input journey even when a lookup fails, so missing matches can be inspected. The same helper runs once per endpoint. This excerpt shows its checks, with type conversions shortened.

```python
result = frame.assign(**{key: frame[key].astype('string')}).merge(
    lookup.add_prefix(side+'_'), on=key, how='left', validate='m:1', sort=False
)
assert len(result) == rows and result[side+'_matched'].notna().all()
pd.testing.assert_frame_equal(by_day(result), baseline)
```

The `m:1` check allows many journey records to reference one lookup row. It rejects multiple lookup rows for the same ID. Daily row and journey counts verify that a join preserved counts on each date. Using the [station mapping](../data/processed/station_mapping.parquet), the [integrated detail](../data/processed/ridership_integrated.parquet) retains all **5,798,700 rows and 206,840,877 journeys**.

A complete match rate demonstrates coverage. A manually approved match can still point to the wrong location, which is why the original label, chosen GTFS ID and review rationale remain available for inspection.

## Phase 4. Analysis

### 05. Demand patterns

[Open Notebook 05](../notebooks/05_exploratory_analysis.ipynb) · [Demand findings](../reports/eda_findings.md) · [Seven reconciliation checks](../reports/tables/eda_reconciliation.csv)

Notebook 05 reads the date, origin ID, destination ID and journey count from the integrated table. It checks the row count, total journeys and date coverage against the integration audit before producing three reusable views.

| Output | Grouping | What it answers |
|---|---|---|
| [Daily demand](../reports/tables/daily_demand.csv) | Calendar date | How much demand did the network record each day? |
| [Station rankings](../reports/tables/station_rankings.csv) | Station ID, keeping arrivals and departures separate | Which station IDs handled the most activity? |
| [OD matrix](../reports/tables/od_matrix.csv) | Ordered origin and destination | How much activity flowed in each direction? |

**Time comparisons.** The 340 days averaged **608,356 journeys** with a median of **667,632**. Low-demand days pull the mean down. The range ran from 304,523 on 22 February to 805,763 on 5 November. The weekday-specific check identified 29 unusually low days and six unusually high ones. These labels describe the distribution. Establishing a cause for any single date would require independent evidence.

There were 242 weekdays and 98 weekend days. Comparing their sums would mostly reflect the unequal number of dates. Comparing daily means gives a clearer measure.

| Period | Days | Average journeys per day |
|---|---:|---:|
| Monday to Friday | 242 | 668,763 |
| Saturday and Sunday | 98 | 459,187 |

The weekend change relative to weekdays is `100 × (459,187 / 668,763 − 1)`, or **−31.3%**. Weekday here means Monday to Friday, including holidays that fall on those dates. December contains only six days, so the monthly ranking uses complete months. The weekly chart likewise uses full Monday–Sunday weeks.

![Daily demand by weekday across the 340-day snapshot. Saturday and Sunday have lower average journeys than Monday to Friday.](../reports/figures/05_weekdays.png)

**Station activity.** Bukit Bintang (`KG18`) led the station IDs with **18,506,869 endpoints**. Its share uses 413,681,754 endpoints as the denominator. Dividing by the network journey count would double the share. Ordered by activity, 73 station IDs accounted for at least 80% of endpoints.

**Where the totals meet.** Seven views of the same records must each total 206,840,877. They are daily, monthly, weekly, origin, destination, directed pairs and the sum of same-station and inter-station journeys. Partial weeks and months still contribute to the reconciliation even when they are omitted from a chart.

**Connection to forecasting.** Across the whole snapshot, Pearson correlation was 0.401 with yesterday's count, 0.690 with the count seven days earlier and 0.695 with the count 28 days earlier. A strong association makes the weekly rule a serious benchmark. The slightly higher 28-day correlation does not tell us which rule has the smaller future error. [The lag profile](../reports/tables/lag_correlations.csv) motivates the comparison in Notebook 08.

### 06. Geospatial analysis

[Open Notebook 06](../notebooks/06_geospatial_analysis.ipynb) · [Spatial findings](../reports/geospatial_findings.md) · [Location lookup](../reports/tables/station_location_lookup.csv) · [Distance bands](../reports/tables/distance_bands.csv)

The geographic analysis starts with station and OD summaries from Notebook 05 and the mapping from Notebook 04. It groups stations at identical latitude and longitude. All 166 matched IDs had distinct coordinate pairs. This is compatible with finding repeated coordinates among the full 187 GTFS records. The two checks cover different populations.

Exact coordinates are a reproducible grouping rule. Two platforms at a single interchange can have slightly different coordinates, so a location here need not represent an entire physical interchange.

#### Fair station comparisons

The day-type comparison requires both departure and arrival records on every date. **134 of 166 locations** met that condition. The other 32 stay in total activity figures, with their weekday and weekend comparisons left blank. Coding an absent arrival record as zero would make a partially observed location look quieter than the evidence supports.

Among the ten busiest eligible locations, three stations show why a network average is insufficient for local planning.

| Location | Weekday endpoints per day | Weekend endpoints per day | Change |
|---|---:|---:|---:|
| Ampang Park · KJ09 | 31,308 | 13,794 | −55.9% |
| Pasar Seni · KJ14 | 23,312 | 31,554 | +35.4% |
| Bukit Bintang · KG18 | 54,844 | 53,414 | −2.6% |

Pasar Seni averaged about **8,242 extra endpoints** per weekend day while demand fell across the network. Applying the network decline uniformly would give the wrong direction at that station. These patterns support a closer look at local demand. The data cannot establish a passenger's purpose for travelling.

#### Directional pairs and corridors

The two directions of an OD pair can be combined without losing their individual counts. The notebook orders the endpoint IDs consistently, retains the original direction in a separate field and totals the two columns.

| Worked example | Journeys |
|---|---:|
| KLCC → Ampang Park | 798,322 |
| Ampang Park → KLCC | 686,672 |
| **Combined corridor** | **1,484,994** |
| Largest direction minus smallest | 111,650 |

A missing reverse direction would leave the comparison incomplete. For ranking, the project requires records for both directions across all 340 days and a positive combined count. Of the 13,695 possible pairs of distinct locations, **6,631** qualified. Together they represent **88.3% of network journeys**. The map displays the busiest 20 eligible corridors. Drawing fewer lines improves readability, while the [corridor table](../reports/tables/location_corridors.csv) retains the wider comparison.

#### Distance and demand

The Haversine formula estimates geographic distance from the two endpoint coordinates. The calculation converts degrees to radians and uses an Earth radius of 6,371 km. The arc between locations can be considerably shorter than the rail route.

The question is whether more distant pairs tend to rank lower in demand. **Spearman correlation** compares ranks and allows a curved but consistently increasing or decreasing relationship. It also reduces the influence of a few extremely busy pairs. Sample size alone would be a poor reason to choose it.

```python
rho = sample.km.rank().corr(sample.journeys.rank())
```

Across comparable corridors, the rank correlation was **−0.296**. Median demand across the observation period fell from about 29,804 journeys for pairs under 2 km apart to 3,029 for pairs at least 20 km apart. The wide variation within those groups limits the usefulness of distance alone. Station size, network connections and surrounding land use are possible explanations to investigate.

The [station activity](../reports/maps/station_demand.html), [weekend change](../reports/maps/weekend_demand.html) and [corridor](../reports/maps/od_flow_map.html) maps use Leaflet. Open the downloaded HTML files in a browser with internet access for the map library and tiles. Lines connect endpoints. They cannot identify trains used, transfers or crowding on intermediate track segments.

## Phase 5. Forecasting

### 07. Feature engineering

[Open Notebook 07](../notebooks/07_feature_engineering.ipynb) · [Feature dictionary](../reports/tables/feature_dictionary.csv) · [Feature audit](../reports/tables/feature_audit.csv) · [Modelling table](../data/processed/daily_features.csv)

**Forecast question.** Given the weekday and observed network totals through yesterday, how many journeys will the network record today? The target `journeys` is a count. A regression model estimates its numerical value. A weekday is categorical even when stored as an integer.

The calculation starts from Notebook 05's daily series. The notebook checks the calendar, sorts by date and verifies that every date occurs once. A lag of seven rows only means seven calendar days when that condition holds.

| Input | Information available for Thursday 29 January 2026 | Value |
|---|---|---:|
| `day_of_week` | Thursday, with Monday encoded as 0 | 3 |
| `lag_1` | Wednesday 28 January | 691,831 |
| `lag_7` | Thursday 22 January | 676,378 |
| `lag_14` | Thursday 15 January | 673,409 |
| `lag_28` | Thursday 1 January | 483,901 |
| `rolling_mean_7` | Average from 22 to 28 January | 610,796.86 |
| `rolling_mean_28` | Average from 1 to 28 January | 594,662.79 |
| **Target** | **Journeys recorded on 29 January** | **684,527** |

**The order of operations matters.** A rolling mean that includes 29 January would give the model part of the answer. Shifting first moves the latest eligible observation to 28 January. Requiring a complete window also prevents early averages based on fewer observations.

```python
previous_day = daily["journeys"].shift(1)
for window in windows:
    features[f"rolling_mean_{window}"] = previous_day.rolling(
        window=window, min_periods=window
    ).mean()
```

Notebook 07 cross-checks each feature against calendar dates and historical slices. For example, the seven counts behind the first weekly mean sum to 4,275,578. Dividing by seven gives 610,796.86. Today's actual count is reserved for scoring. The `date` and `split` fields organise the rows and stay outside the predictor list.

#### Where the 256 training dates come from

| Period in 2026 | Days | Purpose |
|---|---:|---|
| 1–28 January | 28 | Supply history for the first complete feature row |
| 29 January–11 October | 256 | Fit and tune candidates on earlier observations |
| 12 October–8 November | 28 | Select among tuned candidates and baseline rules |
| 9 November–6 December | 28 | Evaluate the selected approach against last week |

The 340 days yield **312 complete feature rows** after the first 28 days supply history. Reserving two four-week windows leaves **256 training dates**. Each window contains four of every weekday. The history is still used even though it cannot supply complete training examples.

Correlations in the [feature report](../reports/tables/feature_correlations.csv) use the training dates. Earlier descriptive work covered the full snapshot, including the final month. The test dates were held out of model fitting, tuning and selection, although the historical series had already been explored.

### 08. Model training and tuning

[Open Notebook 08](../notebooks/08_model_training_and_tuning.ipynb) · [Fold scores](../reports/tables/cross_validation_results.csv) · [Chosen settings](../reports/tables/best_hyperparameters.csv) · [Validation comparison](../reports/tables/model_validation_comparison.csv)

The primary measure is **mean absolute error (MAE)**. It averages the size of the daily miss in journeys. Overestimates and underestimates carry equal weight and cannot cancel each other out. The weekly reference predicts exactly what was recorded on the same weekday seven days earlier. Yesterday's count and the count four weeks ago provide two additional rules.

Three regression families each use two sets of inputs. **Set A** contains weekday and four lags. **Set B** adds the preceding 7-day and 28-day means. This yields six learned candidates and three baseline rules. The comparison asks both whether a model helps and whether the two averages add anything to the lags.

| Family | Reason to include it | How complexity is controlled |
|---|---|---|
| Linear regression | Gives a transparent additive reference for weekday and demand history. | One weekday is the reference category. There is no penalty to tune. |
| Ridge regression | Overlapping lags and means carry related information. A penalty can stabilise their fitted weights. | Compare five penalty values from 0.01 to 100. |
| Random forest | Allows non-linear effects and interactions between weekday and recent demand. | Use 200 trees with a fixed seed. Tune depth, minimum leaf size and the fraction of features considered at a split. |

**Preprocessing belongs inside the pipeline.** One-hot encoding lets each weekday have its own effect. Using integers directly in a linear model would force a constant change from Monday to Tuesday, Tuesday to Wednesday and so on. Linear and Ridge models standardise the history variables. Scaling gives the Ridge penalty a comparable meaning across variables with different spreads. Tree splits use the original numeric scales.

#### Tuning on earlier dates

A random split could put a later date in training while an earlier one sits in validation. The later row might even contain that earlier target as a lag. The expanding folds instead fit each pipeline, including its scaler, only on dates preceding the block being scored.

| Fold | Fitting dates, all starting 29 January | Days fitted | Following 28 days scored |
|---|---|---:|---|
| 1 | Through 19 July | 172 | 20 July–16 August |
| 2 | Through 16 August | 200 | 17 August–13 September |
| 3 | Through 13 September | 228 | 14 September–11 October |

![Three expanding training windows followed by 28-day scoring blocks, all within the training period.](../reports/figures/cross_validation_timeline.png)

The search uses `TimeSeriesSplit` with three splits, a 28-day test size and zero gap. A zero gap matches the assumption that yesterday's total is available. Within a scoring block the fitted parameters stay fixed, while observed history advances daily. This simulates successive one-day forecasts. A single forecast for the next 28 days would require a different experiment.

#### Selecting on validation

Within each family and feature set, the mean fold MAE determines the tuning settings. The selected settings are then fitted on all 256 training days. The following 28 days decide the winner. The table is ordered by validation MAE, with values rounded to whole journeys per day.

| Candidate | Mean fold MAE | Validation MAE |
|---|---:|---:|
| **Ridge B** | 45,111 | **27,485** |
| Linear B | 45,132 | 27,568 |
| Ridge A | 42,515 | 27,653 |
| Linear A | 46,405 | 31,750 |
| Same weekday last week | 43,752 | 34,923 |
| Forest B | 49,416 | 38,098 |
| Forest A | 50,676 | 41,615 |
| Four weeks ago | 50,651 | 42,436 |
| Yesterday | 97,035 | 81,185 |

**Why select Ridge B when Ridge A had the best fold score?** The folds tune settings on the training period. The later validation window decides between candidates. Ridge B with `alpha = 0.1` had the lowest validation MAE, **21.3% below the weekly rule**. The weekly rule had beaten Ridge B on average in the earlier folds, so their relative performance already varied over time.

Ridge B's lead over Linear B was just **83 journeys per day**. Its lead over Ridge A was **168** using unrounded scores. Those margins provide little evidence of a lasting advantage from regularisation or rolling means. Ridge A and B also selected different penalties, so the comparison cannot isolate the effect of the averages alone.

**Freeze the choice before testing.** Save the [validation forecasts](../reports/tables/validation_predictions.csv) made from the original training period, then refit the chosen pipeline on all **284 training and validation dates**. The [model metadata](../models/model_metadata.json) records the features, period, settings and model checksum. Scoring the refitted model on its own validation dates would give an overly optimistic view of selection performance.


### 09. Evaluation and interpretation

[Open Notebook 09](../notebooks/09_model_evaluation_and_interpretation.ipynb) · [Daily predictions](../reports/tables/test_predictions.csv) · [Test metrics](../reports/tables/test_model_metrics.csv) · [Evaluation manifest](../reports/evaluation_manifest.json)

The final notebook checks that the saved pipeline, metadata, validation files and features belong together. It verifies the scikit-learn version, model checksum, Ridge penalty, input order and the number of rows used by the scaler. It also compares the fitted scaling statistics with the 284 development rows.

A useful independent check recovers the original calendar. The first 28 values of `lag_28` correspond to 1–28 January. Prepending them to the 312 target values reconstructs the 340 daily counts. The notebook checks the total against 206,840,877 and recalculates the lags and means.

#### One day at a time

For each test date, rebuild the inputs from the available history, compare them with the saved feature row and record both forecasts. Only then append the observed count. The following example condenses the loop and omits the input checks.

```python
for row in test.itertuples(index=False):
    values = inputs_for(row.date, history)
    x_day = pd.DataFrame([values], columns=fields)
    ridge_prediction = max(0.0, float(pipeline.predict(x_day)[0]))
    weekly_prediction = values["lag_7"]
    forecast_rows.append((row.date, history.index[-1], ridge_prediction, weekly_prediction))
    history.loc[row.date] = row.journeys
```

The model's weights remain fixed through 6 December. Its inputs change as new counts arrive. For example, the 10 November forecast can use the observed total for 9 November because that day has ended. Every `history_through` value in the predictions file must be exactly one day before the forecast date.

#### How to read the errors

Signed error is **forecast minus actual**. A positive value means the forecast was too high. MAE answers how far the prediction missed on an average day. Root mean squared error (RMSE) gives more weight to large misses. Weighted absolute percentage error (WAPE) divides the sum of absolute misses by the total observed journeys.

| Test measure · 9 November–6 December | Last week | Ridge B |
|---|---:|---:|
| MAE, journeys per day | 53,257 | **29,349** |
| RMSE, journeys per day | 80,324 | 55,047 |
| WAPE | 8.22% | 4.53% |
| R² | 0.461 | 0.747 |
| Mean signed error, journeys per day | +13,640 | −5,924 |
| Days below actual demand | 13 of 28 | 22 of 28 |

Ridge was closer on **19 of 28 days**. Its MAE advantage was **23,908 journeys per day**, or `100 × (1 − 29,349.42 / 53,257.43) = 44.9%`. That percentage measures a reduction in error relative to a specific rule. It gives no direct estimate of the number of extra passengers served.

R² compares squared error with the variation around the test period's observed mean. That mean is available after the period ends, so the weekly rule remains the useful operational comparison.

The [validation and test comparison](../reports/tables/validation_test_comparison.csv) adds an important qualification. Ridge's MAE rose from 27,485 to 29,349. The weekly rule's MAE rose much further, from 34,923 to 53,257. The relative gain grew because the benchmark struggled more.

#### Two Mondays explain the result

| Forecast date | Actual journeys | Last week | Ridge B | Which was closer? |
|---|---:|---:|---:|---|
| 9 November | 470,696 | 708,626 | 731,089 | Last week by 22,463 |
| 16 November | 693,842 | 470,696 | 680,427 | Ridge by 209,731 |

On **9 November**, both methods anticipated a much busier Monday. Ridge overshot by 260,393 journeys. That one day accounts for **31.7% of Ridge's absolute error and 79.9% of its squared error**. This explains why RMSE is so much higher than MAE.

On **16 November**, the weekly rule copied the unusually low total from 9 November. It missed by 223,146 journeys. Ridge used additional history and missed by only 13,415. The example shows how a one-day shock can produce a second weekly error seven days later. The observations alone cannot establish why demand fell on the first Monday.

![Weekly comparison of Ridge and the weekly rule. Most of the overall improvement comes from the first two weeks, and last week's count wins the fourth week.](../reports/figures/weekly_forecast_stability.png)

**How stable was the gain?** Subtract Ridge's absolute error from the weekly rule's absolute error on each date. Sum those daily differences for the first 14 days and divide by the sum for all 28. The first half accounts for **99.5% of the net reduction**. In the last 14 days the average advantage was only **245 journeys per day**. Ridge won the third week, but its advantage almost disappeared when the weekly rule won the fourth week by a similar amount.

| Week starting | Last week MAE | Ridge MAE | Daily error saved by Ridge |
|---|---:|---:|---:|
| 9 November | 111,127 | 57,439 | +53,689 |
| 16 November | 72,402 | 30,948 | +41,453 |
| 23 November | 24,058 | 14,375 | +9,683 |
| 30 November | 5,443 | 14,636 | −9,193 |

Differences are calculated before rounding. See the [weekly results](../reports/tables/weekly_test_performance.csv) and [largest errors](../reports/tables/largest_forecast_errors.csv) for the underlying values.

#### What the fitted model learned

Ridge adds an intercept, a weekday term and contributions from standardised history variables. For a history variable, subtract its fitted mean, divide by its fitted standard deviation and multiply by its coefficient. Adding the contributions recreates each forecast.

| Contribution on 9 November | Journeys, rounded |
|---|---:|
| Intercept | +606,596 |
| Monday indicator | +107,461 |
| Four lag terms combined | −32,247 |
| Two rolling means combined | +49,278 |
| **Forecast from unrounded terms** | **731,089** |

The recent averages lifted the forecast more than the lag terms lowered it. The model had no explicit information about a sudden change on that date. The [contribution table](../reports/tables/prediction_contributions.csv) reconstructs all 28 predictions, including any adjustment to keep the result non-negative.

**How large is a coefficient?** For yesterday's count, one fitted standard deviation was about 120,726 journeys. Its Ridge coefficient was +45,415. Holding the other inputs fixed, a shift of that size adds about 45,415 journeys to the prediction. The units matter because the model uses standardised inputs.

**Why is the fitted seven-day coefficient negative when its correlation was positive?** The correlation describes a two-variable relationship. The fitted coefficient measures the change associated with `lag_7` while the weekday, other lags and both averages are held fixed. These features share information. The sign can change once the other predictors are included. It would be misleading to claim that higher ridership last week causes a drop this week.

[Regression coefficients](../reports/tables/ridge_coefficients.csv) · [Weekday errors](../reports/tables/weekday_error_analysis.csv) · [Final evaluation](../reports/final_evaluation_summary.md)

## Reproduction checks

The [setup instructions](../README.md#running-the-project) cover installation. Choose the starting point according to the question being checked.

| Goal | Starting point | Evidence of a successful run |
|---|---|---|
| Reproduce the forecast | Use the committed [daily features](../data/processed/daily_features.csv). Run 08, then 09 in the same environment. | Ridge B, `alpha = 0.1`, 284 refit rows, 28 predictions and test MAE near 29,349. |
| Rebuild historical features | Use [daily demand](../reports/tables/daily_demand.csv) or its matching Parquet file. Run 07–09. | 340 consecutive dates, 312 complete rows, seven inputs and the same split boundaries. |
| Audit the full pipeline | Run 00–09 from a separate working copy and compare both source checksums with the [snapshot record](../DATA_SOURCES.md). | Zero discrepancies in 102,000 comparisons, 166 matched IDs and the same journey totals through integration and aggregation. |

**Keep related files together.** Notebook 08 prefers the Parquet features when available. Notebook 09 prefers CSV. An old local Parquet file can silently change the training input even when the committed CSV is current. Regenerate both from the same run of 07 or use the CSV in a clean checkout. If a version or checksum check fails, rerun 08 and use its own model, metadata, validation predictions and comparison table together.

**Check the headline independently.** From the repository root, the following calculation uses the exported forecasts. It needs neither the model nor the raw OD file.

```python
import pandas as pd

p = pd.read_csv("reports/tables/test_predictions.csv", parse_dates=["date", "history_through"])
assert len(p) == 28 and p.date.is_unique
assert (p.date - p.history_through).eq(pd.Timedelta(days=1)).all()

ridge_error = (p.ridge - p.actual).abs()
weekly_error = (p.weekly - p.actual).abs()
gain = 100 * (1 - ridge_error.mean() / weekly_error.mean())
print(f"MAE reduction {gain:.1f}%")        # 44.9%
print(f"Underestimates {(p.ridge < p.actual).sum()}")  # 22
```

**Keeping computation manageable.** Large, repeated labels are stored as categories where practical. Station matching runs on distinct IDs before the lookup is joined back to millions of records. Parquet lets Notebook 05 read only the four columns it needs. The map calculations use aggregated station and pair tables. Model tuning operates on daily rows, so adding more OD records on the same dates would increase processing work without increasing the number of training days.

## Limits and next steps

**Planning judgement.** Use Ridge B as a provisional next-day network estimate alongside the weekly rule. Retain a review step for unusual dates and track underestimates separately. A large positive error on 9 November partly offset many smaller negative errors in the signed average. If underestimating demand is especially costly, define that cost before testing a different objective on new data.

| Limitation | Why it matters | Next check |
|---|---|---|
| Yesterday's count may arrive late. | Every lag and rolling mean assumes a specific information cutoff. | Measure publication delay. If counts arrive later, rebuild the features and repeat the evaluation using the real cutoff. |
| The series covers 340 days and the test covers four weeks. | Annual patterns and rare disruptions have little independent evidence. | Collect further history and repeat the comparison on several later windows, preserving a fresh final holdout. |
| The only calendar input is weekday. | The model cannot anticipate exceptional dates from a schedule. | Test verified holidays or events known before prediction time, using the same baseline and date splits. |
| Demand is aggregated by day and endpoints. | Daily OD counts cannot establish train loads, platform queues or hourly peaks. | Obtain time-stamped counts and service data before making capacity recommendations. |

**Decision to revisit.** Keep publishing the weekly comparison alongside Ridge. If later windows resemble the final test week, the simpler weekly rule may be the better planning forecast.

[Back to the reading guide](#reading-guide) · [Project overview](../README.md)

Author: **[Pyae Khant Kyaw](https://www.linkedin.com/in/pyae-khant-kyaw-591726390/)** 