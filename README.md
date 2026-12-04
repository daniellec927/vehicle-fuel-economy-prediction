# Predicting Vehicle Fuel Economy (MPG)

Regression models that predict a vehicle's combined fuel economy from its build characteristics, using EPA data for ~19,000 gasoline vehicles from model year 2010 on. After comparing models, I test whether the best model holds up on newer vehicles and analyze where it fails.

*UCLA course capstone project.*

## Results

| Model | Test RMSE (MPG) | Test R² |
|---|---|---|
| Linear regression (baseline) | 2.16 | 0.883 |
| KNN regressor (k=3, Manhattan distance) | 0.99 | 0.975 |
| **MLP regressor (100 hidden units, tanh)** | **0.99** | **0.976** |
| MLP on a chronological split (train 2010–2023, test 2024–2026) | 1.57 | 0.951 |

- **Generalization:** the MLP stays strong on future model years (R² 0.95), but its error rises by about 60%. A random split overstates real-world accuracy.
- **Where it fails:** 15 of the 20 largest errors are front-wheel-drive vehicles, and the errors cluster in one fuel type.
- **Leakage check:** MPG-derived columns (`city08`, `highway08`, fuel cost, CO2) were excluded before training.

## Run it

Download `vehicles.csv` from the [EPA fuel-economy site](https://www.fueleconomy.gov/feg/download.shtml) into this folder, then:

```bash
pip install -r requirements.txt
jupyter notebook vehicle_mpg_regression.ipynb
```

Python · pandas · scikit-learn · matplotlib · seaborn
