# Wave Height Predictor

Predicts ocean wave height using time-series data from NOAA Buoy Station 46221 (Santa Monica, CA).

## Results
| Model | RMSE | R² Score |
|-------|------|----------|
| Linear Regression | 0.0713 m | 0.9763 |
| Random Forest | 0.0768 m | 0.9726 |

## Dataset
- Source: NOAA National Data Buoy Center
- Station: 46221 (Santa Monica Basin)
- Period: Jan 2023 – Dec 2023
- Frequency: 30-minute intervals (17,484 readings)

## Features Used
- Lag features: WVHT at t-30min, t-1hr, t-3hr, t-6hr
- Temporal: hour, month, day of year

## Tech Stack
Python, Pandas, NumPy, Scikit-learn, Matplotlib

![Prediction Plot](wave_prediction_comparison.png)
