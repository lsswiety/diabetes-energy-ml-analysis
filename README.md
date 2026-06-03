# Machine Learning for Diabetes Detection and Glucose Prediction

## Project Overview
This project explores three distinct machine learning paradigms (Classification, Regression, and Time-Series Forecasting) applied to health and energy management scenarios. The work transitions from static clinical diagnosis to dynamic temporal modeling.

## Project Structure

### Phase 1: Diabetes Classification (Diagnosis)
- **Objective:** Distinguish between diabetic and non-diabetic patients using physiological features.
- **Dataset:** Pima Indians Diabetes Dataset consisting of 768 female patients.
- **Key Approach:** Implemented Logistic Regression and Random Forest. Extensive Exploratory Data Analysis (EDA) was used to handle missing values and class imbalance.
- **Result:** Random Forest achieved **78% accuracy** and a high **recall (82%)** , with an **AUC-ROC of 0.84**.

### Phase 2: Blood Glucose Regression (Level Estimation)
- **Objective:** Estimate exact Blood Glucose concentration as a continuous variable based on features like BMI, Age, and Insulin.
- **Key Approach:** Compared Linear Regression, Decision Tree, and Random Forest Regressors.
- **Result:** Gradient Boosting Regressor was the top performer, achieving an **RMSE of 18.2 mg/dL**.

### Phase 3: Time-Series Forecasting (Dynamic Monitoring)
- **Objective:** Forecast future glucose trajectories to enable proactive management and leverage historical patterns to forecast energy demand.
- **Dataset:** Synthetic Continuous Glucose Monitoring (CGM) and Appliance Energy forecasting data.
- **Key Approach:** Utilized Recurrent Neural Networks (RNN), specifically **Bidirectional LSTM (Bi-LSTM)** with an optimal sliding window of 10-time steps.
- **Result:** The Bi-LSTM model reduced error by **12%** compared to standard RNNs, achieving an **MAE of 0.045**.

## Technical Implementations

### Preprocessing Highlights
- **Median Imputation:** Replaced biologically impossible zero values in columns like BMI or Blood Pressure with median values.
- **Outlier Handling:** Capped extreme Insulin outliers (values > 600 μU/mL) using the Interquartile Range (IQR) method to stabilize the regressor.
- **Standardization:** Applied `StandardScaler` to transform all numerical features so that features with large ranges did not dominate the objective function.
- **Stationarity:** Confirmed temporal data stability using the Augmented Dickey-Fuller (ADF) test, where a p-value < 0.05 confirmed stationarity.

### Model Optimization
- **GridSearchCV:** Used for exhaustive parameter searching to find configurations that maximized performance scores in Phase 1 and Ridge Regression in Phase 2.
- **RandomizedSearchCV:** Employed for efficient sampling of high-dimensional parameter spaces for ensemble models like Random Forest and Gradient Boosting.
- **Early Stopping:** Implemented a callback to monitor validation loss, terminating training if no improvement was seen for 3 consecutive epochs.

## Performance Summary Table

| Phase | Model | Metric | Significance |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Random Forest | AUC: 0.84 | High diagnostic discriminative power |
| **Phase 2** | Gradient Boosting | RMSE: 18.2 | Low error for clinical glucose prediction |
| **Phase 3** | Bi-LSTM | MAE: 0.045 | Superior capture of sequential energy trends |
