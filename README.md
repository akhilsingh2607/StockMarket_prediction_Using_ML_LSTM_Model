# StockMarket_prediction_Using_ML_LSTM_Model
Stock Market Prediction using LSTM (Deep Learning)

This project uses Long Short-Term Memory (LSTM) neural networks to predict future stock prices based on historical data.
The model is trained using Tata Consumer Products (TATACONSUM.BO) stock data from 2015–2025 and aims to forecast the next-day closing price.

🚀 Features

Fetches 10 years of stock data from Yahoo Finance using yfinance

Uses LSTM (RNN) architecture to capture time-series patterns

Calculates and visualizes 50-day and 200-day moving averages

Implements MinMax scaling for better model performance

Predicts next-day closing price

Evaluates model accuracy using RMSE (Root Mean Squared Error)

Provides visual comparison between real and predicted prices

🧠 Tech Stack

Language: Python

Libraries:
numpy, pandas, matplotlib, seaborn,
yfinance, tensorflow, sklearn

🧩 Model Architecture
LSTM (50 units, return_sequences=True)
Dropout (0.2)
LSTM (50 units, return_sequences=False)
Dropout (0.2)
Dense (25)
Dense (1)


Loss Function: Mean Squared Error (MSE)
Optimizer: Adam
Epochs: 20
Batch Size: 64

📊 Results

RMSE: 32.95

Predicted Next Day Close Price: ₹1108.31

Model shows strong learning ability and captures overall stock trends effectively.
