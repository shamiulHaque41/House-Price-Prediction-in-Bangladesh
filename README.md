# House-Price-Prediction-in-Bangladesh
House Price Prediction in Bangladesh
A Comparative Study of Machine Learning Regression Models
Prepared by: Shamiul Haque Shimon
Date: December 2026
Abstract
The real-estate market in Bangladesh is growing fast, but buyers and sellers often have no reliable, data-driven way to estimate what a property is worth. This project builds and compares six machine learning regression models that predict the price (in BDT) of a house or apartment from basic listing features: number of bedrooms, number of bathrooms, floor number, floor area, city and occupancy status. The models compared are Linear Regression, Random Forest, XGBoost, CatBoost, a Multi-Layer Perceptron (MLP) neural network, and Support Vector Regression (SVR). All models were trained on the same cleaned dataset of 2,931 listings and evaluated on the same 20% hold-out set using MAE, MSE, RMSE and R² score. SVR with an RBF kernel gave the best result on every metric (MAE ≈ 4.31 million BDT, RMSE ≈ 23.87 million BDT, R² = 0.6514), followed by the MLP Regressor (R² = 0.5681). Linear Regression performed worst (R² ≈ 0.0005).
1. Introduction
1.1 Background
Property prices depend on many factors such as size, location, floor level and the number of rooms. In Bangladesh, prices are usually set through negotiation and personal experience, which can lead to over- or under-pricing. A machine learning model trained on real listings can provide a fast, objective first estimate.
1.2 Problem Statement
Given the basic attributes of a property listing in Bangladesh, predict its asking price in Bangladeshi Taka (BDT).
1.3 Objectives
• Collect and clean a real-world house price dataset from Bangladesh.
• Build a common preprocessing pipeline for all models.
• Train six different regression algorithms on the same data and split.
• Compare the models using MAE, MSE, RMSE and R² score.
• Identify the best-performing model and demonstrate a sample prediction.
2. Dataset Description
The data was loaded from the file house_price_bd.csv. The raw file contains 3,865 rows and 9 columns.
Column
Type (raw)
Description
Title
Text
Listing title
Bedrooms
Numeric
Number of bedrooms
Bathrooms
Numeric
Number of bathrooms
Floor_no
Text
Floor number of the unit
Occupancy_status
Text
Occupancy status (e.g. vacant)
Floor_area
Numeric
Floor area of the property
City
Text
City of the listing
Price_in_taka
Text
Price in BDT, stored with the ৳ symbol and commas
Location
Text
Locality of the listing
2.1 Data Quality Issues Found
Issue
Finding
Missing Bedrooms and Bathrooms
1,001 rows each
Missing Floor_no
684 rows
Missing Occupancy_status and Floor_area
99 rows each
Missing Location
6 rows
Duplicate rows
934
Price stored as text
Contains the ৳ symbol and commas
Extreme values
Floor_area has a maximum of 195,840 against a median of 1,380; Bedrooms has a maximum of 50 against a median of 3
The large gap between the mean floor area (about 1,940) and the median (1,380) shows that the data is strongly right-skewed and contains outliers.
3. Methodology
3.1 Data Cleaning
• Removed all 934 duplicate rows.
• Removed the ৳ symbol and commas from Price_in_taka and converted it to a number.
• Extracted the numeric part of Floor_no and converted it to a number.
• Converted Bedrooms, Bathrooms and Floor_area to numeric types.
• Dropped rows with a missing or non-positive price.
After cleaning, 2,931 records remained.
3.2 Feature Selection
• Numeric features: Bedrooms, Bathrooms, Floor_no, Floor_area
• Categorical features: City, Occupancy_status
• Target: Price_in_taka
3.3 Train/Test Split
The data was split 80% / 20% with random_state = 42, giving 2,344 training samples and 587 test samples. The same split was used for every model so that results are directly comparable.
3.4 Preprocessing Pipeline
Preprocessing was built with scikit-learn Pipeline and ColumnTransformer, so the same steps are applied automatically at training and prediction time:
• Numeric features: missing values filled with the median. Standard scaling was added for SVR and MLP, which are sensitive to feature scale.
• Categorical features: missing values filled with the most frequent value, then one-hot encoded (unknown categories ignored). CatBoost instead used its own native categorical handling, with missing values set to “Unknown”.
• Target transformation: because prices are highly skewed, models were trained on log(1 + price) and predictions were converted back to BDT with the inverse transform before computing the metrics.
3.5 Models and Settings
Model
Main settings
Linear Regression
Default scikit-learn settings
Random Forest
200 trees, max depth 15, min samples split 5, min samples leaf 2
XGBoost
300 estimators, learning rate 0.05, max depth 5, min child weight 2, subsample 0.8, colsample by tree 0.8
CatBoost
500 iterations, learning rate 0.05, depth 6, RMSE loss
MLP Regressor
Hidden layers (128, 64, 32), ReLU, Adam, learning rate 0.001, early stopping with 10% validation data
SVR
RBF kernel, C = 100, epsilon = 0.1, gamma = “scale”
3.6 Evaluation Metrics
• MAE (Mean Absolute Error): the average size of the error in BDT. Lower is better.
• MSE (Mean Squared Error): the average squared error. It penalises large mistakes heavily.
• RMSE (Root Mean Squared Error): the square root of MSE, in BDT.
• R² score: the share of variation in price explained by the model. Closer to 1 is better.
4. Results
4.1 Model Comparison
Model
MAE (BDT)
RMSE (BDT)
R² Score
SVR
4,313,627
23,868,428
0.6514
MLP Regressor
4,533,716
26,565,865
0.5681
CatBoost
4,469,502
28,181,444
0.5140
XGBoost
4,713,894
28,418,701
0.5057
Random Forest
4,602,832
29,800,459
0.4565
Linear Regression
7,691,315
40,413,557
0.0005
The full MSE values are: SVR 5.70 × 10¹⁴, MLP 7.06 × 10¹⁴, CatBoost 7.94 × 10¹⁴, XGBoost 8.08 × 10¹⁴, Random Forest 8.88 × 10¹⁴ and Linear Regression 1.63 × 10¹⁵.
4.2 Overall Ranking
Models were ranked separately on R², MAE and RMSE, and the three ranks were averaged.
Position
Model
R² rank
MAE rank
RMSE rank
Average rank
1
SVR
1
1
1
1.00
2
MLP Regressor
2
3
2
2.33
3
CatBoost
3
2
3
2.67
4
XGBoost
4
5
4
4.33
5
Random Forest
5
4
5
4.67
6
Linear Regression
6
6
6
6.00
4.3 Charts
The chart below compares the R² score of all six models. SVR also ranks first on MAE and RMSE, and Linear Regression ranks last on all three.
[chart]
5. Discussion
SVR performed best. SVR ranked first on all three metrics. A likely reason is that the RBF kernel captures non-linear relationships between size, rooms, floor and city, while scaling the inputs and training on the log price keeps it stable on a small dataset of under 3,000 rows.
The neural network came second. The MLP also benefited from feature scaling and the log-transformed target. Its R² of 0.5681 is the second highest, and its early-stopping setup helped limit overfitting.
Tree-based models were close to each other. CatBoost, XGBoost and Random Forest scored between 0.46 and 0.51 R². CatBoost had a lower MAE than the others in this group, and Random Forest had the lowest R² of the three. On a small, noisy, tabular dataset with only six features, the advantage that boosting normally has over other methods was not visible.
Linear Regression failed to explain the price. Its R² of about 0.0005 means it explains almost none of the variation in price. It was the only model with no scaling and no regularisation, and because it was trained on log prices, even small errors in the log scale become very large after converting back to BDT, especially for expensive listings. This shows that the relationship between the features and price is non-linear.
RMSE is much larger than MAE for every model. For SVR the RMSE (about 23.9 million BDT) is more than five times the MAE (about 4.3 million BDT). This tells us that most predictions are reasonably close, but a small number of very expensive or unusual listings produce very large errors that dominate the squared-error metrics.
5.1 Sample Prediction (SVR)
The trained SVR pipeline was tested on a new listing:
Bedrooms
Bathrooms
Floor
Floor area
City
Occupancy
Predicted price
3
2
5
1,500
Dhaka
Vacant
BDT 9,099,699.31
On the first ten test samples, SVR predictions were generally close to the actual prices. For example, an actual price of BDT 9,160,000 was predicted as about BDT 8,946,549, and BDT 7,725,000 was predicted as about BDT 8,434,965.
6. Limitations
• Small dataset: only 2,931 usable records after removing 934 duplicates.
• Missing data: a large share of Bedrooms, Bathrooms and Floor_no values were missing and had to be filled by median or most-frequent values.
• Outliers: extreme values such as a floor area of 195,840 were not removed and affect error metrics, especially RMSE.
• Limited features: only six features were used. The finer-grained Location column was not used, although locality is one of the strongest drivers of property prices.
• Asking prices: the data comes from listings, so the prices are asking prices and not final sale prices.
• Single split and fixed settings: results come from one train/test split, and the model settings were set manually, without cross-validation or hyperparameter search. Differences between close models (for example CatBoost and XGBoost) may not be significant.
7. Future Work
• Use the Location column (for example with target or one-hot encoding by locality) and add features such as property age, amenities and distance to main roads.
• Detect and handle outliers, and collect more data.
• Use k-fold cross-validation and hyperparameter tuning (GridSearchCV or RandomizedSearchCV) for all models.
• Try ensembles or stacking of the best models, such as SVR, MLP and CatBoost.
• Deploy the best model as a web application so users can enter property details and get an instant price estimate.
8. Conclusion
This project compared six regression models for predicting house prices in Bangladesh. Using the same cleaned data, preprocessing and test set, Support Vector Regression (RBF kernel) was the best model, with an R² of 0.6514, an MAE of about 4.31 million BDT and an RMSE of about 23.87 million BDT. The MLP Regressor was second, the three tree-based models were in the middle, and Linear Regression was clearly the weakest. The results show that house prices in this dataset follow non-linear patterns, and that even with only six basic features, a well-prepared model can give a useful first price estimate. Better location data, more records and tuning are the most promising ways to improve accuracy.
9. Tools and Technologies
• Language: Python
• Libraries: pandas, NumPy, scikit-learn, XGBoost, CatBoost, matplotlib, seaborn, joblib
• Environment: Google Colab / Jupyter Notebook
Appendix: Files Used
• house_price_bd.csv – dataset
• Notebooks: Linear Regression, Random Forest, XGBoost, CatBoost, MLP Regressor, SVR and Model Comparison
• final_model_comparison.csv, final_model_ranking.csv
• mae_comparison.png, rmse_comparison.png, r2_comparison.png
