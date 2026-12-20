# Data sources and verification

[Project overview](README.md) · [Acquisition](notebooks/01_data_acquisition.ipynb) · [Validation](notebooks/02_data_validation.ipynb) · [Integration audit](reports/integration_audit.csv)

The analysis covers **1 January to 6 December 2026**, inclusive. Daily ridership records supply the journey counts. A separate static transit feed supplies station names, identifiers and coordinates. Each station ID has a single lookup entry so that joining the coordinates preserves every journey count.

| Source | Provider | Role in this project | Original download |
|---|---|---|---|
| [Daily Origin-Destination Ridership · Rapid Rail (KV)](https://data.gov.my/data-catalogue/ridership_od_rapidrail_daily) | Prasarana Malaysia and the Ministry of Transport, via data.gov.my | Daily counts for directed station pairs and published totals | [2026 Parquet file](https://storage.data.gov.my/transportation/rail/rapidrail_2026_daily.parquet) |
| [Prasarana GTFS Static](https://developer.data.gov.my/realtime-api/gtfs-static) | Prasarana via Malaysia’s Open API | Station lookup for the Klang Valley rail network | [Rapid Rail KL ZIP](https://api.data.gov.my/gtfs-static/prasarana?category=rapid-rail-kl) |

## Which snapshot produced these results?

[Notebook 01](notebooks/01_data_acquisition.ipynb) recorded both files in the local `data/raw/acquisition_metadata.json` log. It records verification at **7 December 2026, 18:44:30 MYT** (`2026-12-07T10:44:30.301248+00:00`). The last day of ridership in the analysis was 6 December.

| Local file under `data/raw/` | Bytes | Contents |
|---|---:|---|
| `rapidrail_2026_daily.parquet` | 5,810,253 | 5,900,700 rows and 4 columns |
| `gtfs_rapidrail.zip` | 80,964 | 8 GTFS tables and 8 macOS metadata entries |

<details>
<summary>Recorded SHA-256 checksums and verification commands</summary>

The first checksum covers the original Parquet file. The second covers the complete ZIP, including its metadata entries.

```text
6859381820b810ae5dcdb8f8261635a392fb0fcbe8e97957e1e53df7bfa68680  rapidrail_2026_daily.parquet
07dc2483d9164a52e0e162ef1ba9aae44078a07faba161e2d3d6e48d39d015f1  gtfs_rapidrail.zip
```

From the repository root on macOS, run the following command and compare each result with the corresponding line above.

```bash
shasum -a 256 data/raw/rapidrail_2026_daily.parquet data/raw/gtfs_rapidrail.zip
```

A different checksum means the file bytes differ. For a ZIP, even a change to archive metadata can alter the checksum. Inspect the contents, dates and row counts before comparing results.

</details>

## Daily ridership

The source aggregates anonymous tap-in and tap-out records. A detailed row gives the count for one date, one origin and one destination. The same person can make several journeys in a day, and a row can represent zero, one or many journeys.

| Field | Meaning | Project treatment |
|---|---|---|
| `date` | Calendar day | Check that all 340 dates are present and keep them in order. |
| `origin` | Starting station label | Split the code and name. An `A0` origin denotes arrivals from all origins. |
| `destination` | Ending station label | Split the code and name. An `A0` destination denotes departures to all destinations. |
| `ridership` | Number of journeys | Validate non-negative whole counts. Sum only detailed records to produce daily `journeys`. |

### How the totals reconcile

A trip from KLCC to Ampang Park contributes to the detailed pair count, the total leaving KLCC and the total arriving at Ampang Park. Summing all three views would count that trip three times.

[Notebook 03](notebooks/03_data_cleaning.ipynb) separates `A0: All Stations` rows and checks each summary against the corresponding detailed records. An outer join exposes groups missing from either side. All 102,000 comparisons agreed.

| Check | Result |
|---|---:|
| Raw records | 5,900,700 |
| Published summary rows kept for reconciliation | 102,000 |
| Quarantined records | 0 |
| Detailed origin–destination records | **5,798,700** |
| Sum of detailed journey counts | **206,840,877** |

The cleaning process retained zero counts, same-station records and all 35 days flagged for unusual demand. A flag by itself does not establish a recording error. The corridor analysis considers travel between different stations separately.

[Quality report](reports/data_quality_report.csv) · [Cleaning audit](reports/cleaning_audit.csv) · [Aggregate reconciliation](reports/aggregate_reconciliation.csv)

## Station geography

The General Transit Feed Specification (GTFS) describes scheduled services and locations. This project uses `stops.txt` for station matching and coordinates. The static feed gives a snapshot of the network. It cannot establish which train a passenger boarded, their route through an interchange or whether a service ran on time.

| Archive table | What it describes |
|---|---|
| `stops.txt` | Station identifiers, names and coordinates used in this analysis |
| `agency.txt`, `routes.txt` | Operators and routes |
| `trips.txt`, `stop_times.txt` | Scheduled trips, stop sequences and times |
| `calendar.txt`, `frequencies.txt` | Service calendars and scheduled headways |
| `shapes.txt` | Route geometries supplied with the feed |

The `__MACOSX/._*` entries are archive metadata. They are excluded from the table count.

### How the stations were matched

The snapshot contains **187 stop records**. The ridership file contains **166 distinct station IDs** after removing summary labels. These counts describe different populations.

- `stop_id` and `stop_name` identify candidate station matches. For example, the ridership code `AG01` corresponds to `AG1` after leading-zero normalisation.
- `stop_lat` and `stop_lon` provide the coordinates used for the maps and straight-line distances. The feed also includes `category`, `route_id`, `geometry`, `isOKU`, `status` and `search`.
- [Notebook 04](notebooks/04_data_integration.ipynb) resolves naming and ID differences, checks manual matches and creates a unique lookup for each ridership ID. Each endpoint joins to that lookup separately. All 166 IDs matched, with the detailed row count and total journeys unchanged.
- [Notebook 06](notebooks/06_geospatial_analysis.ipynb) finds 166 distinct coordinate pairs among those matched IDs. Only 134 locations had complete endpoint coverage for the weekday and weekend comparison. Distances measure geographic separation, which can be shorter than the route travelled by rail.

[Station matching audit](reports/station_mapping_audit.csv) · [Location lookup](reports/tables/station_location_lookup.csv) · [Spatial findings](reports/geospatial_findings.md)

## Reproducing the snapshot

**To repeat the forecast**, use the committed [daily features CSV](data/processed/daily_features.csv) and run Notebooks 08 and 09 in order. [Notebook 07](notebooks/07_feature_engineering.ipynb) uses the first 28 days as history, leaving 312 forecast dates. Only weekday and past demand enter the model. The GTFS features support the geographic analysis.

**To rebuild from raw files**, follow the [run instructions](README.md#running-the-project). Git ignores `data/raw/` and `data/interim/`. The direct URLs can return newer files. Keep a separate copy of the original downloads and verification log before refreshing. A later snapshot can change the time span, station mapping or totals and require new split dates and verification checks.

The [model metadata](models/model_metadata.json) identifies the training inputs. The [evaluation manifest](reports/evaluation_manifest.json) records the files used for the final comparison. These records cover different stages of the workflow.

## Attribution and reuse

The [ridership catalogue](https://data.gov.my/data-catalogue/ridership_od_rapidrail_daily) and the [GTFS Static documentation](https://developer.data.gov.my/realtime-api/gtfs-static) specify [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Credit Prasarana Malaysia, the Ministry of Transport and data.gov.my when reusing the source data, and identify any changes.

I separated summary records, standardised station labels, linked locations, aggregated counts and derived forecasting features for this project. The interactive maps use [Leaflet](https://leafletjs.com/) and map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).

**Author:** [Pyae Khant Kyaw](https://www.linkedin.com/in/pyae-khant-kyaw-591726390/)

----