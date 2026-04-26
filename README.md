# House Price Prediction using Machine Learning (XGBoost)

## Project Overview

This project focuses on predicting house prices using a real-world dataset (Ames Housing dataset). The goal is to build a machine learning model that can accurately estimate the selling price of a house based on its features such as size, quality, location, and structural attributes.

The project follows a complete end-to-end machine learning pipeline including data preprocessing, feature engineering, model training, evaluation, and visualization.

---

## Problem Statement

Real estate pricing is influenced by multiple complex factors such as:

- Size of the house
- Number of rooms and bathrooms
- Construction quality
- Location-related attributes
- Age and renovation status of the property

The objective is to develop a regression model that can learn these relationships and predict house prices with high accuracy.

---

## Dataset Description

The dataset used is the **Ames Housing Dataset**, which contains detailed information about residential homes.

### Key Features:
- `GrLivArea`: Above ground living area
- `TotalBsmtSF`: Total basement area
- `OverallQual`: Overall material and finish quality
- `YearBuilt`: Year of construction
- `YearRemodAdd`: Year of renovation
- `Neighborhood`: Location of the house
- `SalePrice`: Target variable (house price)

The dataset includes both numerical and categorical variables and contains missing values that must be handled before modeling.

---

## Project Workflow

The project is divided into the following steps:

### 1. Data Loading and Cleaning
- Removed irrelevant columns such as `Id`
- Handled missing values:
  - Numerical features filled with median values
  - Categorical features filled with "None"

---

### 2. Exploratory Data Handling
- Identified numerical and categorical features
- Analyzed skewness in numerical variables
- Observed distribution of the target variable (SalePrice)

---

### 3. Feature Engineering
New meaningful features were created to improve model performance:

- **TotalSF**: Total square footage (basement + first floor + second floor)
- **TotalBathrooms**: Combined count of all bathrooms
- **HouseAge**: Age of house at the time of sale
- **RemodAge**: Time since last renovation
- **TotalPorchSF**: Combined porch area
- **OverallQual × GrLivArea**: Interaction feature capturing quality-weighted size

These engineered features help the model better understand real-world housing characteristics.

---

### 4. Data Preprocessing
A preprocessing pipeline was created to prepare data for machine learning:

- Numerical features were standardized using `StandardScaler`
- Categorical features were encoded using `OneHotEncoder`
- A `ColumnTransformer` was used to apply transformations consistently

---

### 5. Handling Skewness
Many numerical features were highly skewed. To improve model performance:

- Log transformation (`log1p`) was applied to skewed numerical variables
- Target variable (`SalePrice`) was also log-transformed

This helps stabilize variance and improves regression accuracy.

---

### 6. Model Selection
The model used in this project is:

### XGBoost Regressor

XGBoost is a powerful gradient boosting algorithm known for:

- High predictive accuracy
- Ability to handle non-linear relationships
- Built-in regularization to reduce overfitting
- Strong performance on structured/tabular data

---

### 7. Model Training
The model was trained using a pipeline combining:

- Preprocessing steps
- XGBoost regression model

Key hyperparameters used:
- Number of estimators: 1500
- Learning rate: 0.02
- Max depth: 4
- Subsample ratio: 0.8
- Column sampling: 0.8
- Regularization parameters to control overfitting

---

### 8. Model Evaluation
The model was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

Since the target variable was log-transformed, predictions were converted back to the original scale before evaluation.

### Interpretation of Metrics:
- MAE represents the average absolute difference between predicted and actual prices
- RMSE penalizes large prediction errors more heavily

---

### 9. Visualization
Two key visualizations were used:

- Actual vs Predicted values plot
- Residual plot

These visualizations help assess:
- Model accuracy
- Distribution of prediction errors
- Presence of bias or systematic error

---

## Results

The final model achieved strong predictive performance:

- Low Mean Absolute Error indicating accurate predictions
- Low RMSE indicating limited large errors
- Strong alignment between predicted and actual values

Overall, the model demonstrates reliable performance for house price estimation.

---

## Key Learnings

This project demonstrates several important machine learning concepts:

- Importance of feature engineering in improving model accuracy
- Handling missing data effectively
- Impact of skewness on regression models
- Strength of ensemble models like XGBoost
- Necessity of proper evaluation on original data scale

---

## Future Improvements

The model can be further improved by:

- Hyperparameter tuning using Optuna or GridSearchCV
- Model stacking (combining multiple models)
- Advanced encoding techniques (target encoding)
- Feature selection methods to reduce noise
- Deployment as a web application using Flask or Streamlit

---

## Conclusion

This project successfully demonstrates an end-to-end machine learning workflow for predicting house prices. By combining data preprocessing, feature engineering, and a powerful XGBoost model, the system achieves strong predictive accuracy and generalization performance.

The methodology used here can be extended to other regression problems in real estate and financial forecasting domains.

---
##  Author

**Malik Muhammad Mudassir Iqbal**

AI/ML engineering Intern – DevelopersHub Corporation