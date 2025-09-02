OverView :

This project predicts house prices in Bengaluru using real estate data. It covers the full machine learning pipeline — data cleaning, feature engineering, outlier handling, model building, evaluation, and deployment-ready predictions.

Dataset:

Source: Bengaluru House Data (Kaggle)
Key features: location, total_sqft, bath, BHK, price

Workflow:

Data Preprocessing – Handle missing values, convert sqft to numeric, create price per sqft.
Feature Engineering – Extract BHK, drop rare locations, and transform categorical features.
Outlier Removal – Filter unrealistic sqft, price per sqft, and BHK/sqft distributions.
Modeling – Train multiple models (Linear Regression, Decision Trees, Random Forest, XGBoost).
Evaluation – Compare using cross-validation, select best model.
Prediction – Save model with joblib and create a predict_price() helper function.
