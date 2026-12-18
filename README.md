# Task 01: House Price Prediction using Linear Regression

ProDigy Infotech Machine Learning Internship

## Objective
Predict house prices from square footage, number of bedrooms and number of bathrooms using linear regression.

## Dataset
[House Prices: Advanced Regression Techniques (Kaggle)](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data)
Download `train.csv` and put it in the same folder as the notebook. The dataset is not included in this repository.

## Features used
- `GrLivArea`: living area in square feet
- `BedroomAbvGr`: number of bedrooms
- Bathrooms: total bathrooms (calculated in the notebook)

## Results
| Metric | Value |
|---|---|
| R² (test set) | 0.60 |
| MAE | $35,312 |
| RMSE | $46,935 |
| 5-fold CV R² | 0.65 (+/- 0.04) |

Example: 1800 sq ft, 3 bedrooms, 2.5 bathrooms is predicted at about $219,603.

![Actual vs predicted](actual_vs_predicted.png)

## Notes
The bedroom coefficient is negative. For the same living area and number of bathrooms, more bedrooms usually means smaller rooms. Adding features such as location, overall quality and year built would improve accuracy.

## How to run
pip install pandas numpy scikit-learn matplotlib
Open `Linear_Regression.ipynb` and run all cells.
