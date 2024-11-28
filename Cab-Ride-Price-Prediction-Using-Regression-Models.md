## Introduction

Predicting the price of cab rides is essential for both customers and service providers to manage expectations and optimize operations. This project focuses on developing and comparing various regression models to accurately predict cab ride prices based on historical data. By analyzing factors such as time of day, cab type, and ride characteristics, we aim to identify the most effective model for price prediction.

---

## Dataset Overview

The dataset used in this project, **`cab_rides.csv`**, contains detailed information about cab rides, including:

- **Time Stamp**: The date and time when the ride was requested.
- **Cab Type**: The type of cab service (e.g., Uber, Lyft).
- **Ride Name**: Specific service within the cab type (e.g., UberX, Lyft Lux).
- **Price**: The actual price of the ride.
- **Additional Features**: Other relevant attributes such as source and destination locations.

---

## Regression Models Explored

We evaluated six different regression models to predict cab ride prices:

1. **Lasso Regression**
2. **Ridge Regression**
3. **K-Nearest Neighbors (KNN)**
4. **Random Forest Regressor**
5. **Gradient Boosting Regressor**
6. **XGBoost Regressor**

### 1. Lasso Regression

- **Description**: Lasso (Least Absolute Shrinkage and Selection Operator) Regression is a linear model that uses L1 regularization to prevent overfitting by penalizing the absolute size of the coefficients.
- **Purpose**: Useful for feature selection by shrinking less important feature coefficients to zero.

### 2. Ridge Regression

- **Description**: Ridge Regression is a linear model similar to Lasso but uses L2 regularization, penalizing the square of the coefficients.
- **Purpose**: Addresses multicollinearity and overfitting without eliminating coefficients entirely.

### 3. K-Nearest Neighbors (KNN)

- **Description**: A non-parametric model that predicts the target value based on the average of the nearest K neighbors in the feature space.
- **Purpose**: Captures local patterns in the data without making strong assumptions about the underlying distribution.

### 4. Random Forest Regressor

- **Description**: An ensemble model that builds multiple decision trees and merges them to get more accurate and stable predictions.
- **Purpose**: Reduces overfitting and improves generalization by averaging the results of individual trees.

### 5. Gradient Boosting Regressor

- **Description**: An ensemble technique that builds trees sequentially, each trying to correct the errors of the previous one.
- **Purpose**: Focuses on optimizing loss function, resulting in high predictive accuracy.

### 6. XGBoost Regressor

- **Description**: An optimized implementation of gradient boosting that is designed for performance and speed.
- **Purpose**: Provides advanced regularization and parallel computation, leading to improved model performance.

---

## Model Evaluation Metrics

To assess the performance of each model, we used the following metrics:

- **Root Mean Squared Error (RMSE)**: Measures the average magnitude of the errors between predicted and actual values.
- **Mean Absolute Error (MAE)**: The average absolute difference between predicted and actual values.
- **Coefficient of Determination (R²)**: Indicates the proportion of the variance in the dependent variable that is predictable from the independent variables.

---

## Results and Analysis

### Summary of Model Performance

| **Model**              | **RMSE** | **MAE**  | **R² Score** |
|------------------------|----------|----------|--------------|
| Lasso Regression       | 22.5011  | 19.2491  | -4.8075      |
| Ridge Regression       | 22.3114  | 19.0695  | -4.7100      |
| K-Nearest Neighbors    | 5.6784   | 4.0225   | 0.6301       |
| Random Forest Regressor| 2.6209   | 1.4422   | 0.9212       |
| Gradient Boosting Regressor | **2.5678** | **1.4113** | **0.9244** |
| XGBoost Regressor      | 2.5879   | 1.4243   | 0.9232       |


#### R square VS Models

<img width="841" alt="R2 vs models" src="https://github.com/user-attachments/assets/07048944-1a15-450d-afc5-1bb560c5c640">


#### MAE VS Models


<img width="838" alt="MAE vs models" src="https://github.com/user-attachments/assets/062e3088-8130-4634-9519-2f8caf785b1f">


#### RMSE VS Models


<img width="843" alt="RMSE vs models" src="https://github.com/user-attachments/assets/7cfd1960-2234-4761-ae72-18532c2d81dd">


### Interpretation of Results

#### Linear Models (Lasso and Ridge Regression)

- **Performance**: Both models showed poor performance with high RMSE and negative R² scores.
- **Explanation**: The negative R² indicates that the models perform worse than a horizontal line (mean of the target variable). This suggests that linear models are insufficient for capturing the complexity of the data.

#### K-Nearest Neighbors (KNN)

- **Performance**: Moderate RMSE and R² score.
- **Explanation**: KNN can capture non-linear relationships but may struggle with high-dimensional data or when the number of features is large.

#### Ensemble Methods (Random Forest, Gradient Boosting, XGBoost)

- **Performance**: All three models performed exceptionally well, with low RMSE and high R² scores above 0.92.
- **Explanation**:
  - **Random Forest** reduces variance through averaging multiple decision trees.
  - **Gradient Boosting** focuses on correcting errors from previous models, leading to better performance.
  - **XGBoost** enhances gradient boosting with advanced regularization and efficient computation.

### Best Model: Gradient Boosting Regressor

- **RMSE**: 2.5678
- **MAE**: 1.4113
- **R² Score**: 0.9244
- **Analysis**: The Gradient Boosting Regressor slightly outperformed the other models, making it the best choice for this prediction task.

---

## Factors Influencing Model Performance

- **Feature Engineering**: Incorporating time-based features (e.g., time periods, weekend indicators) helped the models capture temporal patterns in pricing.
- **Handling Categorical Variables**: One-hot encoding of categorical features like cab type and ride name allowed models to understand categorical differences.
- **Model Complexity**: Ensemble methods can model complex, non-linear relationships better than linear models.

---

## Conclusion

The project successfully identified the Gradient Boosting Regressor as the most effective model for predicting cab ride prices. This model's ability to handle complex patterns and interactions between features resulted in superior performance.

### Key Takeaways

- **Ensemble Methods Excel**: Models like Gradient Boosting and Random Forest are powerful for regression tasks involving complex data.
- **Importance of Data Preprocessing**: Proper handling of timestamps, categorical variables, and missing values is crucial for model performance.
- **Limitations of Linear Models**: Linear regression techniques may not be suitable for datasets with non-linear relationships and complex interactions.

---

## Future Work

- **Hyperparameter Tuning**: Further fine-tuning of model parameters could yield even better performance.
- **Real-Time Prediction**: Deploy the model for real-time price prediction in a production environment.
- **Exploring Other Deep Learning Models**: Consider other advanced models like neural networks for potential improvements.

