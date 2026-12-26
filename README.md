# Stock Prediction & Forecasting

A Flask web application for exploring stock market data, generating forecasts, and reviewing technical indicators. Historical and quote data are retrieved from Yahoo Finance. Forecasts and visualizations are provided for learning and analysis; they are not investment advice.

## Features

- User registration and login
- Dashboard with market indices, top movers, and sector performance
- Stock search, company information, and historical price charts
- Forecasts with ARIMA and Random Forest, with model comparison
- Technical visualizations including candlesticks, RSI, MACD, Bollinger Bands, volume, returns, and correlations
- Trending stocks, including gainers, losers, and most active stocks
- Optional Gemini-powered chatbot for stock and market questions

## Requirements

- Python 3.10 or newer
- Internet access for Yahoo Finance data
- A Gemini API key for chatbot features (optional)

## Setup

1. Clone the repository and enter the project directory.
2. Create and activate a virtual environment:

   **Windows PowerShell**

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS / Linux**

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env`. Set `SECRET_KEY` to a unique value. To enable the chatbot, set `GEMINI_API_KEY` to your own key. Keep `.env` private and never commit it.

   **Windows PowerShell**

   ```powershell
   Copy-Item .env.example .env
   ```

   **macOS / Linux**

   ```bash
   cp .env.example .env
   ```

## Run locally

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000). The home page redirects to login. The SQLite database is initialized when the app starts.

## Notes

- The app requests stock data from Yahoo Finance; availability and ticker formats depend on that provider.
- Forecasts are estimates based on historical data and can be inaccurate. Do not use them as financial advice.
- Set a strong `SECRET_KEY` and configure production-grade hosting before deploying the app publicly.
