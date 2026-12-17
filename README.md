# machine-failure-prediction
Predicting machine failures using python and scikit-learn
# Machine Failure Prediction

Predicting machine failures from sensor readings using Python and scikit-learn.

## Dataset
AI4I 2020 Predictive Maintenance (UCI, CC BY 4.0).
Synthetic data: 10,000 records, about 3.4% failures.

## Method
- Explored readings of failed and healthy machines
- Engineered power and temperature-difference features
- Removed failure-type columns to avoid data leakage
- Used a stratified 80/20 train-test split
- Compared Logistic Regression and Random Forest
- Chose a 0.3 threshold using cross-validation on training data

## Test Results (failure class)
| Model | Precision | Recall | F1 |
|---|---|---|---|
| Logistic Regression | 0.18 | 0.87 | 0.29 |
| Random Forest (0.5) | 0.95 | 0.76 | 0.85 |
| Random Forest (0.3) | 0.85 | 0.84 | 0.84 |

## Key Findings
Power, rotational speed and torque were the features the model relied on most.

## How to Run
Open the notebook in Google Colab, upload `ai4i2020.csv` and select Run all.
