# Trader Performance vs Market Sentiment Analysis

## Overview
This project analyzes how market sentiment -- measured using the Fear and Greed Index -- relates to trader behavior and performance using historical trading data.

The objective is to determine whether sentiment regimes influence profitability, risk exposure, and trading activity, and to identify behavioral trader segments that may inform strategy design.

This work was completed as part of a Data Science internship Assignment.

---

## Datasets

### Historical Trading Data
Contains executed trades with fields including:
- Account identifier
- Execution price
- Position size(USD)
- Closed Profit & Loss
- Timestamp
- Direction and fees

Used to derive:
- Daily PnL per trader
- Trade frequency
- Average position size
- Win rate

---

### Fear & Greed Index
Contains:
- Unix timestamp
- Sentiment classification (Fear/Greed)

Used to label market conditions for behavioral comparison.

---

## Methodology

### 1. Data Preparation
- Standardized column names
- Converted timestamps to daily granularity
- Checked for missing values and duplicates
- Aggregrated trades to account-day level metrics
- Merged sentiments data by date

Derived metrics:
- Daily Closed PnL
- Trade Count
- Average Position Size
- Win Rate

---

### 2. Analysis

#### Sentiment Impact
Compared distributions of profitability across sentiment regimes using:
- Boxplots
- Summary statistics
- Non-parametric statistical testing

#### Behavioral Changes
Measured variation in:

- Trade frequency
- Risk exposure (position sizing)
- Profit consistency

#### Trader Segmentation
Accounts segmented based on:

- Activity level (Frequency vs Infrequent)
- Risk exposure (High vs Low)
- Profit consistency (Win rate + PnL)

Segments analysis for performance difference.

---

## Key Findings

- Trader profitability varies across sentiment regimes, indicating market conditions influence outcomes.
- Higher trading activity correlates with improved average returns but increased volatility.
- Win rate alone is not a reliable indicator of profitability.
- Behavioral segmentation reveals distinct trader profiles based on activity and risk exposure.

These finding suggest trader behavior adapts to sentiment conditions and that exposure management plays a critical role in performance.

---

## Strategy Recommendations

Based on observed patterns:

1. **Risk Adjustment by Sentiment**
    Reduce leverage or position sizing during Fear regimes where outcome variability increases.

2. **Activity Structuring**
    Encourage structured high-activity execution approaches, as higher participation correlates with improved performance consistency

3. **Segment Montoring**
    Identity high-risk inconsistent traders and apply exposure controls to limit drawdowns.

These rules illustrate how behavioral insights may guide risk management or automated trading controls.

---

## Repository Structure

trader_sentiment_analysis/
|
|---data/
|      |---historical_data.csv
|      |---fear_greed_index.csv
|---notebooks/
|      |---analysis.ipynb
|---README.md

---

## How to Run

Install dependencies:

pip install pandas numpy matplotlib seaborn scipy

Open and execute: notebooks/analysis.ipynb

Run cells sequentially.

---

## Notes

This analysis focuses on clarity, reproducibility, and insight generation aligned with the assignment scope.
No predictive modeling or dashboard extensions were implemented beyond required tasks.
