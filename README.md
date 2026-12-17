# Flight Price Prediction

A Machine Learning project that analyzes historical flight data and predicts flight ticket prices using regression algorithms.

## Project Overview

Flight prices vary based on several factors, such as airline, source, destination, journey date, departure time, arrival time, flight duration, and number of stops.

The objective of this project is to analyze historical flight data and build a machine learning model that predicts flight ticket prices.

- **Project:** PRCP-1025 – Flight Price Prediction
- **Domain:** Travel / Aviation
- **Problem Type:** Supervised Machine Learning – Regression
- **Target Variable:** Price

## Project Objectives

1. Perform Exploratory Data Analysis (EDA).
2. Clean and preprocess the dataset.
3. Perform feature engineering and feature selection.
4. Train and compare multiple regression models.
5. Perform cross-validation and hyperparameter tuning.
6. Evaluate the final model using appropriate regression metrics.
7. Save the trained model for future predictions.

## Dataset Description

The dataset contains historical flight information with the following features:

- Airline
- Date_of_Journey
- Source
- Destination
- Route
- Dep_Time
- Arrival_Time
- Duration
- Total_Stops
- Additional_Info
- Price

The target variable is `Price`, which represents the flight ticket price.

## Project Workflow

### 1. Data Cleaning

- Checked missing values.
- Removed incomplete records.
- Identified and removed 220 duplicate records.
- Prepared the cleaned dataset for analysis.

### 2. Exploratory Data Analysis (EDA)

Performed analysis to understand the relationship between flight prices and different features.

The analysis included:

- Airline-wise price distribution.
- Source and destination analysis.
- Price variation based on total stops.
- Additional information analysis.
- Monthly flight price analysis.
- Departure and arrival time analysis.
- Flight duration analysis.
- Numerical feature correlation.

### 3. Feature Engineering

Created meaningful features from existing columns to improve model performance.

The engineered features include:

- Journey_Day
- Journey_Month
- Journey_DayOfWeek
- Departure_Minutes
- Arrival_Minutes
- Duration_Minutes
- Stops_Numeric

The final modeling dataset contains 11 selected features:

**Numerical Features:**
- Journey_Day
- Journey_Month
- Duration_Minutes
- Journey_DayOfWeek
- Departure_Minutes
- Arrival_Minutes
- Stops_Numeric

**Categorical Features:**
- Airline
- Source
- Destination
- Additional_Info

### 4. Data Preprocessing

Used Scikit-learn pipelines and ColumnTransformer.

**Numerical preprocessing:**
- Median imputation.
- Standard scaling.

**Categorical preprocessing:**
- Most frequent value imputation.
- One-Hot Encoding.

### 5. Model Building

Trained and compared four regression algorithms:

1. Linear Regression
2. Random Forest Regressor
3. Gradient Boosting Regressor
4. Extra Trees Regressor

### 6. Cross-Validation and Hyperparameter Tuning

- Applied 5-fold cross-validation.
- Used GridSearchCV for hyperparameter tuning.
- Compared baseline and tuned models.
- Selected the model with the lowest cross-validation RMSE.

## Model Comparison

The following table shows the cross-validation RMSE of the evaluated models.

| Model | CV RMSE |
|---|---:|
| Extra Trees (Tuned) | 1585.26 |
| Random Forest (Baseline) | 1610.76 |
| Random Forest (Tuned) | 1610.76 |
| Extra Trees (Baseline) | 1649.23 |
| Gradient Boosting (Tuned) | 1841.83 |
| Gradient Boosting (Baseline) | 2093.91 |
| Linear Regression (Baseline) | 2556.34 |

The tuned Extra Trees Regressor achieved the lowest cross-validation RMSE and was selected as the final model.

## Final Model Evaluation

The selected model was evaluated using the unseen test dataset.

| Evaluation Metric | Result |
|---|---:|
| MAE | 724.50 |
| RMSE | 1592.04 |
| R² Score | 0.8784 |

**Interpretation:**

- MAE of 724.50 indicates an average absolute prediction error of approximately 724.50 price units.
- RMSE of 1592.04 indicates the magnitude of prediction errors, with greater penalty for larger errors.
- R² Score of 0.8784 indicates that the model explains approximately 87.84% of the variation in flight prices on the test dataset.

## Model Analysis

The project includes:

- Actual vs Predicted Price visualization.
- Residual Distribution Analysis.
- Residuals vs Predicted Price visualization.
- Feature Importance Analysis.
- Actual and Predicted Price comparison.
- Absolute Prediction Error Analysis.

## Challenges Faced

1. Handling missing values and duplicate records.
2. Converting date, time, and duration columns into useful numerical features.
3. Encoding categorical variables.
4. Identifying and removing redundant features.
5. Comparing multiple regression algorithms.
6. Performing hyperparameter tuning.
7. Understanding and analyzing prediction errors.

## Recommendations

1. Use historical flight prices to support pricing analysis.
2. Include booking lead time and seasonal demand information when available.
3. Retrain the model periodically using recent flight data.
4. Evaluate model performance across different airlines and routes.
5. Validate predictions using recent real-world flight data before production deployment.

## Project Limitations

1. The model uses historical flight data and may not reflect current market conditions.
2. Flight prices change dynamically depending on demand and availability.
3. Booking lead time is not available in the dataset.
4. Model performance may vary across airlines, routes, and travel periods.
5. Predictions are estimates and cannot guarantee actual future ticket prices.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Machine Learning
- Git and GitHub

## Project Structure

```text
Flight-Price-Prediction/
│
├── Flight_Price_Prediction_Cleaned.ipynb
├── Flight_Fare.xlsx
├── flight_price_prediction_model.pkl
├── flight_price_prediction_results.csv
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Upload or provide the dataset `Flight_Fare.xlsx`.
5. Run the notebook cells from beginning to end.
6. The notebook generates the trained model and prediction results.

### Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib openpyxl
```

## Future Improvements

- Include booking lead time and additional demand-related features.
- Test the model using more recent flight-price datasets.
- Explore additional regression algorithms.
- Perform further hyperparameter optimization.
- Develop a web application for interactive flight price prediction.

## Conclusion

This project demonstrates an end-to-end machine learning workflow for flight price prediction, including data cleaning, exploratory data analysis, feature engineering, preprocessing, model training, cross-validation, hyperparameter tuning, and final evaluation.

The tuned Extra Trees Regressor achieved a test MAE of 724.50, RMSE of 1592.04, and R² score of 0.8784.

Based on the evaluated models, Extra Trees Regressor was selected as the best candidate for further testing and potential production deployment.

Further validation using recent real-world flight data is recommended before production use.

---

**Project Category:** Machine Learning | Regression | Data Science
