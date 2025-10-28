Toyota Corolla Price Prediction

Overview

This project aims to build and evaluate multiple regression models to predict the price of Toyota Corolla vehicles based on various features such as mileage (KM), engine specifications, fuel type, and more. The goal is to identify the most accurate and reliable model for estimating car prices, which can be used for valuation, resale analysis, or market insights.

Dataset

The dataset contains detailed information about Toyota Corolla listings, including:

Price

KM (mileage)

Fuel Type

HP (horsepower)

Weight

Transmission Type

Other relevant features

The dataset was cleaned to remove duplicates, outliers, and inconsistencies. Categorical variables were encoded, and numerical features were normalized to ensure uniform scaling across models.

Models Used

Five regression models were trained and evaluated:

Linear Regression

Decision Tree Regressor

Polynomial Regression (degree 2)

Support Vector Regression (SVR)

Random Forest Regressor

Evaluation Metrics

Each model was assessed using:

R² Score: Measures how well the model explains the variance in the target variable.

RMSE (Root Mean Squared Error): Indicates the average prediction error in the same unit as the target.

<img width="441" height="319" alt="image" src="https://github.com/user-attachments/assets/182e8538-a596-4b83-9ab6-d2efe70e528b" />

Conclusion

Linear Regression provided the best balance between accuracy and stability, with a high R² score and low RMSE. Although Random Forest achieved the highest R² score, its RMSE was excessively large, indicating unreliable predictions. SVR underperformed significantly and was not suitable for this dataset.


Next Steps

Hyperparameter tuning for Random Forest and Decision Tree

Cross-validation for robust model evaluation

Feature importance analysis to refine predictors

Deployment of the best-performing model via a web interface or API

Requirements

Python 3.x

pandas

scikit-learn

matplotlib

seaborn

Project Overview: **https://drive.google.com/file/d/1OYZXeAwsKff5YC1bVjp0a2LMG1Yh_t0x/view?usp=sharing**

Author

Atinuke Towoju
