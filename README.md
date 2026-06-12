# Bitcoin Market Sentiment vs Hyperliquid Trader Performance Analysis
## Overview

This project investigates the relationship between Bitcoin market sentiment and trader performance on Hyperliquid. By combining the Bitcoin Fear & Greed Index with historical trading data, the analysis uncovers behavioral patterns, profitability trends, and actionable insights that can support data-driven trading strategies.

The primary goal is to determine how different market sentiment regimes (Fear, Greed, Extreme Greed, and Neutral) influence trader behavior, profitability, position sizing, and overall trading performance.

---

## Problem Statement

Market sentiment is one of the most influential factors affecting cryptocurrency markets. Traders often react emotionally during periods of extreme fear or greed, creating opportunities and risks.

This project aims to answer the following questions:

* Do traders perform better during Fear or Greed markets?
* How does sentiment impact profitability and win rates?
* Are traders more aggressive during specific market conditions?
* Can sentiment data be used to improve trading decisions?
* What distinguishes profitable traders from losing traders?

---

## Datasets

### 1. Bitcoin Fear & Greed Index

Contains daily market sentiment classifications.

**Columns:**

* Date
* Value
* Classification

**Sentiment Categories:**

* Extreme Fear
* Fear
* Neutral
* Greed
* Extreme Greed

---

### 2. Hyperliquid Historical Trader Data

Contains historical trading activity from Hyperliquid.

**Columns:**

* Account
* Coin
* Execution Price
* Size Tokens
* Size USD
* Side
* Timestamp
* Start Position
* Direction
* Closed PnL
* Fee
* Transaction Hash
* Order ID
* Trade ID

---

## Methodology

### Data Preparation

1. Loaded both datasets into Pandas.
2. Converted timestamps into datetime format.
3. Extracted trade dates from transaction timestamps.
4. Merged trading data with sentiment data using the Date field.
5. Handled missing values and validated merged records.

---

### Exploratory Data Analysis (EDA)

The following analyses were performed:

#### Market Sentiment Distribution

* Distribution of trades across sentiment categories.

#### Profitability Analysis

* Average PnL by sentiment.
* Total PnL by sentiment.

#### Win Rate Analysis

* Percentage of profitable trades under each sentiment condition.

#### Position Size Analysis

* Average trade size during Fear, Greed, and Neutral markets.

#### Buy vs Sell Performance

* Comparison of BUY and SELL profitability across sentiment regimes.

#### Trader Analysis

* Identification of top-performing traders.
* Comparison of trader profitability and win rates.

#### Correlation Analysis

* Relationship between position size, fees, execution price, and profitability.

#### Trader Segmentation

* Classification of traders into performance groups.
* Behavioral comparison between profitable and losing traders.

---

## Key Findings

### Profitability and Sentiment

* Greed periods generated the highest average profit per trade.
* Fear periods produced the highest cumulative profits due to increased trading activity.
* Neutral periods exhibited the weakest performance.

### Contrarian Trading Behavior

* BUY trades performed better during Fear markets.
* SELL trades significantly outperformed during Greed markets.

### Risk and Position Sizing

* Traders generally increased position sizes during periods of heightened market emotion.
* Larger positions were observed during Fear and Extreme Greed conditions.

### Trader Performance

* Several top-performing traders maintained relatively low win rates.
* Consistent profitability was driven by strong risk-reward management rather than high win percentages.

---

## Trading Recommendations

### Strategy 1: Buy During Fear

Market panic often creates undervalued opportunities.

**Observation:**
BUY trades achieved stronger average returns during Fear periods.

### Strategy 2: Reduce Exposure During Greed

Excessive optimism can lead to market overextension.

**Observation:**
SELL trades generated significantly higher profitability during Greed periods.

### Strategy 3: Prioritize Risk Management

Win rate alone is not a reliable indicator of trading success.

**Observation:**
Many highly profitable traders maintained modest win rates but strong risk-reward ratios.

### Strategy 4: Monitor Sentiment as a Trading Signal

The Fear & Greed Index can serve as an additional feature within trading and risk management frameworks.

---

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

---

## Project Structure

```text
bitcoin-sentiment-analysis/
│
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── reports/
│   └── final_report.pdf
│
├── outputs/
│   ├── charts/
│   ├── summary_results.csv
│   └── trader_analysis.csv
│
├── README.md
└── requirements.txt
```

---

## Future Improvements

* Incorporate sentiment transition analysis.
* Develop predictive models for trade profitability.
* Build a real-time sentiment-aware trading dashboard.
* Analyze leverage and liquidation risk.
* Apply machine learning techniques for trader classification and performance forecasting.

---

## Conclusion

This analysis demonstrates that market sentiment significantly influences trader performance and behavior. Fear and Greed conditions create distinct trading environments, affecting profitability, win rates, and position sizing.

The findings suggest that incorporating sentiment indicators into trading frameworks can enhance decision-making, improve risk management, and uncover profitable market opportunities.

---

**Author:** Sanskriti Sonee
**Project:** Bitcoin Market Sentiment vs Hyperliquid Trader Performance Analysis
