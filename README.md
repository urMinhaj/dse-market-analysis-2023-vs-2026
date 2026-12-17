# Dhaka Stock Exchange (DSE) Market Analysis: 2023 vs 2026

An end-to-end **ETL, Data Cleaning, and Exploratory Data Analysis (EDA)** project comparing Dhaka Stock Exchange (DSE) End-of-Day (EOD) performance between **2023** and **2026**, built during my Data Analytics Industrial Training.

## Project Highlights & ETL Pipeline
- **Raw Data Processed:** 220+ headerless AmiBroker EOD & Intraday CSV files (including ~98.5 MB unzipped 2026 data).
- **Data Cleaning:**
  - Automated extraction and schema enforcement (`Ticker, Date, Open, High, Low, Close, Volume, OpenInterest`).
  - Removed duplicate downloads (e.g., `(1).csv`, `(2).csv`) and empty/malformed rows.
  - Built a **RAM-safe streaming pipeline** to process **2.5M+ intraday rows** without memory crashes.
- **Final Clean Master Dataset:** **69,321 EOD Adjusted rows** covering **513 unique tickers** (Jan 2023 – Jun 2026).

## Key Insights (2023 vs 2026)

| Metric | 2023 (113 Trading Days) | 2026 (63 Trading Days) | Change |
| :--- | :---: | :---: | :---: |
| **Active Stocks** | 447 | 481 | +7.6% |
| **Avg Daily Volume** | 38.06M | 34.82M | -8.5% |
| **Avg Close Price** | 147.17 | 111.97 | -23.9% |
| **Avg Intraday Volatility** | **1.91%** | **3.96%** | **+107.0%** |

- **Top Gainers (Avg Price Growth):** `FINEFOODS` (+626.2%), `GQBALLPEN` (+602.2%), `KBPPWBIL` (+316.7%), `DOMINAGE` (+287.1%).
- **Top Losers (Avg Price Drop):** `NEWLINE` (-87.6%), `GSPFINANCE` (-86.4%), `SEAPEARL` (-85.9%), `HRTEX` (-83.0%).

## Visualization
![DSE EDA 2023 vs 2026](dse_eda_2023_vs_2026.png)

## Tech Stack
- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Google Colab

## 📊 Interactive Power BI Dashboard

To visualize the structural market shifts between 2023 and 2026, I built an interactive Power BI dashboard using the cleaned dataset (`master_eod_adjusted_clean`).

![DSE Market Analysis Dashboard](Screenshot%202026-12-18%20033307.png)

### Key Features & DAX Measures
- **KPI Overview:** Tracks `Active Stocks` (508), `Trading Days` (175), `Avg Close Price` (127.92), and `Avg Daily Volatility %` (2.73).
- **Volatility Comparison:** Clustered column chart showing intraday volatility jumping from **1.9% (2023)** to **4.0% (2026)**.
- **Price Trend:** Monthly average close price line chart comparing both periods.
- **Volume Breakdown:** Top 10 most traded tickers/sectors (Bar Chart) and a liquidity Treemap led by Insurance, Pharmaceuticals & Chemicals, and IT Sector.
- **Interactive Slicers:** Filter the entire dashboard dynamically by **Year (2023 / 2026)**.

> 💡 **How to view interactively:** Download the `.pbix` file from this repository and open it with Power BI Desktop.
