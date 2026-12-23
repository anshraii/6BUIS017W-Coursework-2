# Microsoft stock price forecasting

6BUIS017W · Coursework 2

The notebook compares linear regression and random forest with the previous closing price as a benchmark. It uses 2021–2024 for training and 2025 for testing.

## Run in Google Colab

1. Open MSFT_Forecast.ipynb.
2. Upload MSFT.csv to the Files panel.
3. Select Runtime → Run all.

Source: [Yahoo Finance](https://finance.yahoo.com/quote/MSFT/history/), downloaded via yfinance on 20 December 2026. The last three months of 2020 initialise the moving averages and RSI.

Reference environment for the report: Python 3.12.16, pandas 3.1.2, NumPy 2.3.5, scikit-learn 1.8.0, Matplotlib 3.10.8 and pandas_market_calendars 5.7.2. The Colab run used its own environment.

Based on the module seminars with AI assistance for coding and testing.
