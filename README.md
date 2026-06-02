# ⚡ Energy Consumption Forecasting using Machine Learning & LSTM

Predicting appliance energy consumption using environmental sensor data, feature engineering, machine learning models, and LSTM-based time-series forecasting.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/12MY0L2Up6kb9Jr_Di-KK0rWGMssp0Jc3?usp=sharing)

---

## 📌 Project Overview

Accurate energy demand forecasting is essential for smart buildings, energy optimization, and sustainable resource management.

This project develops an end-to-end forecasting pipeline that predicts appliance energy consumption using environmental sensor measurements and weather-related features. The notebook covers data preprocessing, exploratory data analysis, feature engineering, machine learning modeling, and deep learning-based forecasting using Long Short-Term Memory (LSTM) networks.

---

## 📊 Forecast Results

### Actual vs Predicted Energy Consumption

![Actual vs Predicted](actual_vs_predicted.png)

The LSTM model learns temporal consumption patterns from historical observations and generates forecasts that closely follow the true energy usage trends.

---

## 🎯 Objectives

- Analyze energy consumption patterns.
- Engineer time-series features from historical data.
- Compare multiple machine learning approaches.
- Build and train an LSTM forecasting model.
- Evaluate forecasting performance using regression metrics.

---

## 📂 Dataset

The project uses the **Appliances Energy Prediction Dataset**, containing:

### Environmental Features

- Indoor Temperature Sensors (T1–T9)
- Indoor Humidity Sensors (RH_1–RH_9)
- Outdoor Temperature
- Outdoor Humidity
- Wind Speed
- Atmospheric Pressure
- Visibility
- Dew Point

### Target Variable

- Appliance Energy Consumption (Wh)

---

## 🔬 Methodology

### 1. Data Preprocessing

- Datetime handling
- Missing value verification
- Data cleaning
- Feature scaling

### 2. Exploratory Data Analysis

- Consumption trends
- Distribution analysis
- Correlation analysis
- Feature relationships

### 3. Feature Engineering

- Time-based features
- Lag variables
- Rolling statistics
- Cyclical encoding

### 4. Machine Learning Models

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

### 5. Deep Learning Model

#### Long Short-Term Memory (LSTM)

The LSTM network captures temporal dependencies within historical energy consumption data and forecasts future energy demand patterns.

---

## 📈 Evaluation Metrics

Model performance is evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help compare traditional machine learning models against deep learning approaches for energy forecasting.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- TensorFlow / Keras

---

## 🚀 Run the Notebook

### Open in Google Colab

https://colab.research.google.com/drive/12MY0L2Up6kb9Jr_Di-KK0rWGMssp0Jc3?usp=sharing

### Clone Repository

```bash
git clone https://github.com/dadhichmohak/energy-consumption-forecasting-lstm.git
cd energy-consumption-forecasting-lstm
```

Open:

```bash
Energy_Consumption_Forecasting_V2.ipynb
```

---

## 📁 Repository Structure

```text
.
├── Energy_Consumption_Forecasting_V2.ipynb
├── actual_vs_predicted.png
└── README.md
```

---

## 🔮 Future Improvements

- Multi-step forecasting
- Transformer-based architectures
- Real-time energy prediction
- Explainable AI using SHAP
- Interactive Streamlit dashboard deployment

---

## 👨‍💻 Author

**Mohak Dadhich**

Chemical Engineering Undergraduate  
Machine Learning • AI • Time-Series Forecasting

GitHub: https://github.com/dadhichmohak