# NASA Turbofan Engine Remaining Useful Life Prediction

## Overview

This project predicts the **Remaining Useful Life (RUL)** of aircraft
turbofan engines using the NASA C-MAPSS dataset. The goal is to estimate
how many operational cycles remain before an engine fails based on
sensor readings and operating conditions.

Predictive maintenance models like this help reduce downtime and improve
safety in aviation and industrial systems.

------------------------------------------------------------------------

## Dataset

The dataset used is the **NASA Turbofan Jet Engine Degradation
Simulation Dataset (C-MAPSS)**.

Each row represents one operational cycle of an engine and contains: -
Engine unit number - Time cycle - 3 operational settings - 21 sensor
measurements

Dataset used in this project: **FD001**

### Dataset Characteristics

  Dataset   Train Engines   Test Engines   Conditions   Fault Modes
  --------- --------------- -------------- ------------ -----------------
  FD001     100             100            1            HPC degradation

------------------------------------------------------------------------

## Problem Statement

The objective is to predict **Remaining Useful Life (RUL)** for each
engine in the test dataset.

RUL represents the number of cycles an engine can continue operating
**after the last recorded cycle**.

Formula used during training:

RUL = Max Cycle of Engine - Current Cycle

To stabilize training, RUL values were capped at **125 cycles**.

------------------------------------------------------------------------

## Project Pipeline

1.  Data Loading
2.  Data Cleaning
3.  RUL Label Generation
4.  Feature Engineering
5.  Feature Scaling
6.  Model Training
7.  Evaluation
8.  Visualization

------------------------------------------------------------------------

## Feature Engineering

### Rolling Window Features

Rolling statistics were computed using a window of **10 cycles**:

-   Rolling Mean
-   Rolling Standard Deviation

These features help capture **sensor degradation trends over time**.

Example features: - T2_mean - T2_std - P30_mean - P30_std

### Sensor Baseline Normalization

Sensor values were normalized relative to the first cycle of each
engine:

sensor_value = sensor_value - initial_sensor_value

This highlights degradation patterns instead of absolute sensor values.

### Feature Scaling

All numerical features were scaled using **MinMaxScaler**.

------------------------------------------------------------------------

## Model

The final model used:

XGBoost Regressor

Parameters:

-   n_estimators = 1000
-   learning_rate = 0.03
-   max_depth = 4
-   early_stopping_rounds = 10
-   objective = reg:squarederror

XGBoost performs well on structured tabular data and captures nonlinear
relationships between sensor signals and degradation.

------------------------------------------------------------------------

## Model Performance

Evaluation Metrics:

  Metric     Score
  ---------- --------------
  R² Score   0.893
  RMSE       13.58 cycles

The model predicts remaining engine life with relatively low prediction
error.

------------------------------------------------------------------------

## Visualization

Predicted RUL values are plotted against the true RUL values for test
engines to visually compare model performance.

------------------------------------------------------------------------

## Technologies Used

-   Python
-   Pandas
-   NumPy
-   Scikit-Learn
-   XGBoost
-   Matplotlib
-   Seaborn

------------------------------------------------------------------------

## Project Structure

project/ │ ├── data/ │ ├── train_FD001.txt │ ├── test_FD001.txt │ └──
RUL_FD001.txt │ ├── notebooks/ │ └── rul_prediction.ipynb │ ├── src/ │
└── model_training.py │ ├── README.md └── requirements.txt

------------------------------------------------------------------------

## Applications

Predictive maintenance models are used in:

-   Aviation engine monitoring
-   Manufacturing systems
-   Industrial IoT platforms
-   Fleet maintenance systems

------------------------------------------------------------------------

## Reference

Saxena, A., Goebel, K., Simon, D., & Eklund, N. (2008).\
Damage Propagation Modeling for Aircraft Engine Run-to-Failure
Simulation.\
Proceedings of the International Conference on Prognostics and Health
Management (PHM).

Official dataset source:
https://ti.arc.nasa.gov/tech/dash/groups/pcoe/prognostic-data-repository/

------------------------------------------------------------------------

## Future Improvements

-   LSTM / Transformer time-series models
-   Feature importance analysis
-   Explainability using SHAP
-   Real-time prediction API
-   Predictive maintenance dashboard
