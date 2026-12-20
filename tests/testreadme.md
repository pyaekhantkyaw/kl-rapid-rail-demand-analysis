# Klang Valley Rapid Rail Demand Analysis

**Author:** [Pyae Khant Kyaw](https://www.linkedin.com/in/pyae-khant-kyaw-591726390/)

An end-to-end data analytics and predictive modeling project investigating public transport demand across the Klang Valley rapid rail network (LRT, MRT, and Monorail) using Malaysia Open Data origin-destination ridership records and Prasarana GTFS static transit feeds.

---

## Project Objective

To investigate public transport demand patterns across the Klang Valley rapid rail network by integrating daily origin-destination (OD) ridership records with geographical transit network metadata, culminating in interactive geospatial visualizations, a Power BI dashboard, and baseline ridership forecasting.

## Research Questions

1. **Temporal Trends:** How does daily rapid rail ridership vary over time (weekdays vs. weekends, public holidays, and seasonal shifts)?
2. **High-Demand Corridors:** Which stations and origin-destination station pairs experience the highest recorded passenger demand?
3. **Spatial Distribution:** How is rail ridership distributed geographically across the Klang Valley network?
4. **Demand Forecasting:** Can historical demand patterns predict future station-level or network-wide ridership?

---

## Data Sources

| Dataset | Source | Format | Description |
| :--- | :--- | :--- | :--- |
| **Daily Origin-Destination Ridership** | [Malaysia Open Data (`data.gov.my`)](https://data.gov.my/) | Apache Parquet | 5.9M+ daily origin-destination passenger trip records across Rapid Rail KL (`rapidrail_2026_daily.parquet`). |
| **Prasarana GTFS Static Feed** | [Malaysia Open API (`api.data.gov.my`)](https://developer.data.gov.my/) | GTFS ZIP (`.txt`) | Standardized transit feed containing 187 stations (`stops.txt`), rail lines (`routes.txt`), schedules (`calendar.txt`, `frequencies.txt`), and track geometries (`shapes.txt`). |

---

## Tech Stack

* **Language:** Python 3.9+
* **Data Ingestion & Wrangling:** `pandas`, `pyarrow`, `requests`, `zipfile`, `hashlib`
* **Geospatial Analysis & Mapping:** `geopandas`, `folium`
* **Machine Learning & Forecasting:** `scikit-learn`
* **Business Intelligence & Reporting:** Microsoft Power BI

---

## Repository Structure

```text
kl-rapid-rail-demand-analysis/
├── data/
│   └── raw/                        # Immutable raw downloads & acquisition logs (gitignored)
│       ├── gtfs/                   # Extracted Prasarana GTFS .txt tables
│       ├── acquisition_metadata.json
│       ├── gtfs_rapidrail.zip
│       └── rapidrail_2026_daily.parquet
├── notebooks/
│   ├── 00_project_setup.ipynb      # Project scope, research questions, and environment overview
│   └── 01_data_acquisition.ipynb   # Automated ingestion, schema inspection, checksums & verification
│   ├── 02_data_validation.ipynb    # Schema checks, completeness audits, outlier & ID gap profiling
│   └── 03_data_cleaning.ipynb      # Label parsing, A0 rollup reconciliation, flagging & interim export
│   ├── 04_data_integration.ipynb   # Station ID resolution, GTFS enrichment & reconciliation audit
│   └── 05_exploratory_analysis.ipynb              # Temporal dynamics, station/corridor concentration & daily baselines to understand histroical demand
│   ├── 06_geospatial_analysis.ipynb    # Station network topology, spatial clustering & OD flow mapping to understand geographical demand 
│   └── 07_feature_engineering.ipynb    # One-day-ahead lags, rolling means, leakage audit & temporal splits to engineer predictive features
│   └── 08_model_training_and_tuning.ipynb    # train, tune and select forecasting Models
│   ├── 09_model_evaluation_and_interpretation.ipynb # to evaluate, interpret and communicate forecasting performance
├── DATA_SOURCES.md                 # Detailed documentation of data schemas and endpoints
├── README.md                       # Project documentation
└── requirements.txt                # Python dependencies
```

---

## Project Progress & Roadmap

- [x] **Phase 1: Foundation & Acquisition (`00_project_setup.ipynb`, `01_data_acquisition.ipynb`)** – Defined project objectives, research questions, and environment dependencies; built an atomic, stream-based ingestion pipeline to fetch `rapidrail_2026_daily.parquet` (5,900,700 rows) and Prasarana GTFS Static data, verified archive integrity, and logged SHA-256 checksums to `acquisition_metadata.json`.
- [x] **Phase 2: Data Quality & Preparation (`02_data_validation.ipynb`, `03_data_cleaning.ipynb`)** – Audited schema integrity across 340 days (`2026-01-01` to `2026-12-06`), separated `102,000` `A0: All Stations` summary rollups (`0` discrepancies) into `ridership_aggregates.parquet`, retained `5,798,700` clean OD records (`206,840,877` passengers) with behavioral flags (`is_same_station`, `is_zero_demand`, `is_shared_coordinate`), and exported interim Parquet datasets and audit scorecards.
- [x] **Phase 3: Data Integration (`04_data_integration.ipynb`)** – Resolved station ID and naming discrepancies (`58.43%` $\rightarrow$ `100.00%` across all `166` station IDs) via regex normalization and verified overrides, constructed a `1:1` master station lookup (`station_mapping.parquet`), and enriched both origin and destination endpoints (`ridership_integrated.parquet`) with `100%` row and passenger preservation.
- [x] **Phase 4: Data Analysis (`05`–`06` Notebooks)** – Conduct exploratory data analysis (EDA) on temporal demand trends, top OD corridors, and interactive geospatial mapping with `GeoPandas` and `Folium`.
- [ ] **Phase 5: Data Science (`07`–`09` Notebooks)** – Engineer temporal, holiday, and lag features; train, tune, and evaluate station- and network-level ridership forecasting models using `scikit-learn`.
- [ ] **Phase 6: Business Intelligence (`powerbi/`)** – Build an interactive Power BI executive dashboard for station, line, and corridor demand exploration.
- [ ] **Phase 7: Communication (`reports/` & `README.md`)** – Consolidate final analytical findings, model evaluation summaries, and executive documentation.

---
## Key Visualisations

### Daily Passenger Demand
![Daily demand](reports/figures/02_daily_trend.png)

### Weekday Demand
![Weekday demand](reports/figures/05_weekdays.png)

### Station Demand Concentration
![Demand concentration](reports/figures/13_concentration.png)
---

## Key Data Findings (Phase 1 Inspection)

During schema inspection in `01_data_acquisition.ipynb`, several structural considerations were identified for Phase 2 cleaning:
* **Composite Station Labels:** The ridership dataset encodes stations as `"<Station_ID>: <Station_Name>"` (e.g., `AG01: Sentul Timur`), whereas GTFS `stops.txt` separates `stop_id` (`AG18`) and `stop_name` (`AMPANG`).
* **Network-Wide Aggregate Rows:** The ridership file includes `"A0: All Stations"` summary rows representing total arrivals/departures across the entire network, which must be separated from station-to-station pairs to prevent double-counting.
* **Interchange Multiplicity:** Interchange stations appear multiple times in `stops.txt` (once per intersecting `route_id`), requiring deduplication or route-level mapping during geospatial joins.

---
## Validation and Cleaning Results (Phase 2)

Summary of dataset integrity and row counts before and after preprocessing:

| Metric | Before Cleaning | After Cleaning |
| :--- | ---: | ---: |
| Ridership records | 5,900,700 | 5,798,700 |
| Aggregate records included | 102,000 | 0 |
| Quarantined records | — | 0 |
| Observed days | 340 | 340 |
| Missing days | 0 | 0 |
| Daily record count | 17,355 | 17,055 |
| Same-station records | 45,560 | 45,560 |
| Zero-demand records | Unassessed | 991,373 |
| Unusual days | 35 | 35 |
| GTFS records | 187 | 187 |
| Station ID matching | 0% | 58.43% |
| Aggregate discrepancies | Unknown | 0 |
| Unaccounted records | — | 0 |

### Key Discovery: Resolving 3x Ridership Triple-Counting

> **Impact:** Identified and resolved triple counting that overstated passenger demand by **200%**, reconciling 102,000 aggregate records with **zero discrepancies**.

#### Root Cause
The raw dataset mixes granular station-to-station trips with pre-calculated origin and destination totals in the same table. Summing raw rows directly counts every passenger three times:

---
## Key Data Integration Outcomes (Phase 3)

In `04_data_integration.ipynb`, cleaned origin-destination ridership records (`5,798,700` rows; `206,840,877` passenger journeys across `340` days) were enriched with Prasarana GTFS station metadata (`187` stops) via sequential `many_to_one` `LEFT JOIN`s, achieving **100% station, record, and passenger-weighted geographical coverage** with **0 join-induced duplicate rows**.

### Integration Reconciliation Scorecard

| Metric | Before Integration | After Integration | Status |
| :--- | ---: | ---: | :---: |
| **Detailed OD Records** | 5,798,700 | 5,798,700 | ✅ |
| **Total Passenger Journeys** | 206,840,877 | 206,840,877 | ✅ |
| **Observed Calendar Days** | 340 | 340 | ✅ |
| **Matched Station IDs** | 97 / 166 | 166 / 166 | ✅ |
| **Station ID Coverage** | 58.43% | 100.00% | ✅ |
| **Fully Mapped OD Records** | — | 5,798,700 (100%) | ✅ |
| **Passenger-Weighted Geo Coverage** | — | 100.00% | ✅ |
| **Join-Induced Duplicate Records** | — | 0 | ✅ |

### Station Entity Resolution (`58.43%` $\rightarrow$ `100.00%`)

- **Exact Matching (`89` stations — `53.61%`):** Direct `stop_id` and normalized `stop_name` agreement between OD labels and GTFS `stops.txt`.
- **Standardised Regex Matching (`67` stations — `40.36%`):** Automated leading-zero normalization (`AG01` $\rightarrow$ `AG1`) and `PYL` $\rightarrow$ `PY` prefix standardization (`PYL01` $\rightarrow$ `PY1`), lifting automated matching to **93.98% (`156 / 166`)** with zero ID collisions.
- **Documented Manual Review (`10` stations — `6.02%`):** Explicit, collision-checked overrides in `station_mapping.parquet` resolving naming abbreviations (`KG10` TTDI), spelling variants (`KG29` Hussein), corporate sponsorship suffixes (`AG06`, `KJ11`, `KJ15`, `KJ16`, `KJ27`, `SA15`, `SP22`), and the `KG18` $\rightarrow$ `KG18A` (Bukit Bintang) GTFS code suffix.

---
## Key Exploratory Data Analysis Outcomes (Phase 4 — Notebook 05)

In `05_exploratory_analysis.ipynb`, the integrated Rapid Rail dataset (`5,798,700` OD records; `206,840,877` recorded passenger journeys across `340` calendar days from `01 Jan 2026` to `06 Dec 2026`) was analyzed across temporal, station-level, and corridor dimensions. All seven independent aggregation views reconciled to **100.00% (`206,840,877` journeys)** with zero accounting discrepancies, producing `16` analytical figures and modeling-ready Parquet/CSV summaries for spatial analysis (Notebook 06) and forecasting (Phase 5).

### Network Demand & Structural Scorecard

| Metric | Result | Analytical Context |
| :--- | ---: | :--- |
| **Total Recorded Journeys** | 206,840,877 | Reconciled across all 7 aggregation views (`340` days) |
| **Mean / Median Daily Demand** | 608,356 / 667,632 | Median exceeds mean by `59,276` due to weekend/trough pull |
| **Peak / Trough Daily Demand** | 805,763 / 304,523 | `5 Nov 2026` vs. `22 Feb 2026` (`2.65×` peak-to-trough ratio) |
| **Highest Average Daily Ridership** | November 2026 | With 655,449 journeys per day among complete months. |
| **Weekday vs. Weekend Mean** | 668,763 vs. 459,187 | `-209,576` journeys (`-31.3%` on weekends; `Friday` peaks) |
| **Flagged Unusual Days** | 35 / 340 (10.29%) | `29` low-demand (`82.9%`) and `6` high-demand (`17.1%`), all retained |
| **Leading Station ID** | Bukit Bintang (`KG18`) | `18,506,869` total endpoint activity (`origin + destination`) |
| **Endpoint Concentration (`80%`)** | 73 / 166 IDs (43.98%) | Top `10` IDs = `27.0%`; `30` IDs = `50%` (broader than `80/20`) |
| **Same-Station Tap-In/Out** | 6,102,613 (2.95%) | Separated from `200,738,264` inter-station point-to-point trips |
| **Busiest Two-Way Corridor** | Ampang Park ↔ KLCC | `1,484,994` combined journeys (`~7.5%` directional imbalance) |
| **Lag-1 vs. Lag-7 Correlation** | 0.40 vs. 0.69 | Strong 7-day weekly periodicity (`Pearson r`) |

### Core Analytical Findings

- **Bimodal Workday vs. Weekend Regime (`-31.3%` Weekend Drop):** Daily ridership splits into two distinct operating regimes—workdays (`Mon–Fri`) average `668,763` journeys (peaking on `Friday`), whereas weekends (`Sat–Sun`) drop by `209,576` journeys to `459,187`. This bimodal structure explains why the overall daily median (`667,632`) sits `59,276` journeys above the daily mean (`608,356`), and motivates differentiated weekday/weekend service and maintenance scheduling (pending hourly capacity verification).
- **Weekday-Specific Outlier Retention (`35` Flagged Dates):** Applying weekday-specific Tukey fences (`Q1 − 1.5·IQR` to `Q3 + 1.5·IQR`) flagged `35` unusual dates (`29` downward troughs spanning `82.9%` of anomalies, plus `6` upward surges). Retaining all `35` records preserves true demand shocks—such as the `304,523` trough on `22 Feb 2026` and the `805,763` peak on `5 Nov 2026`—while flagging them for verified holiday/disruption calendar reconciliation.
- **Broad Multi-Hub Concentration (`43.98%` of IDs for `80%` of Activity):** While `Bukit Bintang [KG18]` leads individual service-line endpoints (`18,506,869` endpoints), the top `10` station IDs capture `27.0%` of total activity, `30` IDs reach `50%`, and `73` of `166` IDs (`43.98%`) are required to reach `80%`. Because multi-line interchange complexes currently appear as separate line-coded IDs, Notebook 06 will evaluate spatial concentration after physical station grouping.
- **High-Volume Short-Hop Corridors & Directional Asymmetry:** Excluding same-station tap-ins/outs (`6,102,613` journeys; `2.95%`), the busiest directed flow is `KLCC [KJ10] → Ampang Park [KJ09]` (`798,322` journeys) versus `686,672` in reverse—forming the top two-way corridor among `6,631` fully observed pairs (`1,484,994` combined journeys; `111,650`-journey or `~7.5%` directional imbalance) for geospatial inspection in Notebook 06.
- **Strong Weekly Seasonality for Forecasting (`Lag-7 r = 0.69`):** Autocorrelation across lags `1–28` shows substantially stronger persistence at whole-week intervals (`Pearson r = 0.69` at `lag 7`) than consecutive days (`r = 0.40` at `lag 1`), establishing a 7-day seasonal naive benchmark for Phase 5 demand modeling.
---
## Key Geospatial & Spatial Analysis Outcomes (Phase 4 — Notebook 06)

In `06_geospatial_analysis.ipynb`, the `166` service-line station IDs and `6,631` two-way origin–destination corridors from Notebook 05 (`206,840,877` recorded journeys across `340` days) were mapped to physical coordinates, evaluated for spatial concentration, and segmented across weekday vs. weekend regimes and corridor distances. Coordinate validation confirmed a 1-to-1 mapping (`166` IDs to `166` distinct coordinate pairs), pinpointing sharp spatial divergence behind the network-wide `-31.3%` weekend drop and providing spatial features and maps for Phase 5 modeling.

### Spatial Structure & Corridor Scorecard

| Metric | Result | Analytical Context |
| :--- | ---: | :--- |
| **Coordinate Mapping Coverage** | 166 / 166 IDs (100%) | Mapped to `166` distinct coordinate pairs; rankings unchanged |
| **Leading Spatial Location** | Bukit Bintang (`KG18`) | Retained 1st place with `18,506,869` total endpoints |
| **Spatial Concentration (`80%`)** | 73 / 166 locations (43.98%) | Top `10` locations = `27.0%` of total endpoint activity |
| **Complete Weekend Reporting** | 134 / 166 locations | Eligible cohort for weekday vs. weekend spatial comparison |
| **Largest Weekend Drop (Top 10)** | Ampang Park | Down `~17,515` endpoints per weekend day (`-55.9%`) |
| **Largest Weekend Gain (Top 10)** | Pasar Seni | Up `+8,242` endpoints per weekend day (`+35.4%`) |
| **Steadiest Major Hub (Top 10)** | Bukit Bintang | Fell by only `-2.6%` on weekend days vs. `-31.3%` network drop |
| **Busiest Mapped Corridor** | KLCC ↔ Ampang Park | Led with `1,484,994` combined journeys |
| **Top 20 Mapped Corridors Share** | 19,004,053 journeys (9.19%) | Share of all `206,840,877` network journeys carried by top `20` pairs |
| **Distance–Volume Correlation** | Spearman `ρ = −0.296` | Across `6,631` comparable two-way corridors (negative distance decay) |
| **Median Volume (`< 2 km` vs. `≥ 20 km`)** | 29,804 vs. 3,029 | `9.84×` higher median corridor volume on short hops under `2 km` |

### Core Analytical Findings

- **Divergent Weekend Spatial Regimes (`-55.9%` Commuter Drop vs. `+35.4%` Leisure Surge):** While Notebook 05 established a `-31.3%` network-wide weekend decline, evaluating the `134` locations with complete reporting reveals contrasting local dynamics among the ten busiest eligible hubs. Office-anchored `Ampang Park` experienced the steepest contraction, falling by roughly `17,515` endpoints per weekend day (`-55.9%`), whereas retail- and tourism-oriented `Pasar Seni` grew by `8,242` endpoints (`+35.4%`) and `Bukit Bintang` held nearly steady (`-2.6%`), giving the weekend spatial map a clear functional segmentation between commuter and leisure nodes.
- **Unchanged Station Rankings & Multi-Hub Dispersion (`166` Distinct Coordinates):** Mapping all `166` ridership IDs resolved to `166` distinct coordinate pairs rather than collapsing multi-line interchanges into shared points, leaving station rankings and concentration metrics identical to Notebook 05. `Bukit Bintang [KG18]` retained first place (`18,506,869` endpoints), while the top `10` locations captured `27.0%` of activity and `73` locations (`43.98%`) were required to reach `80%`.
- **Top Corridor Concentration (`9.19%` of Network Volume in `20` Pairs):** `KLCC ↔ Ampang Park` led all point-to-point routes with `1,484,994` journeys. Collectively, the `20` major corridors rendered on the network flow map accounted for `19,004,053` journeys—representing `9.19%` of all recorded network trips concentrated along core urban trunk links.
- **Distance Decay with High Local Variance (`Spearman ρ = −0.296`):** Across all `6,631` comparable two-way corridors, trip volume showed a moderate negative rank correlation with route distance (`ρ = −0.296`), confirming that shorter corridors generally carry heavier passenger flows alongside substantial pair-level variation. Corridors under `2 km` recorded a median volume of `29,804` journeys—nearly ten times the `3,029` median observed on corridors of `20 km` or more.
---
## Phase 5.1 — Daily Demand Feature Engineering (Notebook 07)

Prepares the modeling table for **Experiment A (one-day-ahead daily `journeys`)** using only day $t$ calendar info and demand through $t-1$. Holiday features, Experiment B (station-level), and model evaluation (Notebook 08) are out of scope.

## Features (7)
- **Calendar:** `day_of_week` (`0–6`)
- **Lags:** `lag_1`, `lag_7`, `lag_14`, `lag_28`
- **Rolling means:** `rolling_mean_7`, `rolling_mean_28` (shifted by 1 day, full window required)

## Chronological Split (340 days → 312 model rows)
- **History (dropped warm-up):** 1 Jan – 28 Jan 2026 (28 days)
- **Train:** 29 Jan – 11 Oct 2026 (256 days, ~82%)
- **Validation:** 12 Oct – 8 Nov 2026 (28 days, ~9%)
- **Test:** 9 Nov – 6 Dec 2026 (28 days, ~9% — rolling one-day-ahead evaluation)

## Key Discovery: Training Correlations
| Feature | Pearson $r$ |
| :--- | ---: |
| `lag_28` | 0.66 |
| `lag_7` | 0.64 |
| `lag_14` | 0.63 |
| `lag_1` | 0.39 |
| `rolling_mean_7` | 0.22 |
| `rolling_mean_28` | 0.14 |

`lag_28` shows the strongest linear correlation with actual demand, though higher correlation does not guarantee lower prediction error—this will be tested in Notebook 08.

## Verification & Limitations
- **Zero-leakage audit:** Recomputed all 312 model rows using strictly past data (`< t`), matching within `1e-8`; Row 28 `rolling_mean_7` verified as `610,796.86`.
- **Testing:** Original charts and real-data findings were preserved. Both notebook versions produced identical features on the same synthetic dataset, and the first five saved forecast rows were independently verified.
- **Limitation:** Because the full original Parquet dataset was unavailable during review, a complete real-data rerun could not be independently executed.

## Next Steps (Notebook 08)
- Benchmark `lag_28`, `lag_7`, and `lag_14` on out-of-sample prediction error.
- Use one-hot or cyclical encoding for `day_of_week` if fitting linear or distance-based models.
---
## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pyaekhantkyaw/kl-rapid-rail-demand-analysis.git
   cd kl-rapid-rail-demand-analysis
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the acquisition notebook:**
   Open `notebooks/01_data_acquisition.ipynb` in VS Code or Jupyter and run all cells to download the raw datasets and generate `data/raw/acquisition_metadata.json`.
