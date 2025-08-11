# Stock Price Trend Prediction

This project uses a trained deep learning model to predict stock prices and evaluate the trend accuracy over a given period. The model predicts the stock's closing price, and the trend accuracy is calculated by comparing the predicted price trend (up or down) with the actual trend.

## Features

- **Stock Data Retrieval**: Fetches historical stock data using [Yahoo Finance](https://pypi.org/project/yfinance/).
- **Sliding Window Prediction**: Generates predictions for stock prices using a rolling window of past data.
- **Trend Accuracy Calculation**: Compares predicted trends with actual trends to compute accuracy.

## Requirements

- Python 3.8 or higher
- Required Python packages:
  - `tensorflow`
  - `numpy`
  - `pandas`
  - `scikit-learn`
  - `yfinance`

Install the required packages using pip:

```bash
pip install tensorflow numpy pandas scikit-learn yfinance