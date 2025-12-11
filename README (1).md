# Solar Power Consumption Analysis & Forecasting

This repository contains the Jupyter Notebook **ML.ipynb**, which performs data preprocessing, exploratory analysis, and time‑series modeling for solar power consumption data.

## 📌 Project Overview
The dataset consists of solar power consumption readings indexed by timestamps. The notebook processes the data, analyzes trends, and prepares it for machine learning workflows such as forecasting or anomaly detection.

## 🔍 Key Steps Performed
- **Data Loading & Cleaning**
  - Reading CSV data
  - Converting `TIMESTAMP` into a proper datetime index
  - Dropping unnecessary columns
  - Checking dataset structure and null values

- **Exploratory Data Analysis**
  - Displaying sample rows
  - Understanding data distribution
  - Viewing time‑series patterns

- **Feature Engineering**
  - Working with datetime features
  - Preparing the series for ML-ready formats

- **Modeling Setup**
  - Preparing ground for forecasting models (ARIMA, LSTM, etc.)

## 📁 File Structure
```
ML.ipynb         # Main Jupyter Notebook for analysis
README.md        # Project documentation
```

## 🚀 How to Run
1. Install dependencies:
   ```
   pip install pandas numpy matplotlib scikit-learn
   ```
2. Open the notebook:
   ```
   jupyter notebook ML.ipynb
   ```

## 📊 Dataset
- Contains **~290k+ time-series records**
- Main feature: `Solar_Power_Consumption(Kw)`
- Indexed by timestamp

## 📈 Future Improvements
- Add forecasting models (LSTM/Prophet/ARIMA)
- Build a dashboard for real‑time visualization
- Add anomaly detection


