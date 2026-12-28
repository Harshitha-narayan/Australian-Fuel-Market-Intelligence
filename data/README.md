# Data sources and reproducibility

This directory documents the data supporting the **Australian Fuel Market Intelligence** project, a Python-based analysis of retail fuel markets in Western Australia (WA) and Queensland (QLD).

Raw datasets, full processed datasets and generated model artefacts are not included in this repository. They are retained in the local working project and can be reconstructed from the source data and notebooks, subject to source availability, access conditions and any manually acquired inputs.

## Analytical coverage

| Item | Project coverage |
|---|---|
| Analysis period | 1 January 2019 – 31 August 2026 |
| Calendar coverage | 2,800 days (92 months) |
| Regional markets | 29 (10 WA and 19 QLD) |
| WA retail observations | 7,578,120 daily price records |
| QLD cleaned input | 5,688,936 price-change events |
| QLD reconstructed output | 16,989,768 daily station–fuel records |
| Integrated analytical dataset | 24,567,888 daily station–fuel records |
| Comparable fuel codes | ULP, DSL, P95, P98, LPG, E85 |
| Forecasting markets | Perth Metro and Brisbane Core |
| Forecasting targets | Regular unleaded petrol (ULP) and diesel (DSL), 1-day and 7-day horizons |

The integrated count includes reconstructed Queensland observations, not 24.57 million independently observed price changes or sales transactions. Detailed coverage varies by fuel type, station and region.

## Data sources

### 1. Western Australia — retail fuel prices

**Publisher:** WA Government, FuelWatch

- [WA Open Data catalogue — FuelWatch historic fuel prices](https://catalogue.data.wa.gov.au/dataset/fuelwatch-historic-fuel-prices)
- [FuelWatch historical retail reports](https://www.fuelwatch.wa.gov.au/retail/historic)
- [Example monthly CSV: February 2024](https://warsydprdstafuelwatch.blob.core.windows.net/historical-reports/FuelWatchRetail-02-2024.csv)
- File naming convention: `FuelWatchRetail-MM-YYYY.csv`.
- The acquisition log covers all 92 monthly files from January 2019 through August 2026: 87 downloaded and 5 already present at the time of the recorded acquisition.
- Monthly coverage, schemas, dates, price validity, record counts and file hashes were checked.
- Source licence recorded in the project inventory: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Supporting documentation:** [WA acquisition log](../reports/data_quality/wa_acquisition_log.csv) and [final cleaning summary](../reports/data_quality/wa_final_cleaning_summary.csv).

### 2. Queensland — retail fuel prices

**Publisher:** Queensland Government, Fuel Price Reporting

- [2019–2022 historical dataset](https://www.data.qld.gov.au/dataset/fuel-price-reporting-2019-2022)
- [2023 dataset](https://www.data.qld.gov.au/dataset/387c5ba9-2340-44f4-972f-77f157a6ba52)
- [2024 dataset](https://www.data.qld.gov.au/dataset/c59ba00b-8d2b-4a61-896c-889e0b926d22)
- [2025 dataset](https://www.data.qld.gov.au/dataset/7c07fdce-a5f0-4de0-8213-b8a31575a26d)
- [2026 dataset](https://www.data.qld.gov.au/dataset/fuel-price-reporting-2026)
- [CKAN API endpoint](https://www.data.qld.gov.au/api/3/action/package_show)
- The source data are timestamped fuel-price reporting events rather than a complete daily panel for every station.
- Monthly files were identified using government catalogue metadata, supplemented by historical acquisition and recovery of missing 2023 records. The 35-entry complete acquisition log documents January–March 2023 and January 2024–August 2026; the remaining historical acquisitions and recovery stages are documented separately in the notebooks.
- Cleaning includes timestamp conversion, schema harmonisation, duplicate/conflicting event handling and invalid-price checks. Daily station–fuel prices are reconstructed from available events using a maximum 30-day carry-forward rule.
- Source licence recorded in the project inventory and historical acquisition notebook: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

**Supporting documentation:** [Acquisition log](../docs/qld_complete_acquisition_log.csv), [2023 recovery log](../docs/qld_2023_recovery_log.csv), [data dictionary](../docs/qld_fuel_data_dictionary.txt) and [final consolidation summary](../reports/data_quality/qld_final_consolidation_summary.csv).

### 3. Wholesale fuel prices — Terminal Gate Prices (TGP)

**Publisher:** Australian Institute of Petroleum (AIP); historical data prepared by ORIMA Research for AIP.

- [Historical ULP and diesel TGP data](https://aip.com.au/resources/historical-ulp-and-diesel-tgp-data/)
- Workbook identified in the acquisition notebook: [AIP_TGP_Data_11-Dec-2026.xlsx](https://aip.com.au/wp-content/uploads/2026/12/AIP_TGP_Data_11-Dec-2026.xlsx).
- Daily Perth and Brisbane unleaded petrol and diesel TGP series, measured in cents per litre and inclusive of GST.
- Original workbook notes indicate that prices are generally collected on weekday mornings.
- Used for retail–wholesale comparisons, distributed-lag transmission analyses and external forecasting features.
- Retail–wholesale spreads are descriptive price differences and must not be interpreted as retailer profit.
- AIP's source notes specify copyright and legal-disclaimer conditions. No permission to redistribute the original workbook is asserted by this project.

**Supporting documentation:** [Wholesale acquisition log](../docs/aip_wholesale_acquisition_log.csv) and [source notes](../docs/aip_wholesale_source_notes.csv).

### 4. Economic indicators

**Distributor:** Federal Reserve Bank of St. Louis, FRED.

| Series | Description | Recorded source |
|---|---|---|
| DCOILBRENTEU | Brent crude oil price, US dollars per barrel | [CSV download](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DCOILBRENTEU&cosd=2019-01-01&coed=2026-08-31) |
| DEXUSAL | US dollars per Australian dollar (AUD/USD) | [CSV download](https://fred.stlouisfed.org/graph/fredgraph.csv?id=DEXUSAL&cosd=2019-01-01&coed=2026-08-31) |

Brent crude oil in AUD is derived by dividing USD-per-barrel prices by the USD-per-AUD exchange rate. The economic series are aligned with the daily analysis calendar; limited forward filling and lagged features are used in the analysis. FRED series-specific source and reuse terms apply.

**Supporting documentation:** [Economic acquisition log](../docs/economic_acquisition_log.csv) and [economic data profile](../reports/data_quality/economic_data_profile.csv).

### 5. Historical weather

**Provider:** Open-Meteo Historical Weather API; ERA5 reanalysis.

- [Historical API endpoint](https://archive-api.open-meteo.com/v1/archive)
- The acquisition log records successful requests for one representative location in each of the 29 regional markets, each with 2,800 daily records.
- Requested variables: daily maximum, minimum and mean temperature; total precipitation; maximum 10-metre wind speed and maximum wind gusts.
- Regional requests specify local state time zones, ERA5, degrees Celsius, millimetres and kilometres per hour.
- Representative gridded reanalysis estimates describe regional conditions, not direct observations at every fuel station.
- Exact request URLs, coordinates, file hashes and acquisition timestamps are recorded in the acquisition log. Check Open-Meteo and underlying dataset attribution and reuse terms before redistribution.

**Supporting documentation:** [Regional weather acquisition log](../docs/regional_weather_acquisition_log.csv) and [regional location mapping](../docs/regional_weather_location_mapping.csv).

### 6. Regional geography and pre-existing reference data

- [Australian Bureau of Statistics — ASGS Edition 3 (2021)](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs-edition-3), Statistical Area Level 4 (SA4).
- The early notebooks inspect existing GitHub-derived regional fuel-price data and supporting metadata for historical reconstruction and independent validation. The source inventory identifies the underlying WA Government, Queensland Government and ABS sources.
- The exact upstream GitHub repository URL and version/commit are not captured in the supplied source inventory. Record them before claiming complete reproducibility of that initial reference-data stage.
- The reference metadata were not a substitute for independent government data acquisition.

**Supporting documentation:** [Source inventory](../reports/data_quality/source_inventory.csv), [historical reconciliation report](../reports/data_quality/historical_reconciliation_report.csv) and [independent validation report](../reports/data_quality/independent_validation_report.csv).

## Local data layout

The following directories belong in the local working project. They are deliberately excluded from the public repository.

```text
data/
├── source_github/     # Existing reference data, metadata and regional series
├── existing/          # Pre-existing input datasets
├── raw/               # Original acquired source files
│   ├── wa/
│   ├── qld/
│   ├── economic/
│   └── weather/
├── quarantine/        # Source records/files isolated during validation
└── processed/         # Cleaned, reconstructed and integrated datasets
    └── integrated/
        └── retail_daily/
            └── retail_daily_YYYY-MM.parquet
```

The notebooks contain the detailed paths for additional source files and generated outputs. Do not rename or replace the original local folders without updating the corresponding notebook paths.

## Reproduction workflow

1. Clone or download the repository; create the Python environment using the project dependency list.
2. Run the root project setup notebook to initialise the directory structure.
3. Obtain the original GitHub-derived reference files separately if reproducing the initial acquisition and reconstruction stages.
4. Follow Notebooks 02–06 to inventory sources, validate reference data, acquire official datasets, resolve historical coverage gaps, clean the raw inputs and obtain external predictors.
5. Preserve the downloaded monthly files and consult acquisition logs for exact URLs, filenames and SHA-256 values where recorded. Some historical or manually obtained inputs may need to be retrieved separately.
6. Run Notebook 07 to integrate the datasets and generate market-level features and monthly Parquet partitions.
7. Run Notebooks 08–10 for exploratory analysis, statistical analysis, and forecasting respectively. Generated datasets, predictions and model artefacts are kept locally.
8. Review the notebooks for machine-specific paths and required input files before rerunning in a new environment. The early notebooks are part of the documented workflow, not a verified one-click build.

## Analytical and forecasting limitations

- Regional and state-level prices are observation-weighted rather than fuel-sales-weighted.
- Queensland's reconstructed daily series depend on the latest available station–fuel price events and the specified carry-forward limit. They do not represent observed daily transactions.
- The data were acquired historically, with logged retrieval dates and file hashes retained where available. Source content may change after acquisition.
- External economic, wholesale and weather series are historical data snapshots. Their exact real-time publication or revision vintages have not been independently verified.
- The forecasting evaluation uses a chronological split (2019–2023 training, 2024 validation, January 2025–August 2026 holdout). Earlier exploratory statistical analysis covered the broader historical period, so the holdout should not be described as completely unseen throughout the entire project.
- Forward forecast examples use an origin of 31 August 2026 and are historical demonstrations, not current fuel-price recommendations. Estimated uncertainty ranges are empirical, not guaranteed coverage intervals.

## Attribution and redistribution

The project uses third-party source data for educational and analytical purposes. Source ownership and licences remain with the relevant providers. CC BY 4.0 licence information above reflects the supplied project inventory; other source-specific conditions must be checked separately. The repository's own code licence, if added, does not relicense third-party data.

The source and acquisition logs support traceability. Public copies should retain source URLs, filenames and hashes while omitting private local system paths or credentials.
