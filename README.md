# Bitcoin Market Sentiment vs Trader Performance Analysis

## Project Objective

The objective of this project is to analyze the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader performance using historical trading data from Hyperliquid.

The goal is to identify patterns between market psychology and trading behavior to uncover insights that could help improve trading strategies.

---

## Datasets Used

### 1. Bitcoin Market Sentiment Dataset
Contains the Fear & Greed Index values.

Columns include:
- date
- classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)

### 2. Hyperliquid Trader Historical Data

Contains historical trade information.

Columns include:
- Account
- Coin
- Execution Price
- Size Tokens
- Size USD
- Side (Buy/Sell)
- Timestamp
- Closed PnL
- Transaction details

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

1. Load trader and sentiment datasets
2. Convert timestamp data to date format
3. Merge trading data with market sentiment
4. Perform exploratory data analysis
5. Generate visualizations to identify trading patterns
6. Extract insights from trader behavior and sentiment

---

## Key Insights

- Extreme Greed sentiment produces the highest average trader profit.
- Fear markets show the highest trading volume indicating increased market activity.
- Profit distribution analysis reveals higher volatility during extreme sentiment periods.
- A small number of traders generate a majority of total profits.
- Larger trade sizes tend to produce higher variability in profit outcomes.

---

## Visualizations

### Average Trader Profit vs Market Sentiment
![Profit vs Sentiment](images/profit_vs_sentiment.png)

### Trade Volume by Market Sentiment
![Trade Volume](images/trade_volume_sentiment.png)

### Buy vs Sell Distribution
![Buy Sell](images/buy_sell_distribution.png)

### Profit Distribution
![Profit Distribution](images/profit_distribution.png)

### Top Profitable Traders
![Top Traders](images/top_traders.png)

### Trade Size vs Profit
![Trade Size vs Profit](images/trade_size_vs_profit.png)

---

## Conclusion

The analysis shows that market sentiment significantly influences trader behavior and profitability. 

Extreme Greed markets tend to generate higher average profits, while Fear markets drive higher trading activity and volatility. Understanding these patterns can help design sentiment-driven trading strategies.

---

## Author

Satyam Kushwaha  
Computer Science Engineering Student
