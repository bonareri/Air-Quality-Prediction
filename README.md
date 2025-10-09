# Air Quality Forecasting using Time Series Machine Learning Models

## Project Overview

This project focuses on **forecasting air quality levels** using historical atmospheric and environmental data from **Beijing (2013–2017)**.  
The goal is to build and evaluate machine learning and time series models capable of predicting key pollutants such as **PM2.5, PM10, SO2, NO2, CO,** and **O3**.

By completing this project, I gained hands-on experience in **time series forecasting**, **data preprocessing**, **feature engineering**, **model selection**, and **performance evaluation** for real-world environmental prediction tasks.

## Objective

The objective of this project is to:

- Develop a model that predicts future air quality levels based on historical data.  
- Explore multiple machine learning and deep learning approaches for time series forecasting.  
- Understand the impact of meteorological and temporal factors on air pollution levels.

## Dataset Description

The dataset contains **hourly atmospheric measurements** collected from **12 cities in Beijing** between **March 1, 2013, and February 28, 2017**.

### **Target Variables**
- PM2.5 (Particulate Matter ≤ 2.5μm)
- PM10 (Particulate Matter ≤ 10μm)
- SO2 (Sulfur Dioxide)
- NO2 (Nitrogen Dioxide)
- CO (Carbon Monoxide)
- O3 (Ozone)

### **Features**
- Temperature (°C)  
- Pressure (hPa)  
- Dew Point Temperature (°C)  
- Rainfall (mm)  
- Wind Speed (m/s)  
- Wind Direction (°)  
- Time-related variables (hour, day, month, season, weekday/weekend)

## Data Preprocessing

To ensure high data quality:

- Handled **missing values** using interpolation and forward-fill methods.  
- Removed or capped **outliers** using z-scores and domain-specific thresholds.  
- Aggregated hourly data into **daily averages** for better temporal stability.  
- Split data into **training (2013–2016)** and **testing (2017)** sets to preserve temporal order.  

## Feature Engineering

Key engineered features include:

- **Lag features** (previous day/week pollutant values)  
- **Rolling window statistics** (moving averages and standard deviations)  
- **Time-based indicators** (hour of day, day of week, month, season)  
- **Meteorological variables** integrated as covariates  
- Optional: **External indicators** (e.g., holidays, industrial activity periods)

## Model Development

The following models were explored and compared:

| Model | Type | Description |
|-------|------|--------------|
| **ARIMA / SARIMA** | Statistical | Captures linear temporal dependencies and seasonality |
| **Prophet** | Additive model | Handles seasonality, trends, and holidays |
| **LSTM (Long Short-Term Memory)** | Deep Learning | Captures long-term sequential dependencies in time series data |

Each model was trained and tuned using the training data, and evaluated on unseen test data.

## Evaluation Metrics

Model performance was assessed using:

- **RMSE (Root Mean Squared Error)**
- **MAE (Mean Absolute Error)**
- **R² Score**
- **Visualization of Actual vs Predicted values**

## Results & Visualization

Key findings include:

- LSTM outperformed traditional models in capturing nonlinear temporal dependencies.  
- Prophet handled seasonality effectively but was less sensitive to short-term fluctuations.  
- Visualizations show strong seasonal pollution patterns, especially in winter months.  

**Example Visualizations:**
- Pollutant trends over time  
- Predicted vs. Actual pollutant levels  
- Seasonal decomposition plots  

## Insights

- Air quality levels show **strong seasonal variation**, with higher pollution in winter.  
- **Meteorological factors** (temperature, wind speed, and pressure) significantly affect pollutant concentrations.  
- Machine learning models can effectively forecast short-term pollution trends, aiding in early warning systems.

## Tools & Technologies

- **Languages:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, TensorFlow/Keras, Statsmodels, Prophet, Matplotlib, Seaborn  
- **Environment:** Jupyter Notebook / Google Colab  
