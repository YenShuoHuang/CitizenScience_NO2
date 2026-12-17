# Spatiotemporal Air Quality Reconstruction: Combining Citizen Science and Regulatory Monitoring Station Data
### A case study in the Brussels-Capital Region

This repository contains the analysis code of the paper submitted to *Environmental Science & Technology*. The code implements a data-driven framework that (i) plans the number and location of passive-sampler citizen science (CS) sites for urban NO₂ campaigns and (ii) turns the campaign-average CS measurements into daily NO₂ concentrations, using the records of regulatory air quality monitoring stations (AQMSs). The framework is applied retrospectively to the [CurieuzenAir](https://curieuzenair.brussels/nl/welkom/) campaign in the Brussels-Capital Region (BCR), Belgium: 2,493 sampling sites, 25 September – 23 October 2021.

---

## Citation

If you use this code, please cite the associated paper:

```bibtex
@article{Huang2026CSNO2,
  title   = {Spatiotemporal Air Quality Reconstruction: Combining Citizen Science and Regulatory Monitoring Station Data},
  author  = {Huang, Yen-Shuo and Ayd{\i}n, Ne{\c{s}}e and Chen, Jia and Llaguno-Munitxa, Maider},
  journal = {Environmental Science \& Technology (under review)},
  year    = {2026}
}
```

---

## Repository structure

```
CitizenScience_NO2/
│
├── 2.1_CitizenScience_subsampling.ipynb              # Spatial planning and spatial reconstruction (paper Sec. 2.1 / 3.1)
├── 2.2.1_CitizenScience_year_data_preparing.ipynb    # Meteorology, Google Trends and NO2–Trends correlations (Sec. 2.2.1 / 2.3)
├── 2.2.2_CitizenScience_prediction_over_time.ipynb   # Daily NO2 with LightGBM/XGBoost, +Trends and pseudo-labels (Sec. 2.2.2 / 3.2.1)
├── 2.2.3_CitizenScience_anchored-records.ipynb       # Transfer of AQMS daily sequences to CS sites (Sec. 2.2.3 / 3.2.2)
├── README.md
└── LICENSE
```

Run the notebooks in this order: `2.1` → `2.2.1` → `2.2.2` → `2.2.3`. Notebook `2.2.3` only needs the raw inputs and can also be run on its own.

---

## Installation

Python ≥ 3.9.

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn statsmodels xgboost lightgbm \
            pyproj netCDF4 rasterio cartopy geopandas adjustText pytrends requests
```

| Package | Purpose |
|---|---|
| `scikit-learn` | k-means, silhouette, OLS, cross-validation, PCA |
| `xgboost`, `lightgbm` | Gradient-boosting regressors |
| `statsmodels`, `scipy` | ARFIMA likelihood (ARMA → MA conversion, optimisation), statistics |
| `pyproj` | WGS84 → Belgian Lambert 72 for the upwind features |
| `netCDF4`, `rasterio` | UrbClim NetCDF → GeoTIFF |
| `cartopy`, `geopandas`, `adjustText` | Maps and figure labels |
| `pytrends` | Google Trends download |
| `requests` | Optional traffic-count download |

The zonal statistics of the meteorological rasters require **QGIS** (run in its Python console).

---

## Data

The input data are **not included** in this repository because of their size and licensing.

| File | Description | Source |
|---|---|---|
| `Data.csv` | CurieuzenAir 2021 sites: ID, NO₂, coordinates and spatial features per buffer (two-row header) | [CurieuzenAir](https://curieuzenair.brussels/nl/welkom/); features derived in this study |
| `no2_hourlyBXL_2020-2022.csv` | Hourly NO₂ at the BCR AQMSs | [IRCELINE](https://www.irceline.be) |
| `AirQualityStations_BXL.csv` | AQMS metadata, coordinates and co-located CS site | [IRCELINE](https://www.irceline.be) |
| `wind_direction_2021.csv` | Hourly wind speed and direction, Uccle (SYNOP 6447) | [RMI open data](https://opendata.meteo.be) |
| `urbclim_brussels_2021_output-002.nc` | Hourly UrbClim meteorology, 100 m | [VITO](https://vito.be/en/applications/urbclim-limit-climate-risks-your-city) |
| `Data_buffer2000.gpkg`, `Data_buffer800.gpkg` | Site buffers for the zonal statistics | Derived in this study |
| `brussels_trends_2021_<GEO_ID>.csv` | Google Trends topic volumes, 2021 | [Google Trends](https://trends.google.com), via notebook `2.2.1` |
| `station_subsets.csv` | CS subsets used as pseudo-labels | Generated in notebook `2.2.2` |
| `Brussels_boundary.gpkg` | BCR boundary for maps | Brussels regional open data |

All paths are set as constants at the top of each notebook (`BASE_DIR`, `PATH_*`, `OUTPUT_DIR`). Edit them before running.

---

## License

This project is licensed under the MIT License. See `LICENSE` for details.
