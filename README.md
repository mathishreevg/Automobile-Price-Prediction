# Automobile Price Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning regression algorithms to predict automobile prices based on various vehicle specifications and characteristics.

## Problem Statement
Automobile prices depend on several factors, including manufacturer, engine size, horsepower, vehicle dimensions and fuel efficiency. This project aims to develop a predictive model that estimates automobile prices using these features.

## Objectives
- Analyze automobile dataset characteristics.
- Perform data cleaning and exploratory data analysis.
- Handle missing values and categorical variables.
- Build multiple regression models.
- Compare model performance using evaluation metrics.
- Identify the best-performing prediction model.

## Dataset Information
- Total Records: 201
- Total Columns: 26
- Independent Features: 25
- Target Variable: Price

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Algorithms
1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Support Vector Regression (SVR)

## Model Performance

| Model | R² Score |
|---|---:|
| Gradient Boosting | 0.9524 |
| Decision Tree | 0.9290 |
| Random Forest | 0.9277 |
| Linear Regression | 0.9136 |
| SVR | -0.2190 |

**Best Performing Model:** Gradient Boosting Regressor

- MAE: 1531.94
- RMSE: 2413.81
- R² Score: 0.9524
- Mean Cross-Validation R²: 0.8593

## Project Files
- `Auto_Price_Prediction_with_Report.ipynb` - Complete project notebook and report.
- `auto_imports.csv` - Automobile dataset.
- `auto_imports_names.txt` - Dataset column names.
- `automobile_price_prediction_model.pkl` - Saved ML pipeline.
- `Model_Comparison_Report.csv` - Model evaluation results.

## Conclusion
The Gradient Boosting Regressor achieved the best test-set performance among the five evaluated algorithms. The project demonstrates how Machine Learning can be applied to automobile price prediction using vehicle specifications.

## Author
Mathishreevg
