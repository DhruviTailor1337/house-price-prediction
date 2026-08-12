# House Price Prediction

## Project Overview

House Price Prediction is a machine learning project that predicts residential property prices based on various features such as living area, number of bedrooms and bathrooms, lot size, location, condition, year built, and other property characteristics.

The project follows a complete machine learning workflow including data cleaning, exploratory data analysis, feature engineering, categorical encoding, model comparison, hyperparameter tuning, outlier analysis, target transformation, and final model evaluation.

---

## Project Objective

The main objective of this project is to develop a machine learning regression model that can accurately predict house prices from historical housing data.

The project also analyzes the factors that have the greatest influence on house prices.

---

## Dataset

The dataset contains information about residential properties and their corresponding prices.

### Main Features

- `price` - House selling price
- `bedrooms` - Number of bedrooms
- `bathrooms` - Number of bathrooms
- `sqft_living` - Living area in square feet
- `sqft_lot` - Lot area in square feet
- `floors` - Number of floors
- `waterfront` - Whether the property has a waterfront view
- `view` - Quality of the property view
- `condition` - Overall condition of the property
- `sqft_above` - Above-ground living area
- `sqft_basement` - Basement area
- `yr_built` - Year the house was built
- `yr_renovated` - Year the house was renovated
- `city` - City of the property
- `statezip` - State and ZIP code

---

## Project Workflow

The project follows these major steps:

1. Data Loading
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis
5. Data Validation
6. Feature Engineering
7. Categorical Encoding
8. Train-Test Split
9. Model Training
10. Model Comparison
11. Feature Importance Analysis
12. Hyperparameter Tuning
13. Outlier Analysis
14. Target Transformation
15. Final Model Evaluation
16. Model Saving

---

## Data Preprocessing

The dataset was examined for:

- Missing values
- Duplicate records
- Zero-price houses
- Zero-bedroom houses
- Zero-bathroom houses
- Negative values
- Unusual observations
- Categorical and numerical variables

Duplicate rows were checked and no duplicate records were found.

Invalid negative values were also checked across important numerical features.

The `date` feature was converted into separate:

- Year
- Month
- Day

The `country` and `street` columns were removed because they were not useful for the final prediction model.

---

## Exploratory Data Analysis

Several visualizations were created to understand the dataset, including:

- Distribution of house prices
- Boxplot of house prices
- Correlation heatmap
- Feature relationships
- Distribution and relationship analysis of important numerical variables

The analysis showed that house prices were strongly right-skewed, with a small number of very expensive properties.

---

## Feature Engineering

Categorical variables were transformed into numerical representations so that machine learning models could process them.

City information was encoded using one-hot encoding.

ZIP code information was converted into a numerical feature.

After preprocessing and encoding, the final feature set contained:

**131 features**

The final cleaned dataset contained:

**4,549 records and 15 original modeling columns before encoding.**

---

## Models Evaluated

Several regression models were trained and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Initial Model Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 133,502.13 | 216,956.13 | 0.6957 |
| Decision Tree | 158,211.02 | 317,829.62 | 0.3470 |
| Random Forest | 121,120.79 | 277,757.59 | 0.5012 |
| Gradient Boosting | 128,978.91 | 235,049.26 | 0.6428 |

---

## Feature Importance

Random Forest feature importance analysis showed that `sqft_living` was the most influential feature.

The top important features included:

1. `sqft_living`
2. `city_Kent`
3. `yr_built`
4. `sqft_lot`
5. `sqft_above`
6. `zipcode`
7. `bathrooms`
8. `yr_renovated`
9. `view`
10. `sqft_basement`

This indicates that property size, location, age, and other structural characteristics play an important role in predicting house prices.

---

## Hyperparameter Tuning

Random Forest and Gradient Boosting models were further tuned using hyperparameter optimization.

The best Gradient Boosting parameters were:

```text
subsample = 1.0
n_estimators = 300
min_samples_split = 5
min_samples_leaf = 1
max_depth = 5
learning_rate = 0.1
```
## 📌 Conclusion

This project demonstrates a complete machine learning workflow for house price prediction.

After comparing multiple regression algorithms and applying hyperparameter tuning and logarithmic target transformation, the Gradient Boosting Regressor achieved the best overall performance with an R² score of **0.7181** and an MAE of approximately **$101,027**.

The project also demonstrates how exploratory data analysis, feature engineering, outlier investigation, and appropriate target transformation can improve the performance of a machine learning regression model.

---

## 👩‍💻 Author

**Dhruvi**

This project was developed as a machine learning project for house price prediction.