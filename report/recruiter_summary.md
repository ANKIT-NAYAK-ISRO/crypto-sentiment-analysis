# Recruiter Summary: Bitcoin Market Sentiment vs Trader Performance Analysis

## Project Objective
Analyze whether Bitcoin market sentiment, represented by the Fear & Greed Index, is associated with trader profitability, activity, execution-side behavior, and risk patterns in Hyperliquid historical trade data.

## Data Used
- Hyperliquid historical trader dataset
- Bitcoin Fear & Greed Index dataset
- Final merged dataset: 211,218 trades from 2023-05-01 to 2025-05-01

## Key Findings
- Total Closed PnL across matched trades: $10,254,487
- Average Closed PnL per trade: $48.55
- Overall all-trade win rate: 41.1%
- Best average sentiment bucket: Extreme Greed at $67.89 per trade
- Largest total-PnL sentiment bucket: Fear at $3,357,155
- More profitable execution side by average PnL: SELL
- Top coin by total PnL with at least 100 trades: @107
- Best broad sentiment regime by average PnL: Greed

## Business Interpretation
Sentiment appears most useful as a regime segmentation variable rather than a direct linear predictor. Trade behavior, execution side, and market concentration shift meaningfully across Fear, Neutral, and Greed environments. The PnL distribution is fat-tailed, so monitoring outlier trades and high-activity days is essential for risk control.

## Actionable Recommendations
1. Use sentiment regimes as filters for performance monitoring and risk review.
2. Separate BUY/SELL execution behavior from true long/short exposure before making strategy decisions.
3. Track coin-level concentration because a small number of markets contribute a large share of total PnL.
4. Monitor high-volume days with additional controls because they can produce both outsized profits and losses.
5. Include realized-only win rate alongside all-trade win rate because many trades have zero Closed PnL.

## Deliverables
- Professional notebook: `notebook/analysis.ipynb`
- Saved visualizations: `images/`
- Summary report: `report/recruiter_summary.md`
