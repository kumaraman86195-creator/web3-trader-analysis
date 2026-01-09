

# Web3 Trader Sentiment Analysis

This project analyzes how trader behavior on Hyperliquid changes based on Bitcoin market sentiment (Fear vs Greed).

📌 Objective

To understand how profitability, risk exposure, and trading volume vary across different market sentiment regimes.

📂 Data Used

Fear & Greed Index – Bitcoin market sentiment

Hyperliquid Trader Data – Real trader transactions

📊 Analysis Performed

Merged trades with market sentiment using date

Segmented data into Fear and Greed regimes

Calculated:

Average profit (Closed PnL)

Average exposure (Start Position)

Average trade size (USD)

Number of trades

Visualized the differences

📁 Project Structure
ds_aman_kumar/
├── notebook_1.ipynb
├── notebook_2.ipynb
├── csv_files/
│   ├── processed_data.csv
│   └── summary.csv
├── outputs/
│   └── charts.png
├── ds_report.pdf
└── README.md

📌 How to Run

Open notebook_1.ipynb in Google Colab.
All outputs are automatically saved in csv_files and outputs.