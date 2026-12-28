# Australian Fuel Market Intelligence

**A Python-based portfolio project combining large-scale data analysis, applied statistics, machine learning and fuel price forecasting across Western Australia and Queensland.**

This project investigates how retail fuel prices differ across regions, how price cycles and wholesale costs influence market behaviour, and whether historical prices and external indicators improve short-term forecasting. The workflow covers data acquisition, validation, historical reconstruction, feature engineering, exploratory analysis, statistical modelling and chronological forecast evaluation.

| Daily station–fuel records | Regional markets | Historical coverage | Final holdout forecasts |
|---:|---:|---:|---:|
| **24,567,888** | **29** | **2019–Aug 2026** | **24,200** |

> The project analyses recorded and reconstructed prices, not fuel sales transactions. Its forecasts are historical research demonstrations, not live fuel-price advice.

## Highlights

- Integrated **24.57 million daily station–fuel records** from WA and Queensland, including reconstructed Queensland price histories, covering **2,800 days** and **92 months**.
- Identified a **21.09¢/L average weekday price gap** in Perth unleaded petrol between the cheapest and most expensive weekdays, equivalent to approximately **$10.55 per 50-litre refill**.
- Found WA unleaded petrol averaged **1.78¢/L less** than Queensland in the paired state-level comparison. The block-bootstrap confidence interval excluded zero; the corresponding diesel difference was not statistically significant.
- Applied PCA, non-negative matrix factorisation and clustering to characterise **29 regional markets**. Four principal components explained **88.0%** of feature variance; exploratory K-Means identified six market clusters.
- Evaluated **40 locked forecasting configurations** on a chronological holdout period. **7 of 8 validation-selected models** outperformed their reference baselines, with the strongest holdout MAE reduction of **46.65%** for Perth's one-day unleaded petrol forecast.

## Business questions

| Business question | Analytical approach |
|---|---|
| How do retail fuel prices differ between WA and Queensland? | Paired price comparisons, descriptive statistics and block-bootstrap hypothesis testing |
| When is petrol historically cheapest, and do cities share the same price cycle? | Weekday profiles, STL decomposition, autocorrelation and spectral analysis |
| Which regional markets face sustained fuel price premiums? | Regional benchmarking, volatility analysis and consumer savings scenarios |
| How do wholesale prices and economic indicators relate to retail price movements? | Distributed-lag regression, asymmetric transmission analysis and multivariate models |
| Do market structure and station availability help explain regional prices? | Brand concentration indicators and fixed-effects regression |
| Can regional markets be grouped by their pricing characteristics? | PCA, NMF and K-Means clustering |
| Which model best forecasts petrol and diesel prices one or seven days ahead? | Baseline comparison, SARIMA, SARIMAX, Random Forest and XGBoost |
| Do external predictors improve predictions beyond price history? | Feature-group ablation, grouped permutation importance and holdout evaluation |

## Data and analytical scope

| Source | Role in the project |
|---|---|
| WA FuelWatch | Historical daily retail fuel prices |
| Queensland Fuel Price Reporting | Timestamped retail fuel-price events |
| Australian Institute of Petroleum (AIP) | Perth and Brisbane wholesale Terminal Gate Prices |
| FRED | Brent crude oil and AUD/USD exchange rate |
| Open-Meteo / ERA5 | Representative regional historical weather |
| Australian Bureau of Statistics (ASGS) | Regional geographic reference information |

**Analysis period:** 1 January 2019 – 31 August 2026.

**Retail data:** 7,578,120 WA daily price records; 5,688,936 cleaned Queensland price-change events reconstructed into 16,989,768 daily station–fuel records. Queensland's reconstruction uses a maximum 30-day carry-forward rule; approximately 76% of its reconstructed records are carried forward.

**Forecasting scope:** Perth Metro and Brisbane Core, regular unleaded petrol (ULP) and diesel (DSL), at one-day and seven-day horizons. Six comparable fuel categories are used in the broader market analysis.

Full source links, acquisition notes, data limitations and reproduction details are in [the data documentation](data/README.md).

## Analytical workflow

| Stage | Notebook | Main outputs |
|---|---|---|
| Project setup | 01 | Working directory structure and input inventory |
| Data acquisition and validation | 02 | Source inventory and initial coverage checks |
| Historical data reconstruction | 03 | Existing historical series and coverage reconstruction |
| Independent government acquisition | 04 | Official data retrieval and reconciliation |
| Raw data cleaning and transformation | 05 | Schema alignment, date and price validation |
| WA and external data acquisition | 06 | Retail, wholesale, economic and weather data |
| Integration and feature engineering | 07 | Integrated daily data and regional/market features |
| Exploratory data analysis | 08 | Market comparison, cycles, volatility and business insights |
| Advanced statistical analysis | 09 | Hypothesis tests, regression, decomposition, PCA, NMF and clustering |
| Forecasting and predictive modelling | 10 | Model selection, holdout evaluation and historical forward forecasts |

The numbered notebooks document each stage, including intermediate checks, assumptions, visualisations and results.

## Key findings

### 1. Perth and Brisbane exhibit different petrol price cycles

Perth's regular unleaded petrol showed a pronounced weekly pattern, with Tuesday historically the lowest-priced weekday and Wednesday the highest in the analysed period. The average weekday gap was **21.09¢/L**, compared with approximately **0.39¢/L** across fixed weekdays in Brisbane Core. Brisbane exhibited a broader, irregular cycle rather than the same stable weekly pattern.

![Weekly petrol price cycle comparison](reports/eda/figures/05_weekly_fuel_price_cycle.png)

This illustrates why a single weekday-based consumer strategy should not be assumed to work across different markets.

### 2. Regional markets face different price burdens

Fuel price premiums were geographically uneven. In the regional benchmarking analysis, Kimberley recorded premiums of approximately **36.1¢/L for ULP** and **28.8¢/L for diesel** relative to the respective metropolitan benchmark. Queensland Outback showed corresponding premiums of approximately **16.8¢/L** and **13.9¢/L**.

![Regional fuel price premiums](reports/eda/figures/07_regional_price_premiums.png)

The results support region-specific benchmarking rather than relying only on statewide averages.

### 3. The state-level ULP difference was statistically supported

A paired circular-block bootstrap (28-day blocks, 5,000 replications, Holm adjustment) was used to account for temporal dependence and multiple comparisons.

| Fuel | WA minus QLD | 95% bootstrap confidence interval | Adjusted p-value |
|---|---:|---:|---:|
| ULP | −1.78¢/L | −2.47 to −1.09¢/L | 0.0012 |
| Diesel | −0.26¢/L | −0.94 to +0.40¢/L | 0.4497 |

The ULP difference was statistically supported; the diesel difference was not. This is an observational comparison, not evidence that a specific state policy caused the difference.

### 4. Wholesale price transmission differs across markets

Distributed-lag models examined week-level retail–wholesale price transmission. The estimated cumulative retail response to a 10¢/L wholesale change ranged from approximately **8.14 to 9.50¢/L** across the four metropolitan fuel series. Confidence intervals included full transmission.

Same-week asymmetric responses were detected for Perth ULP and Brisbane diesel after multiple-testing adjustment, but cumulative asymmetry at week four was not statistically supported.

Retail–wholesale spreads are price differences, not estimates of retailer profit. Regression results describe associations rather than identified causal effects.

### 5. Regional market segmentation

PCA reduced 12 market characteristics to four components explaining **88.0%** of variance across 29 regions. Three-factor NMF provided a complementary representation with approximately **92.6% reconstruction quality**. K-Means identified six exploratory clusters (silhouette score **0.474**), reflecting patterns in price premiums, dispersion, competition indicators and fuel dynamics.

![Regional market clusters](reports/statistics/figures/26_regional_market_clusters.png)

The segmentation provides a descriptive framework for identifying similar market behaviours, not independently validated market classifications.

## Fuel price forecasting

### Modelling approach

The forecasting workflow compares simple persistence and seasonal baselines with statistical and machine-learning models:

- **SARIMA** — seasonal autoregressive time-series modelling.
- **SARIMAX** — seasonal time-series modelling with economic inputs.
- **Random Forest** and **XGBoost** — residual-correction models using historical retail features and selected external predictors.

Eight forecasting tasks combine two markets, two fuels and two forecast horizons.

Candidate feature sets use up to **32 predictors**: retail history, calendar indicators, wholesale prices, economic indicators and historical weather. Feature availability is aligned to the forecast origin using lagged inputs. The pipeline compares predictor groups through ablation and uses chronological cross-validation for machine-learning hyperparameter tuning.

### Chronological evaluation

| Dataset | Period | Purpose |
|---|---|---|
| Training | 2019–2023 | Model fitting |
| Validation | 2024 | Configuration and model selection |
| Historical holdout | Jan 2025–Aug 2026 | Evaluation of locked configurations |

One model was selected for each task using validation MAE before holdout evaluation. Configurations were then refitted on the available pre-test data. Forty candidate configurations produced 24,200 holdout forecasts; the eight selected models account for 4,840 of those forecasts.

### Final holdout performance

Lower mean absolute error (MAE) is better. Forecast skill is the percentage reduction in MAE relative to the reference baseline selected during validation.

| Market | Fuel | Horizon | Selected model | Baseline MAE (¢/L) | Model MAE (¢/L) | Skill |
|---|---|---:|---|---:|---:|---:|
| Brisbane Core | DSL | 1 day | XGBoost | 0.859 | 0.605 | +29.56% |
| Brisbane Core | DSL | 7 days | SARIMA | 5.382 | 4.231 | +21.39% |
| Brisbane Core | ULP | 1 day | Random Forest | 1.462 | 0.905 | +38.14% |
| Brisbane Core | ULP | 7 days | Random Forest | 9.423 | 6.904 | +26.73% |
| Perth Metro | DSL | 1 day | Random Forest | 0.876 | 0.645 | +26.32% |
| Perth Metro | DSL | 7 days | SARIMAX | 5.149 | 4.108 | +20.20% |
| Perth Metro | ULP | 1 day | Random Forest | 4.168 | 2.224 | +46.65% |
| Perth Metro | ULP | 7 days | Random Forest | 4.198 | 4.656 | −10.92% |

![Final chronological holdout performance](reports/forecasting/figures/17_final_test_performance.png)

**Seven of eight selected models beat their baselines.** Perth's seven-day ULP model did not, demonstrating that greater model complexity does not guarantee better generalisation.

The historical holdout results can be inspected in the [selected model test metrics](reports/forecasting/selected_model_test_metrics.csv) and [final test model comparison](reports/forecasting/final_test_model_comparison.csv).

### Robustness and external predictors

The feature-ablation analysis showed that wholesale and economic predictors sometimes improved validation accuracy, while weather predictors provided less consistent benefits. In 12 of 16 machine-learning model/task combinations, the best feature set used fewer than all 32 predictors.

Monthly holdout diagnostics revealed a marked deterioration during the sharp price changes of March–April 2026, particularly for seven-day forecasts. For example, Perth's seven-day diesel MAE increased from 0.93¢/L in 2025 to 8.81¢/L in January–August 2026.

![Monthly forecasting robustness](reports/forecasting/figures/19_monthly_forecasting_robustness.png)

The project also demonstrates point forecasts and empirical uncertainty ranges from the historical origin of 31 August 2026 for targets on 1 and 7 September 2026. These examples are not forecasts of today's prices, and their future coverage is not guaranteed.

## Technical skills demonstrated

| Area | Methods and tools |
|---|---|
| Programming and analysis | Python, Jupyter Notebook, pandas, NumPy |
| Data wrangling | Multi-source acquisition, data profiling, temporal reconstruction, schema harmonisation, missing-data handling, feature engineering |
| Visualisation | Matplotlib, Seaborn |
| Applied statistics | Bootstrap inference, multiple-testing adjustment, STL, ACF/PACF, spectral analysis, regression, HAC standard errors |
| Machine learning | scikit-learn, PCA, NMF, K-Means, Random Forest, XGBoost |
| Forecasting | SARIMA/SARIMAX, chronological validation, hyperparameter tuning, feature ablation, baseline benchmarking |
| Reproducibility and reporting | CSV/Parquet, validation checks, acquisition logs, model configuration registry and Git/GitHub |

## Repository structure

```text
Australian-Fuel-Market-Intelligence/
├── README.md
├── requirements.txt
├── .gitignore
├── 01_Project_Setup.ipynb
├── notebooks/                 # Notebooks 02–10
├── data/
│   └── README.md              # Data sources and reproduction instructions
├── docs/                      # Acquisition logs and data documentation
└── reports/
    ├── data_quality/          # Selected validation and cleaning reports
    ├── eda/
    │   └── figures/
    ├── statistics/
    │   └── figures/
    └── forecasting/
        └── figures/
```

The repository includes notebooks with selected saved outputs, summary reports and figures for review. Full raw and processed data, intermediate prediction tables and trained model binaries are excluded.

## Running the project

1. Clone or download the repository and open the repository root in Jupyter or Anaconda.
2. Create a dedicated Python environment and install the dependencies in `requirements.txt`.
3. Read [data/README.md](data/README.md), obtain the required data and arrange it in the documented local directory structure.
4. Run the setup notebook followed by Notebooks 02–10 in numerical order, adapting machine-specific paths and supplying manually acquired historical inputs when required.
5. Review the generated reports, figures and model evaluation tables.

A complete fresh-environment rebuild has not been verified. The upstream GitHub reference dataset and its version must also be identified to reproduce the initial stages exactly. The saved notebook outputs and summary reports allow the analysis to be reviewed without downloading the full dataset.

## Limitations and responsible interpretation

- Price comparisons are observation-weighted, not fuel-sales-weighted; coverage and market composition can affect results.
- Queensland daily prices include carry-forward observations. The reconstruction improves analytical continuity but does not create independent observed transactions.
- Statistical associations and regional clusters are exploratory and should not be interpreted as causal relationships or ownership-based market concentration measures.
- Forecast models use historical snapshots of external indicators. Exact publication and revision vintages were not independently verified.
- Earlier exploratory analysis examined the broader historical period. Although final model configurations were selected using validation data and locked before holdout evaluation, the holdout was not completely unseen throughout the overall project.
- Forecast errors increase during structural changes and rapid price movements. Historical forecast skill does not guarantee future performance.
- Third-party data remain subject to source-specific licences and attribution requirements. See [data/README.md](data/README.md) for details.

## About

**Harshitha Narayan** — Data Analytics and Data Science portfolio project.

Built using Python to demonstrate a complete, documented analytical workflow, from messy real-world data acquisition and cleaning to business insights, statistical analysis and predictive modelling.
