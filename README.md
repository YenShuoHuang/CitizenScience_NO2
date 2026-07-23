# Bridging the Gap between Air Quality Monitoring Stations and Citizen Science Campaigns with Machine Learning Models
### A Case Study in the Brussels-Capital Region

This repository contains the analysis code associated with the paper submitted to *Sustainable Cities and Society*. It provides a data-driven framework for planning and analyzing urban NO₂ citizen science campaigns, validated on the [CurieuzenAir](https://curieuzenair.brussels/nl/welkom/) dataset from the Brussels-Capital Region (BCR), Belgium (2,493 sampling locations, autumn 2021).

---
## Citation

If you use this code, please cite the associated paper:
```bibtex
@article{CS_no2_2026,
  title   = {Bridging the Gap between Air Quality Monitoring Stations and Citizen Science Campaigns with Machine Learning Models},
  author  = {Huang, Yen-Shuo and Aydın, Neşe and Chen, Jia and Llaguno-Munitxa, Maider},
  journal = {under review},
  year    = {2026}
}
```
---
## Repository Structure

```
CitizenSciecne_NO2/
│
├── 2.1_CitizenScience_subsampling.ipynb        # Section 2.1: Campaign site selection via k-means clustering
├── 2.2.1_CitizenScience_year_data_preparing.ipynb # Section 2.2.1: Meteorological data preparation from VITO UrbClim NetCDF
├── 2.2.1_CitizenScience_year_prediction.ipynb    # Section 2.2.1: Daily NO₂ reconstruction with ML models + Google Trends
├── 2.2.2_CitizenScience_ARFIMA.ipynb             # Section 2.2.2: ARFIMA-based daily NO₂ time series reconstruction
├── README.md
└── LICENSE
```

---

## Notebooks

### `2.1_CitizenScience_subsampling.ipynb` — Campaign Site Selection
Implements the k-means sub-sampling strategy for optimising monitoring site selection **prior to any NO₂ measurement**. The approach uses all spatial features across all buffer sizes (25 m to 2,000 m) to cluster candidate locations, then selects the most representative subset for a given target sample size.

Key steps:
- Load spatial feature matrix with two-row header (item × buffer)
- Auto-discover and group features into four categories: Built environment, Natural environment, Traffic, and Socio-economic
- Proportional allocation and sub-centroid selection across fractions (5% to 100%)
- Four regression models trained per fraction: OLS, Random Forest, XGBoost, LightGBM

**Main inputs:** `Data.csv` (2,493 CurieuzenAir sampling points with spatial features)

---

### `2.2.1_CitizenScience_year_data_preparing.ipynb` — Meteorological Data Preparation
Processes hourly meteorological outputs from the [VITO UrbClim](https://vito.be/en/applications/urbclim-limit-climate-risks-your-city) model (NetCDF format) for Brussels 2021. Extracts and spatially aggregates temperature (T2M), specific humidity (QV2M), and land surface temperature (LST) to monitoring station locations using Lambert 72 coordinates.

Key steps:
- Parse UrbClim NetCDF variables on a 301×301 Lambert 72 grid
- Convert temperature from Kelvin to Celsius
- Project coordinates and perform zonal aggregation per station buffer
- Export monthly hourly CSV files for downstream modelling

**Main inputs:** `urbclim_brussels_2021_output-002.nc` (UrbClim NetCDF)

---

### `2.2.1_CitizenScience_year_prediction.ipynb` — Daily NO₂ Reconstruction with ML
Reconstructs daily NO₂ concentrations across the BCR for the full year 2021 using Air Quality Monitoring Station (AQMS) data augmented with Google Trends search volumes as traffic proxies and a pseudo-label augmentation scheme to incorporate citizen science measurements.

Three modelling scenarios:
- **Baseline:** static LUR spatial features + hourly meteorological data
- **+Trends:** baseline + weekday/weekend label + top 3 principal components of Google Trends (Belgium-scale)
- **+CS:** +Trends model refined iteratively with citizen science pseudo-labels (weight-constrained to 10% of total training weight)
- **+CS_unc:** +Trends model refined iteratively with citizen science pseudo-labels (without weight-constrained)

Models: Random Forest, XGBoost, LightGBM (5-fold CV, hyperparameter optimisation)  
Test sets: held-out stations `41CHA1` and `41REG1`; 85% of CurieuzenAir CS points

**Main inputs:** `no2_hourlyBXL_2020-2022.csv`, `AirPollution_prediction.csv`, VITO zonal CSVs, `brussels_trends_2021_BE.csv`, `station_subsets.csv`

---

### `2.2.2_CitizenScience_ARFIMA.ipynb` — ARFIMA Time Series Reconstruction
Implements the anchor-based ARFIMA reconstruction that propagates daily NO₂ temporal patterns from reference monitoring stations to all citizen science locations using a single campaign-period measurement as a spatial anchor.

Key steps:
- K-means spatial clustering of CS points and AQMS based on all spatial features
- Select reference station per cluster (most valid daily observations)
- Fit ARFIMA(*p*, 0, *q*) to each reference station's daily NO₂ series; estimate long-memory parameter *d* via Geweke–Porter–Hudak log-periodogram regression
- Anchor-based reconstruction: `ŷᵢ(t) = βₖ · yₛ(t) + δᵢ`
- Validation: R², RMSE, rRMSE, Pearson *r* against all AQMS

**Main inputs:** `Data.csv`, `AirQualityStations_BXL.csv`, `no2_hourlyBXL_2020-2022.csv`

---

## Dependencies

```bash
pip install numpy pandas matplotlib scikit-learn xgboost lightgbm statsmodels scipy netCDF4 rasterio cartopy pyproj
```

| Package | Purpose |
|---|---|
| `scikit-learn` | K-means clustering, regression models, cross-validation |
| `xgboost` | XGBoost regressor |
| `lightgbm` | LightGBM regressor |
| `statsmodels` | ARIMA/ARFIMA fitting |
| `netCDF4` | UrbClim meteorological data |
| `rasterio` / `cartopy` | Spatial data handling and visualisation |
| `scipy` | Statistical tests |

---

## Data

The input data are **not included** in this repository due to size and licensing constraints. The following datasets are required:

| File | Description | Source |
|---|---|---|
| `Data.csv` | CurieuzenAir 2021 sampling points with spatial features | [CurieuzenAir ](https://curieuzenair.brussels/nl/welkom/) |
| `no2_hourlyBXL_2020-2022.csv` | Hourly NO₂ at BCR monitoring stations | [IRCELINE](https://www.irceline.be) |
| `AirQualityStations_BXL.csv` | Station metadata and coordinates | [IRCELINE](https://www.irceline.be) |
| `AirPollution_prediction.csv` | LUR spatial features at station locations | Derived in this study |
| `urbclim_brussels_2021_output-002.nc` | Hourly meteorological fields (VITO UrbClim) | [VITO](https://vito.be/en/applications/urbclim-limit-climate-risks-your-city) |
| `brussels_trends_2021_BE.csv` | Google Trends search volumes, Belgium 2021 | [Google Trends](https://trends.google.com) |
| `station_subsets.csv` | Sub-sampled station lists per fraction | Derived in this study |

---



## License

This project is licensed under the MIT License. See `LICENSE` for details.
