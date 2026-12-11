# Upwelling Analysis and Chlorophyll-a Prediction with ConvLSTM (WPP-NRI 572)

Undergraduate thesis — Data Science.
Spatio-temporal analysis of upwelling intensity and chlorophyll-a prediction using ConvLSTM to identify potential fishing ground zones in Indonesian Fisheries Management Area WPP-NRI 572, 2014–2024.

## Problem
WPP-NRI 572 is a strategic fisheries area in the Indian Ocean, west of Sumatra. Its productivity is driven by upwelling: wind pushes surface water offshore, and cooler, nutrient-rich water rises to replace it. The nutrients fuel phytoplankton growth, which raises chlorophyll-a, an indicator of primary productivity. This project detects and classifies upwelling from SST, predicts chlorophyll-a with ConvLSTM, and combines both to map potential fishing ground zones.

## Data
- Source: [NASA OceanColor — MODIS Level-3](https://www.earthdata.nasa.gov/data/tools/ocean-color-level-3-4-browser)
- Variables: Chlorophyll-a (`chlor_a`) and Sea Surface Temperature (SST)
- Dimensions: time × latitude × longitude
- Temporal resolution: 8-day composite, 2014–2024
- Spatial resolution: 4 km
- Area: WPP-NRI 572, 90°E–110°E, 10°S–7°N
- Raw data is not included; see `data/README.md`.

## Approach
1. **Data merging** — combine MODIS files into one spatio-temporal dataset.
2. **Spatial masking** — restrict analysis to the valid WPP-NRI 572 area.
3. **Gap filling** — reconstruct missing values (cloud cover) with 3D-DINEOF, followed by outlier handling.
4. **EDA** — spatial and temporal patterns of chlorophyll-a and SST.
5. **ConvLSTM modelling** — chlorophyll-a is log-transformed and min-max scaled; the data is split chronologically (90:5:5) and the model predicts the next 8-day map from the previous timesteps (2, 3, 4, 6, and 8 tested).
6. **Fine-tuning** — hyperparameter tuning.
7. **Masked ConvLSTM** — spatial mask added as an extra input channel, so the model can tell out-of-area cells from true low values.
8. **Upwelling index** — SST-Based Upwelling Index (UI_SST), with IQR-based classification into weak, intermediate, and strong upwelling.
9. **Final model** — refit the best configuration and integrate predictions with upwelling detection.

## Results

**Chlorophyll-a prediction** (test set, valid WPP-NRI 572 area)

| Model | MAE | RMSE | R² | Correlation (r) |
|---|---|---|---|---|
| **Baseline, timestep 3 + spatial mask (final)** | **0.0230** | **0.0317** | **0.677** | **0.824** |
| Hyperparameter-tuned (trial 24) | 0.0232 | 0.0325 | 0.662 | 0.823 |

METRIC_NOTE

Adding the spatial mask as an extra input channel reduced prediction error compared with the same configuration without the mask. Timestep 3 performed best.

**Upwelling intensity** (UI_SST, IQR-based classes)

| Class | Proportion |
|---|---|
| Non-upwelling | 57.11% |
| Weak | 16.78% |
| Intermediate | 15.95% |
| Strong | 10.17% |

**Key findings**
- Upwelling events peak in September and remain high through December; offshore waters west of Sumatra (central to southern WPP-NRI 572) show the highest accumulation.
- Potential fishing ground zones are concentrated around 96°E–103°E and 8°S–2°S, most prominent in September–November.
- January 2025 is the most prominent period in the forecast.

## Project Structure
```
├── data/              # data source and download instructions
├── docs/              # full thesis report (paper.pdf)
├── notebooks/         # 1–9, run in order
├── requirements.txt
└── README.md
```

## How to Run
1. Download the data (see `data/README.md`).
2. Install dependencies: `pip install -r requirements.txt`
3. Run the notebooks in order, from `1-data-modis-merge.ipynb` to `9-best-model-refit.ipynb`.

## Limitations & What I Learned
- **Gap filling introduced extreme values.** 3D-DINEOF preserved the mean and median of chlorophyll-a but raised the maximum from 85.9 to 1,212.9 mg/m³, likely because SVD is sensitive to outliers. Lesson: handle outliers *before* reconstruction.
- **Compute constraints limited the search.** Batch size was fixed at 2, the model used 3 ConvLSTM layers, and timesteps were capped at 8 to avoid out-of-memory errors.
- **Tuning did not beat the baseline.** Likely causes: limited trials, a narrow search space, and a 90:5:5 split that leaves small validation and test sets.
- **No naive baseline.** The model was not compared against a persistence or climatology baseline, so the R² is only relative to other ConvLSTM configurations.
- **Long-horizon forecasts flatten out.** Recursive forecasting accumulates error; predictions become nearly flat after January 2025. Periodic refitting would help.
- **No ground-truth validation.** Fishing ground zones are based on oceanographic conditions only and have not been validated against actual catch data.

## Report
Full thesis: [docs/paper.pdf](docs/paper.pdf)