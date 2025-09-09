# Trader Performance & Market Sentiment Analysis
## Objective
The goal of this project is to explore the relationship between trader performance and market sentiment, uncover hidden behavioral patterns, and generate insights that can drive smarter trading strategies.
Specifically, we combine historical trader activity data with the Fear & Greed index to answer:
- How does market sentiment affect profitability?
- Do traders behave differently under Fear vs Greed conditions?
- Can sentiment data help predict trading outcomes?
- What patterns or clusters exist among traders?

## Workflow
1. Data Profiling & Cleaning
- Generated profiling reports (report_trader.html, report_sentiment.html) to understand distributions, missing values, and correlations.
- Normalized column names and extracted date from timestamp fields.
- Converted key columns (PnL, trade sizes, execution prices) to numeric.

2. Feature Engineering
- Added profitability flag per trade.
- Built daily aggregates per trader and per day:
  - Total & average PnL
  - Win rate
  - Average position sizes (USD, tokens)
  - Trade counts

3. Merging with Sentiment Data
- Mapped Fear & Greed index values to daily trading activity.
- Unified date columns across both datasets.

4. Exploratory Data Analysis (EDA)
- PnL distribution by sentiment: Profit distributions tend to shift higher in “Greed” phases, while “Fear” phases show more modest PnL outcomes.
- Trade size vs performance: Larger trades amplify both wins and losses, especially during Greed.
- Time series: Aggregate PnL tends to trend with sentiment; rapid changes in sentiment align with volatility spikes.
- Correlation heatmap: Trading volume and sentiment values show positive correlation with profitability.

5. Statistical Testing
- Compared PnL under different sentiment categories (Fear vs Greed).
- Inconclusive results when categories were missing; more robust testing possible when labels include Extreme Fear, Fear, Neutral, Greed, Extreme Greed.

6. Predictive Modeling
- Built a Random Forest Classifier with class_weight='balanced'.
- Features included: win rate, trade sizes, trade count, number of accounts, sentiment value, sentiment classification.
- Results:
  - Accuracy: ~82%
  - Winning days recall: 1.00 (all profitable days detected)
  - Losing days precision: 1.00, recall: 0.36 (model is cautious — when it predicts a losing day, it’s always right, but it misses some).
- Feature importance: Both sentiment indicators and trading metrics drive predictions — confirming profitability is shaped by behavior + psychology.

7. Trader Segmentation (Clustering)
- Grouped traders into clusters using K-Means on average PnL, win rate, trade sizes:
  - Cluster A: Conservative, high win rate, small trades.
  - Cluster B: Aggressive, large sizes, volatile PnL.
  - Cluster C: Moderate performance with balanced behavior.
- These clusters help identify risk profiles of different trader groups.

## Key Insights
- Sentiment matters, but behavior amplifies it. Traders increase trade sizes during Greed, leading to higher volatility in outcomes.
- Fear phases are less frequent but often align with lower risk-taking; profitable opportunities may exist in contrarian strategies.
- The model is best as a risk-alert system: when it predicts a losing day, it’s highly reliable. This can guide position sizing and risk management.
- Trader clusters reveal distinct styles — strategies and risk controls should be adapted per profile, not one-size-fits-all.

## Conclusion
This analysis confirms that trader performance is not purely driven by market sentiment. Instead, sentiment amplifies trader behavior — especially risk-taking in Greed phases. By integrating sentiment data with trader-level features, we can create predictive signals that not only anticipate performance but also help in risk-adjusted strategy design.