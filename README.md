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
├── DATA_SOURCES.md                 # Detailed documentation of data schemas and endpoints
├── README.md                       # Project documentation
└── requirements.txt                # Python dependencies
```

---

## Project Progress & Roadmap

- [x] **Phase 1: Foundation & Acquisition (`00_project_setup.ipynb`, `01_data_acquisition.ipynb`)** – Defined project objectives, research questions, and environment dependencies; built an atomic, stream-based ingestion pipeline to fetch `rapidrail_2026_daily.parquet` (5,900,700 rows) and Prasarana GTFS Static data, verified archive integrity, and logged SHA-256 checksums to `acquisition_metadata.json`.
- [x] **Phase 2: Data Quality & Preparation (`02_data_validation.ipynb`, `03_data_cleaning.ipynb`)** – Audited schema integrity across 340 days (`2026-01-01` to `2026-12-06`), separated `102,000` `A0: All Stations` summary rollups (`0` discrepancies) into `ridership_aggregates.parquet`, retained `5,798,700` clean OD records (`206,840,877` passengers) with behavioral flags (`is_same_station`, `is_zero_demand`, `is_shared_coordinate`), and exported interim Parquet datasets and audit scorecards.
- [x] **Phase 3: Data Integration (`04_data_integration.ipynb`)** – Resolved station ID and naming discrepancies (`58.43%` $\rightarrow$ `100.00%` across all `166` station IDs) via regex normalization and verified overrides, constructed a `1:1` master station lookup (`station_mapping.parquet`), and enriched both origin and destination endpoints (`ridership_integrated.parquet`) with `100%` row and passenger preservation.
- [ ] **Phase 4: Data Analysis (`05`–`06` Notebooks)** – Conduct exploratory data analysis (EDA) on temporal demand trends, top OD corridors, and interactive geospatial mapping with `GeoPandas` and `Folium`.
- [ ] **Phase 5: Data Science (`07`–`09` Notebooks)** – Engineer temporal, holiday, and lag features; train, tune, and evaluate station- and network-level ridership forecasting models using `scikit-learn`.
- [ ] **Phase 6: Business Intelligence (`powerbi/`)** – Build an interactive Power BI executive dashboard for station, line, and corridor demand exploration.
- [ ] **Phase 7: Communication (`reports/` & `README.md`)** – Consolidate final analytical findings, model evaluation summaries, and executive documentation.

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

> **Impact:** Identified and resolved a **300% (3x) inflation** in raw daily passenger totals across a 5.9M-record transit dataset by isolating `102,000` embedded aggregate summary rows (`A0: All Stations`) and reconciling them against station-level records with **zero discrepancies**.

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
