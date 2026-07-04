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

The datasets are **not included** in this repository. To try the notebooks yourself,
download them and place them at the paths below:

- `vehicles.csv` — [EPA fuel-economy data](https://www.fueleconomy.gov/feg/download.shtml)
  (~49,000 vehicles), target `comb08` (combined MPG). On the EPA download page, use the
  "Vehicles" CSV.
- `datasets/heartdisease.csv` — [Heart Disease (UCI Machine Learning Repository)](https://archive.ics.uci.edu/dataset/45/heart+disease)
  ([Kaggle mirror](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)),
  used in the methods notebook.
- `datasets/breast_cancer_data.csv` — [Breast Cancer Wisconsin (Diagnostic) (Kaggle)](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data),
  used in the example notebook.

## Tech stack

Python · scikit-learn · pandas · NumPy · matplotlib · seaborn

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook Project_3b.ipynb
```
