
# 🏡 Bengaluru House Price Prediction using Machine Learning

## 📌 Overview
This project builds an end-to-end machine learning pipeline to predict house prices in Bengaluru using real-world housing data. It involves data cleaning, feature engineering, outlier handling, model building, and evaluation to generate accurate price predictions.

---

## 📊 Dataset
- **Source**: Kaggle - Bengaluru House Price Dataset  
- **Link**: https://www.kaggle.com/datasets/amitabhajoy/bengaluru-house-price-data  
- **Description**:
  This dataset contains real estate listings in Bengaluru, including features such as location, square footage, number of bedrooms, bathrooms, and price.

---

## 🎯 Problem Statement
House prices vary significantly based on location, size, and amenities. This project aims to build a predictive model that accurately estimates house prices using structured housing data.

---

## ⚙️ Project Workflow

### 1. Data Cleaning
- Removed missing and inconsistent values
- Standardized column formats

### 2. Feature Engineering
- Converted `total_sqft` into numerical format
- Extracted BHK (bedroom count)
- Created `price_per_sqft` feature

### 3. Handling Categorical Data
- Reduced dimensionality by grouping rare locations
- Applied One-Hot Encoding

### 4. Outlier Detection & Removal
- Removed extreme values based on:
  - Price per square foot
  - BHK constraints
  - Statistical thresholds

### 5. Model Building
Implemented and compared:
- Linear Regression
- Decision Tree Regressor
- Lasso

### 6. Model Evaluation
- Used Cross Validation
- Compared models using accuracy metrics
- Selected the best-performing model

### 7. Prediction System
Created a function to predict house price:

predict_price(location, sqft, bath, bhk)

---

## 📁 Project Structure

```text
Bengaluru_House_Price_Analysis_Using_ML/
├── Notebooks/
│   └── Bangalore_House_Prices_ML.ipynb
├── Results/
│   ├── outlier_analysis.png
│   └── prediction_examples.png
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📊 Model Comparison Summary

| Model | Description | Best Score (R²) |
|------|------------|----------------|
| Linear Regression | Baseline regression model | **0.848** |
| Lasso Regression | Regularized linear model (L1) | 0.727 |
| Decision Tree Regressor | Non-linear model with tree splits | 0.725 |

> Linear Regression achieved the best performance, indicating strong linear relationships between features and house prices after preprocessing.

---

## ⚙️ Hyperparameter Tuning

- Used **GridSearchCV** with **ShuffleSplit cross-validation (5 splits)**
- Optimized parameters for:
  - Lasso (`alpha`, `selection`)
  - Decision Tree (`criterion`, `splitter`)
- Selected best model based on cross-validation score

---

## 📈 Results
- Successfully cleaned and transformed real estate data
- Improved prediction accuracy through feature engineering
- Compared multiple models and selected the best one
- Built a reusable prediction function for future predictions

---

## 🚀 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 💡 Key Learnings

- **Feature engineering** (e.g., price per sqft, BHK extraction) significantly improved model performance  
- **Outlier removal** helped stabilize predictions and improve model accuracy  
- Linear models performed best after proper preprocessing, indicating structured relationships in the data  
- Regularization (Lasso) reduced overfitting but slightly lowered performance  
- Tree-based models did not outperform linear regression due to dataset characteristics  
- Cross-validation ensured consistent and reliable model evaluation  

---

## 👩‍💻 Author
**Navya Ganesh**  
MS Data Science @ UTA | Machine Learning Enthusiast