# Bitcoin Market Sentiment vs Trader Performance Analysis

This project analyzes how Bitcoin market sentiment relates to trader performance using Hyperliquid historical trader data merged with the Bitcoin Fear & Greed Index.

The final notebook is designed to be interview-ready: it includes clean markdown explanations, statistical summaries, advanced matplotlib/seaborn visualizations, generated observations after each analysis section, saved chart files, and a recruiter-facing report summary.

## Project Objective

Evaluate whether Fear, Neutral, and Greed sentiment environments are associated with differences in:

- Average and total Closed PnL
- Trade count and market activity
- BUY vs SELL execution profitability
- Coin-level profitability concentration
- Win rate and realized-only win rate
- PnL distribution and outlier behavior
- Correlation between sentiment, size, fees, and PnL
- Trading activity trends over time
- Fear vs Greed behavioral patterns

## Key Findings

- Final merged dataset: **211,218 trades** from **2023-05-01** to **2025-05-01**
- Total Closed PnL: **$10.25M**
- Average Closed PnL per trade: **$48.55**
- Overall all-trade win rate: **41.1%**
- Best average sentiment bucket: **Extreme Greed** at **$67.89 per trade**
- Largest total-PnL sentiment bucket: **Fear** at **$3.36M**
- More profitable execution side by average PnL: **SELL**
- Top total-PnL coin with at least 100 trades: **@107**
- Best broad sentiment regime by average PnL: **Greed**

## Project Structure

```text
crypto-sentiment-analysis/
├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
├── notebook/
│   └── analysis.ipynb
├── images/
│   ├── average_pnl_by_sentiment.png
│   ├── trade_count_by_sentiment.png
│   ├── buy_vs_sell_profitability.png
│   ├── top_profitable_coins.png
│   ├── win_rate_analysis.png
│   ├── profit_distribution.png
│   ├── correlation_heatmap.png
│   ├── trading_activity_trends.png
│   └── fear_vs_greed_behavior_patterns.png
├── report/
│   └── recruiter_summary.md
├── README.md
└── requirements.txt
```

## How to Run

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open and run the notebook from the same environment:

```bash
python -m notebook notebook/analysis.ipynb
```

The notebook saves charts into `images/` and writes the recruiter-ready summary to `report/recruiter_summary.md`.

## Deliverables

- `notebook/analysis.ipynb`: polished analysis notebook with clean markdown, code comments, charts, and generated insights.
- `images/`: exported charts for GitHub and reporting.
- `report/recruiter_summary.md`: concise business and recruiter summary.
- `requirements.txt`: reproducible Python dependency list.

## Business Interpretation

Sentiment is most useful as a regime segmentation feature rather than a standalone linear predictor. Trader behavior, execution side, and PnL concentration change across Fear, Neutral, and Greed environments. Because the PnL distribution is fat-tailed and many trades have zero Closed PnL, performance review should combine average PnL, total PnL, realized-only win rate, and outlier monitoring.

## Actionable Recommendations

- Use sentiment regimes as filters for performance monitoring and risk review.
- Separate BUY/SELL execution behavior from true long/short exposure before making strategy decisions.
- Track coin-level concentration because a small number of markets can drive a large share of total PnL.
- Monitor high-volume days with additional controls because they can produce both outsized gains and losses.
- Review realized-only win rate alongside all-trade win rate because zero-PnL trades materially affect the headline win rate.
