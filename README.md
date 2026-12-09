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

- [x] **Phase 0: Project Setup (`00_project_setup.ipynb`)** – Defined objectives, research questions, and virtual environment dependencies.
- [x] **Phase 1: Data Acquisition (`01_data_acquisition.ipynb`)** – Built an atomic, stream-based ingestion pipeline to fetch `rapidrail_2026_daily.parquet` (5,900,700 rows) and Prasarana GTFS Static data, verified archive integrity, inspected Parquet/GTFS schemas without memory overhead, and logged SHA-256 checksums to `acquisition_metadata.json`.
- [x] **Phase 2: Data Validation & Cleaning (`02_data_cleaning.ipynb`)** – Filter aggregate `A0: All Stations` summary rows, parse composite `<ID>: <Station Name>` strings, standardize station identifiers across OD and GTFS tables, and export clean Parquet tables.
- [ ] **Phase 3: Exploratory & Geospatial Analysis (`03_eda_geospatial.ipynb`)** – Analyze temporal demand patterns, top OD corridors, and interactive station/route maps with `GeoPandas` and `Folium`.
- [ ] **Phase 4: Ridership Forecasting (`04_ridership_forecasting.ipynb`)** – Engineer temporal/lag features and evaluate baseline regression models using `scikit-learn`.
- [ ] **Phase 5: Power BI Dashboard** – Build an interactive executive dashboard for station and corridor demand exploration.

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
