# ⏱️ Food Delivery Time Prediction

## Overview

This project focuses on building and comparing robust machine learning models to accurately **predict the estimated time of arrival (ETA)** for food delivery orders. Accurate predictions are crucial for optimizing logistics, enhancing customer satisfaction, and improving operational efficiency for food delivery platforms.

The core of this project involves a comprehensive machine learning approach, starting with **regression** to predict the continuous time value, and then transitioning to a novel **regression-to-classification** strategy to determine if a delivery will be "on-time" (within a predetermined category) or "late."

-----

## Key Features & Methodology

The project follows a five-stage approach, comparing different modeling strategies and optimization techniques:

### 1\. Data Preprocessing & Feature Engineering

  * **Data Splitting:** Data was separated into 80% training and 20% testing sets.
  * **Missing Value Handling:** Missing values were identified and dropped/replaced.
  * **Categorical Encoding:** Features like `Traffic_Level`, `weather_description`, `Type_of_order`, and `Type_of_vehicle` were converted into numerical representations (ordinal mapping).
  * **Feature Scaling:** Numerical features were normalized using **StandardScaler** to prepare data for distance-based models.

### 2\. Regression Modeling

The project first tackled the problem as a standard **regression** task to predict the continuous delivery time (`TARGET`).

  * **Models:** **Linear Regression (OLS)**, **Random Forest Regressor**, and **Gradient Boosting Regressor** were trained.
  * **Metrics:** Performance was evaluated using **Mean Absolute Error (MAE)**, **Root Mean Square Error (RMSE)**, and the **R² Score**.
  * **Statistical Analysis:** Confidence intervals (95%) were calculated for the Linear Regression model using `statsmodels`.

### 3\. Ensemble Methods

To improve prediction accuracy and stability, advanced **ensemble techniques** were implemented:

  * **Bagging:** Applied using the **Random Forest** model.
  * **Boosting:** Applied using the **Gradient Boosting** model.
  * **Stacking:** A final **Stacking Regressor** combined predictions from multiple base models for superior performance.

### 4\. Regression-to-Classification Transformation

The continuous target variable was transformed to a categorical one to frame the problem as a **classification** task (e.g., predicting delivery tier/lateness).

  * **Discretization:** The continuous delivery time was converted into discrete bins using **Equal-width binning**.
  * **Classifiers:** **Logistic Regression**, **Decision Tree**, and **XGBoost Classifier** were trained on the binned data.
  * **Classification Metrics:** Models were evaluated using **Accuracy, Precision, Recall, F1-score**, and the **Confusion Matrix**.

### 5\. Optimization and Comparison

  * **Hyperparameter Tuning:** **GridSearchCV** was used to optimize the best-performing classifier.
  * **Comparative Analysis:** Final results from the best regression model and the best optimized classifier were compared to determine the most effective solution approach.

