# Stock Price Prediction using Support Vector Machines (SVM)

This repository contains a Machine Learning project that utilizes **Support Vector Regression (SVR)** to predict future stock prices. The model is trained on historical stock data to identify patterns and forecast price movements for the upcoming days.

## 🚀 Project Overview
The project implements a time-series forecasting approach using a Support Vector Machine with a linear kernel. It includes data preprocessing, model training, and a prediction pipeline that generates a 5-day forecast.

### Key Features:
* **Predictive Model:** Support Vector Regressor (SVR) optimized for time-series data.
* **Data Scalability:** Features are normalized using `StandardScaler` to ensure optimal model performance.
* **Forecasting:** Capability to predict stock prices for the next 5 days.

## 📁 Repository Structure
* [cite_start]`stock_price_prediction_using_SVM.ipynb`: The main Jupyter Notebook containing the data analysis, feature engineering, and model training code[cite: 5].
* [cite_start]`stock_data.csv`: Historical dataset containing stock price records from 2020[cite: 5].
* `best_svr_model.joblib`: The final trained SVR model saved for production use.
* `scaler_X.joblib`: The fitted scaler for input features (Stock Lags).
* `scaler_y.joblib`: The fitted scaler for the target price.

## 📊 Dataset Details
[cite_start]The model uses a dataset consisting of multiple stock price features[cite: 4]:
* **Features:** Lagged versions of stock prices (e.g., Lag_1, Lag_2, Lag_3).
* **Target:** The adjusted closing price for the next trading day.

## 🛠️ How to Use
1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/YourUsername/Stock-Price-Prediction-SVM.git](https://github.com/YourUsername/Stock-Price-Prediction-SVM.git)
    ```
2.  **Install Dependencies:**
    Ensure you have `pandas`, `scikit-learn`, and `joblib` installed.
3.  **Run the Notebook:**
    [cite_start]Open `stock_price_prediction_using_SVM.ipynb` in Google Colab or Jupyter to see the full training and prediction process[cite: 5].
4.  **Make Predictions:**
    Load the `.joblib` files in your Python script to predict prices for new data without retraining the model.

## 📈 Results
The current model has been tested to predict prices for a 5-day window. Example output:
* Day 1: ~93.89
* Day 2: ~94.19
* Day 3: ~94.16
[cite_start]...and so on[cite: 5].

