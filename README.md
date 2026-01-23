# Trading-Performance-Dashboard
# Overview
The project analyzes trading executions on gold futures. Power BI was used to transform the raw data into a dashboard of performance insights. The dashboard summarizes profitability, risk, trade behavior, and account growth in order to be able to monitor and implement changes on patterns reflected in the metrics akin to professional environments. The project demonstrates analytical thinking and data modeling to generate a visualization to influence business decisions, an applicable framework to larger datasets and varied industries.

![Trading Performance Dashboard](Preview.png)

# Dataset Description
The dataset includes personal execution logs with the following values relevant for analysis:
- Traded symbol
- Profit and loss (PnL)
- Trade duration
- Trade timestamps
- Added trade outcome classifications
- Added derived performance metrics
The model allows appending CSVs in the same format for scalability

# Tools and Techniques
- Dax measures for cumulative PnL, and rolling calculations
- Bins and outcome classifications
- Designed to model similar dashboards utilized by financial institutions in operational analysis

# Key Insights
- Profitability and outcome was largely influenced by trade duration
- Distinction of large wins accounting for significant portions of returns
- Calculated more accurate winrate by excluding breakeven trades other dashboards may count as winning
- Combination of a stable winrate and positive expectancy allowed for equity growth over time
- Extraction of trade outcome allows for better assessment of performance over raw counts of wins and losses
