# Lagos vs. Seoul PM2.5 Exploratory Data Analysis & Audit

An audited comparison of urban PM2.5 exposure in **Lagos, Nigeria** and **Seoul, South Korea** benchmarked against the **WHO 2021 24-hour guideline (15 µg/m³)**. Beyond plotting air quality trends, this project documents why **data provenance, modality mismatches, and calendar-day coverage checks** must precede any cross-city conclusion.

## Key Findings

### WHO 24-Hour PM2.5 Guideline Summary (> 15 µg/m³)

| Window | City | Valid Days | Mean (µg/m³) | Median (µg/m³) | P90 (µg/m³) | Exceed Days | Exceedance (%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `full_series` | Lagos | 1,295 | 25.93 | 19.55 | 41.10 | 1,006 | 77.7% |
| `full_series` | Seoul | 256 | 23.52 | 22.79 | 37.91 | 191 | 74.6% |
| `2022-08-04_to_2023-12-27` | Lagos | 511 | 26.64 | 21.86 | 48.35 | 441 | 86.3% |
| `2022-08-04_to_2023-12-27` | Seoul | 27 | 25.37 | 22.76 | 41.70 | 22 | 81.5% |

* **High exceedance in both series:** Both datasets exceed 15 µg/m³ on more than **74%** of audited days in both windows.
* **Distinct seasonal regimes:** Lagos shows sharp dry-season spikes (December–February, peaking around **~175 µg/m³** in early 2024 and **~110 µg/m³** in early 2025) and lower, tightly clustered readings from June–September. Seoul's sampled days trend higher in cooler months (January–March, November–December) and lowest in August–September.
* **Row count ≠ coverage:** Despite containing **128,707 rows**, Seoul's extract spans only **256 unique calendar days** from 2018 to 2023 (127 in 2018, 62 in 2019, 14 in 2020, 21 in 2021, 15 in 2022, and 17 in 2023)—with just **27 days** inside the overlap window.

## Visualizations

### 1. Daily Citywide PM2.5 (7-Day Rolling Mean)
![Daily Citywide PM2.5 Time Series](figures/01_daily_pm25_timeseries.png)

### 2. Monthly PM2.5 Seasonality
![Monthly PM2.5 Seasonality](figures/02_monthly_seasonality.png)

### 3. Share of Days Exceeding WHO 24-Hour Guideline (> 15 µg/m³)
![WHO Exceedance Share](figures/03_who_exceedance_share.png)

## Data Provenance & Limitations
- **Lagos (`air_quality_historical.csv`):** Open-Meteo `cams_global` reanalysis daily series (`2022-08-01` to `2026-02-18`; 1,298 rows, 1,295 valid `pm2_5` days, 3 missing). Attributed to Nitiraj Kulkarni. *(Note: the accompanying `data_dictionary.csv` contains a minor encoding artifact displaying `Âµg/mÂ³` for `µg/m³`.)*
- **Seoul (`final_data.csv`):** 25-station hourly monitoring extract (`2018-01-01` to `2023-12-27`; 128,707 rows across 256 unique calendar days, 0 missing `PM25` values). Aggregated to a daily citywide mean prior to comparison.
- **Coverage caveat:** Because Seoul has severe day-level sparsity (only **27 days** in the `2022-08-04` to `2023-12-27` overlap window vs. **511 days** for Lagos), exceedance percentages for Seoul reflect sampled days rather than continuous annual exposure.

## Repository Structure

```text
lagos-seoul-pm25-eda/
├── data/
│   ├── raw/                  # Ignored in Git (local source CSVs & metadata)
│   └── processed/
│       └── daily_pm25_summary.csv
├── figures/
│   ├── 01_daily_pm25_timeseries.png
│   ├── 02_monthly_seasonality.png
│   └── 03_who_exceedance_share.png
├── notebooks/
│   └── 01_eda_audit.ipynb
├── .gitignore
└── README.md
```

## How to Reproduce

1. Clone this repository and place the raw Lagos and Seoul datasets under `data/raw/lagos/` and `data/raw/seoul/` respectively.
2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn ipykernel
```


3. Open and run `notebooks/01_eda_audit.ipynb` from top to bottom to regenerate `data/processed/daily_pm25_summary.csv` and all three charts in `figures/`.

Once you save `README.md`, you can commit everything cleanly with:
git add .gitignore README.md notebooks/01_eda_audit.ipynb figures/
git commit -m "Complete README, audit notebook, and verified figures"