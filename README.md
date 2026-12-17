# House Price Prediction in Bangladesh

A comparison of six machine learning regression models that predict house prices (in BDT) in Bangladesh.

**Author:** Shamiul Haque Shimon

## Dataset
House listings from Bangladesh: 3,865 raw rows, 2,931 records after removing 934 duplicates.

Features used: Bedrooms, Bathrooms, Floor_no, Floor_area, City, Occupancy_status.
Target: Price_in_taka.

## Method
- Cleaned prices and floor numbers, removed duplicates
- Median imputation for numeric and most-frequent imputation for categorical features, one-hot encoding
- Models trained on log(1 + price)
- 80/20 train-test split (`random_state=42`): 2,344 training and 587 test samples

## Results
| Model | R² | MAE (BDT) | RMSE (BDT) |
|---|---|---|---|
| SVR (best) | 0.6514 | 4,313,627 | 23,868,428 |
| MLP Regressor | 0.5681 | 4,533,716 | 26,565,865 |
| CatBoost | 0.5140 | 4,469,502 | 28,181,444 |
| XGBoost | 0.5057 | 4,713,894 | 28,418,701 |
| Random Forest | 0.4565 | 4,602,832 | 29,800,459 |
| Linear Regression | 0.0005 | 7,691,315 | 40,413,557 |

![R2 comparison](results/r2_comparison.png)
![MAE comparison](results/mae_comparison.png)
![RMSE comparison](results/rmse_comparison.png)

SVR with an RBF kernel gave the best result on all three metrics.

## Project Structure
- `dataset/` : house price data
- `notebook/` : one notebook per model, plus the comparison notebook
- `results/` : comparison tables and charts
- `reports/` : full project report

## Tech Stack
Python, pandas, NumPy, scikit-learn, XGBoost, CatBoost, matplotlib, seaborn
