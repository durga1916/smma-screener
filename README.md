# SMMA Screener

Live NSE stock screener with SMMA crossover detection and XGBoost ML predictions.

## Features

* **Live Market Scanning**: Scans 2,400+ NSE stocks in real time during trading hours.
* **Smart Filters**: Automatically selects stocks priced ₹30–₹500 with over 10 Lakhs combined Bid/Ask volume.
* **Crossover Detection**: Tracks precise SMMA 20 vs. SMMA 120 indicators to spot potential trend entries.
* **AI Profit Scoring**: Uses an XGBoost ML model to predict trade success probabilities across 5m, 20m, and 60m windows.
* **Real-time Dashboard**: Interactive live web interface built with Flask and WebSockets.
* **Dual Execution Modes**: Supports live trading via Angel One SmartAPI as well as offline simulation testing

## How to Run

Step 1 - Install dependencies

    pip install -r requirements.txt

Step 2 - Add your credentials to credentials.json file

Step 3 - Run in simulation mode

    python main.py --simulate

Step 4 - Run in live mode during market hours

    python main.py

Step 5 - Open browser and go to http://127.0.0.1:5000

## Tech Stack
- Python
- Flask and WebSockets
- Angel One SmartAPI
- XGBoost and Scikit-learn
- HTML CSS and JavaScript

## Important
Add your Angel One credentials to credentials.json before running.
Never commit credentials.json to GitHub.
