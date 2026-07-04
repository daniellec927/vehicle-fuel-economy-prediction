# Vehicle Fuel Economy Prediction

A two-part machine-learning project. The capstone builds a regression model that predicts
a vehicle's **combined fuel economy (MPG)** from its build characteristics, using the EPA
fuel-economy dataset (~49,000 vehicles). A companion notebook covers the supervised and
unsupervised methods the project builds on.

## Notebooks

| Notebook | Contents |
|---|---|
| [`Project_3b.ipynb`](Project_3b.ipynb) | **Main project** — predicting vehicle MPG. Preprocessing (encoding, leakage-column removal, missing-value handling, scaling, feature augmentation), comparison of several regression models with hyperparameter tuning (RMSE / R²), and a generalization & diagnostic deep-dive (deployment-style splits, error analysis, and an honest iteration). |
| [`Project_3a.ipynb`](Project_3a.ipynb) | **Methods** — decision trees (with visualization, feature importance, and tuning), multi-layer perceptrons, PCA-based dimensionality reduction with a speed comparison, and K-means clustering, on a clinical dataset. |
| [`Project_3_example.ipynb`](Project_3_example.ipynb) | A worked reference example of decision trees and MLPs (with decision boundaries) on the Wisconsin breast-cancer dataset. |

## Datasets

- `vehicles.csv` — [EPA fuel-economy data](https://www.fueleconomy.gov/feg/download.shtml) (~49,000 vehicles), target `comb08` (combined MPG).
- `datasets/heartdisease.csv` and `datasets/breast_cancer_data.csv` — used in the methods and example notebooks.

All datasets are included, so the notebooks run without extra setup.

## Tech stack

Python · scikit-learn · pandas · NumPy · matplotlib · seaborn

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook Project_3b.ipynb
```
