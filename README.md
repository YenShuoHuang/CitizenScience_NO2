# Spatiotemporal Air Quality Reconstruction: Combining Citizen Science and Regulatory Monitoring Station Data
### A case study in the Brussels-Capital Region

This repository contains the analysis code of the paper submitted to *Environmental Science & Technology*. The code implements a data-driven framework that (i) plans the number and location of passive-sampler citizen science (CS) sites for urban NO₂ campaigns and (ii) turns the campaign-average CS measurements into daily NO₂ concentrations, using the records of regulatory air quality monitoring stations (AQMSs). The framework is applied retrospectively to the [CurieuzenAir](https://curieuzenair.brussels/nl/welkom/) campaign in the Brussels-Capital Region (BCR), Belgium: 2,493 sampling sites, 25 September – 23 October 2021.

---

## Citation

If you use this code, please cite the associated paper:

```bibtex
@article{Huang2026CSNO2,
  title   = {Spatiotemporal Air Quality Reconstruction: Combining Citizen Science and Regulatory Monitoring Station Data},
  author  = {Huang, Yen-Shuo and Ayd{\i}n, Ne{\c{s}}e and Chen, Jia and Bou-Zeid, Elie and Llaguno-Munitxa, Maider},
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

## Notebooks

### `2.1_CitizenScience_subsampling.ipynb` — spatial planning and spatial reconstruction

Selects CS sites **before any NO₂ measurement** and estimates how many sites are needed.

1. **Data and period-average wind.** Loads `Data.csv` (two-row header: buffer × item) and adds upwind traffic-emission features `UPW_<item>_<buffer>` for Tnox, Tno2, Tpm10, Tpm25 and Tbc at every buffer. Neighbouring CS sites within 1,000 m are grouped into eight 45° sectors, weighted by exp(−d/300 m) and by the share of campaign hours with wind from each sector (RMI SYNOP, Uccle). `USE_WIND = False` reproduces the analysis without these features.
2. **Site selection (NO₂-blind).** k-means (k = 2, chosen by silhouette; `RUN_K_SELECTION = True` repeats the scan) on all standardised features at all buffers. Each keep fraction (2 % to 100 %) is allocated proportionally across the clusters. Within each cluster, a second k-means selects the site closest to each sub-centroid.
3. **Feature optimisation.** Per feature, the buffer with the highest R² against NO₂ is kept, and ln(x) or ln(x+1) is applied where it raises R². Features with R² < 0.1 are excluded.
4. **Sample size.** Five-fold CV of OLS, XGBoost and LightGBM (randomised hyperparameter search) on every subset. The minimum sample size is the smallest n from which R² stays within ±0.05 of the full-dataset R². The full-dataset 95 % CI criterion is also reported.
5. **Reproducibility of the feature specification.** Compares the best buffer and residual diagnostics between the full dataset and the 20 % and 50 % subsets.

**Outputs:** `station_subsets_spatial.csv`, `regression_results_all.csv`, `regression_results_best.csv`, `heatmap_R2.png`, `sampling_results.csv`, `table_A1_hyperparameters.csv`, `fig2_sampling_ci_bands.png`, `fig3_r2_difference.png`, `repro_buffer_agreement_<pct>pct.csv`, `repro_r2_scatter_<pct>pct.svg` and `repro_residuals_<item>_<pct>pct.png`. These correspond to Figures 2–3, Table S2, Table S3 and Figure S2 of the paper.

---

### `2.2.1_CitizenScience_year_data_preparing.ipynb` — input preparation

1. **Meteorology (VITO UrbClim).** Reads the hourly UrbClim NetCDF for Brussels 2021 (301 × 301 grid, 100 m, Belgian Lambert 72, EPSG:31370). It converts T2M and LST from K to °C and writes monthly or hourly GeoTIFFs of T2M, LST and QV2M. Zonal means around each site are computed in the **QGIS Python console** (T2M and LST: 2,000 m buffers; QV2M: 800 m buffers). The resulting zonal CSVs are read by notebook `2.2.2`.
2. **Google Trends.** Downloads daily search volumes for 2021 with `pytrends` for the topics in Table S1 (identified by their Google MIDs). It covers four scales (`GEO_ID` = `BE`, `BE-BRU`, `BE-VLG`, `BE-WAL`), joins the two half-year requests by linear rescaling over their overlap, and z-scores each topic. Output: `brussels_trends_2021_<GEO_ID>.csv`. Requests are throttled (`SLEEP_BASE`) to avoid HTTP 429 errors.
3. **NO₂–Google Trends correlations.** Pearson correlations between daily AQMS NO₂ and each topic at each scale (Figure S3), and PCA of NO₂ and Trends.
4. **Exploratory plots.** Hourly, weekday/weekend and rush-hour NO₂ profiles.
5. *(Optional, experimental)* A downloader for 2021 Brussels Mobility traffic counts through the undocumented `request=history` endpoint. It is not used in the paper. Run it in `test` mode first.

---

### `2.2.2_CitizenScience_prediction_over_time.ipynb` — daily NO₂ reconstruction with machine learning

Reconstructs daily NO₂ for 2021 with LightGBM and XGBoost trained on the AQMS records.

- **Daily NO₂:** daily means from hourly data. A day counts only if at least 22 of its 24 hours are valid. AQMSs with ≥ 10 % missing days (`41CHA1`, `41REG1`) are held out as test stations.
- **Scenarios:**
  - **Baseline**: optimised static features, daily meteorology (T2M, QV2M, LST), daily wind features (speed, sine/cosine of the vector-average direction, steadiness) and daily upwind traffic emissions (`USE_WIND_FEATURES`; cached in `wind_features_daily_cache.csv`).
  - **+Trends**: Baseline + weekday/weekend label + top `PC_NUMBER = 3` principal components of the Google Trends topics (Belgium scale).
  - **+CS**: +Trends refined over 5 iterations with weight-constrained pseudo-labels from n CS sites (Cell 10c). The combined weight of all pseudo-labels is fixed at a fraction `ALPHA_CS` (ω in the paper) of the AQMS weight.
  - **+CS, unconstrained**: as +CS, but each pseudo-label row has weight 1.0 (Cell 10d).
- **CS subsets** (`station_subsets.csv`): generated in the notebook with the same k-means sub-clustering, for n = 5–500 sites. Sites co-located with the test AQMSs are removed.
- **Validation:** leave-one-station-out (LOSO) over the 10 training AQMSs, plus evaluation at the two test stations. Metrics: R², RMSE, rRMSE.

**Settings used in the paper:** `ALPHA_CS = 0.1` (main results) and `ALPHA_CS = 0.2` (sensitivity), plus Cell 10d for the unconstrained scheme. Output file names carry the suffix `_02` for ω = 0.2; change the suffix when you change ω.

**Outputs:** `no2_model_summary_daily_<suffix>.csv`, `no2_loso_val_per_station_<label>_<suffix>.csv`, `no2_feature_importance_<label>_<suffix>.csv`, `no2_baseline_vs_trends_daily_<suffix>.png`, the per-station feature-importance figures (`no2_fi_best_*.png`) and CS subset maps (`cs_subset_map_n<n>.png`). These correspond to Tables 2–5, Figure 4, Tables S4–S7 and Figure S4 of the paper.

---

### `2.2.3_CitizenScience_anchored-records.ipynb` — transfer of AQMS daily sequences

Tests whether the daily sequences recorded at AQMSs can be transferred to a site that has only a campaign-average CS measurement. No model is trained.

- **Clusters:** k-means on the standardised spatial features. k is the value with the highest silhouette among those with ≥ 2 training AQMSs per cluster (k = 2).
- **Reference sets:** *city composite* (all other training AQMSs) and *cluster composite* (the other training AQMSs of the site's cluster).
- **Transfer schemes:**
  1. *Anchored-records* — reference sequences (gaps linearly interpolated) are standardised, averaged and re-standardised. The resulting pattern is scaled by the mean SD of the reference AQMSs and anchored to the CS measurement over the campaign.
  2. *Anchored-ARFIMA* — as 1, with each reference sequence replaced by its ARFIMA-modelled sequence. Exact Gaussian maximum likelihood handles missing days without interpolation. p, q ∈ {0, 1, 2} are selected by AIC, and the modelled value on day *t* uses all other observed days (`ARFIMA_KIND = "two-sided"`).
  3. *Simple-average* — mean of the recorded reference concentrations on each day, without anchoring.
- **Validation:** leave-one-station-out. Each AQMS in turn is reconstructed from the others and its co-located CS measurement, and scored on all its recorded days of 2021. The test stations are reconstructed from all training AQMSs.

**Outputs** (in `transfer_output/`): `k_selection.csv`, `transfer_all.csv`, `transfer_summary.csv`, `transfer_best_configuration.csv`, `transfer_best_timeseries.png` and `cluster_map.png`. These correspond to Tables 6–7, Figure 5 and Table S8 of the paper.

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
