# Global Cancer Burden Forecasting with a Multilayer Perceptron

A multilayer perceptron forecasts a global cancer burden index from World Bank indicators and is compared with naive and drift baselines.

![Python](https://img.shields.io/badge/python-3.13-blue) ![Licence](https://img.shields.io/badge/licence-MIT-green)

## Abstract

This project forecasts a global cancer burden index for 2018–2023 from five World Bank World Development Indicators (2000–2023), accessed through DBnomics. Part A reproduces an MLP provided as course material that predicts the index level. Part B predicts yearly percentage growth from lagged growth of all indicators, with a five-seed ensemble and Monte Carlo dropout for uncertainty, and is compared with naive (last value) and drift (last growth) baselines on a time-ordered split. On the six test years the growth MLP reached RMSE 136.7274 and R² 0.9623, a large gain over the level model (RMSE 958.0946), but the simple drift baseline did better (RMSE 67.0597, R² 0.9909). With six test years, significance tests have low power.

## Problem statement

The task is time-series regression: forecast the yearly value of a global cancer burden index for 2018–2023 from earlier values of five indicators.

## Dataset

World Bank World Development Indicators [1], accessed through DBnomics: 24 years (2000–2023), 5 indicators (`SH.DYN.NCOM.ZS`, `SP.POP.65UP.TO.ZS`, `SP.POP.TOTL`, `SH.XPD.CHEX.PC.CD`, `SP.URB.TOTL.IN.ZS`). Licence: see source. The data is not redistributed here; see [`data/README.md`](data/README.md).

## Methodology

- Part A reproduces an MLP provided as course material that predicts the index level.
- Part B predicts yearly percentage growth from lagged growth of all indicators, with a five-seed ensemble and Monte Carlo dropout for uncertainty.
- Baselines: naive (last value) and drift (last growth).

## Evaluation protocol

Train 2000–2017, test 2018–2023 (time-ordered). Metrics: RMSE, MAE, MAPE and R².

## Results

Cell numbers count from 1.

Table 1. Results on held-out data, copied from the saved notebook outputs.

| Model | Result | Notebook cell |
|---|---|---|
| Growth MLP ensemble | RMSE 136.7274, MAE 120.6240, MAPE 0.8723 %, R² 0.9623 | 11 |
| Drift baseline | RMSE 67.0597, MAE 60.7566, MAPE 0.4467 %, R² 0.9909 | 11 |
| Naive baseline | RMSE 402.0520, MAE 399.1069, MAPE 2.9148 %, R² 0.6737 | 11 |
| Level MLP (Part A) | RMSE 958.0946, MAE 907.0763, MAPE 6.5384 %, R² −0.8527 | 11 |

Not re-run on 11 Dec 2026: the DBnomics host could not be reached from the checking environment. Results are from the saved run in Google Colab.

## Discussion and limitations

- The drift baseline outperformed the neural model, and with six test years the significance tests have low power.
- The MLP's main gain is over the level-predicting model of Part A, which cannot extrapolate above its training range.

## How to reproduce

1. Clone the repository and create an environment with Python 3.13.
2. `pip install -r requirements.txt`
3. Obtain the data as described in [`data/README.md`](data/README.md).
4. Run `notebooks/01_cancer_burden_mlp_forecast.ipynb` from top to bottom. The notebook downloads its data automatically and runs on a laptop CPU.

## Project structure

```
cancer-burden-mlp-forecasting/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── notebooks/
│   └── 01_cancer_burden_mlp_forecast.ipynb
├── data/
│   └── README.md
└── results/
    └── metrics.md
```

## References

1. World Bank. *World Development Indicators*. Accessed through DBnomics, https://db.nomics.world/WB/WDI

## Author

Aavash Bhandari, AI & Big Data, College of Global AI Convergence, Seoul Christian University.

## Licence

The code is released under the [MIT License](LICENSE). The World Bank data keeps its own terms and is not included here.
