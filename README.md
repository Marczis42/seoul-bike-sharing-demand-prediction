# Seoul Bike Sharing Demand Prediction

## Project Overview
Bike-sharing systems have become increasingly important in urban environments as a sustainable and efficient mode of transportation. Accurately predicting bike demand is essential for optimizing resource allocation, such as bike redistribution and maintenance.

This project uses the Seoul Bike Sharing Demand dataset, which contains hourly records of the number of rented bikes along with weather conditions and time-related features.

The objective of this project is to build a model that can predict bike rental demand based on these features. Additionally, the project aims to compare the performance of classical statistical time series models (such as ARIMA) with a supervised machine learning algorithm (Random Forest) to determine which approach provides better predictive accuracy on this dataset.

Target variable: **`Rented Bike Count`** (hourly rentals)

* **Dataset Source:** [UCI Machine Learning Repository - Seoul Bike Sharing Demand](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand)

---

## Tech Stack & Libraries
* **Language:** R
* **Data Manipulation & Visualization:** `tidyverse`, `dplyr`, `readr`, `ggplot2`, `corrplot`
* **Time Series Modeling:** `forecast`, `vars`, `zoo`, `lubridate`
* **Machine Learning Framework:** `tidymodels`

---

## Models Compared
* **Statistical Time Series:**
  * ARIMA
  * SARIMA
  * Vector Autoregression (VAR)
* **Machine Learning:**
  * Random Forest Regressor (Non-linear interactions, weather sensitivities)

---

## Key Results

(two-month forecast)

| Model | RMSE | MAE | R² |
| :--- | :---: | :---: | :---: |
| **Random Forest** | *193.7* | *136.5* | *0.88* |

(one-week forecast)

| Model | RMSE | MAE | MAPE |
| :--- | :---: | :---: | :---: |
| **SARIMA** | *265.1* | *128.1* | *101.5* |

> **Key Takeaway:** While the SARIMA model was able to accurately capture the daily pattern of bike demand and performed very well for typical weekdays, it struggled to correctly estimate demand during weekends. In contrast, the Random Forest model, despite not being a time series–specific approach, provided more consistent and accurate predictions over a one-week horizon.
