# ML Models to Estimate Electric Vehicle Range

A machine learning project that predicts the driving range (km) of electric vehicles based on their technical specifications. Nine regression models are benchmarked and a modular pipeline is built around the best performer.

## Overview

Given EV specs — battery capacity, efficiency, speed, drivetrain, segment, etc. — the model estimates how far the vehicle can travel on a full charge. This is useful for comparing EVs and understanding which features most influence range.

## Dataset

`EVT_Dataset.csv` — 2025 EV specifications for 478 electric vehicle models across 59 brands.

Key columns:
- `battery_capacity_kWh`, `efficiency_wh_per_km`, `top_speed_kmh`, `acceleration_0_100_s`
- `drivetrain`, `segment`, `car_body_type`, `fast_charge_port`
- `range_km` — target variable (maximum range on a full charge)

## Models Benchmarked

| Model | R² Score | RMSE |
|---|---|---|
| **Extra Trees** | **0.948** | **20.52** |
| **Ridge Regression** | **0.948** | **20.52** |
| Gradient Boosting | 0.944 | 21.36 |
| Linear Regression | 0.941 | 21.83 |
| Lasso Regression | 0.931 | 23.66 |
| Random Forest | 0.928 | 24.13 |
| AdaBoost | 0.892 | 29.56 |
| K-Nearest Neighbors | 0.860 | 33.74 |
| Support Vector Regressor | 0.377 | 71.13 |

Ridge Regression is used in the final pipeline for its combination of accuracy and simplicity.

## Setup

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook "ML_Models_to_Estimate_Electric_Vehicle_Range.ipynb"
```

Run all cells in order. The notebook includes:
- Exploratory Data Analysis with visualizations
- Data cleaning and preprocessing pipeline
- Model training and evaluation for all 9 models
- Modular `run_pipeline()` function
- Interactive widget for custom EV range prediction

## License

MIT, see [LICENSE](LICENSE).
