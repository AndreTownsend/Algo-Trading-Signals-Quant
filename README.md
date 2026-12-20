# Algorithmic Trading Signals and Backtester (Quant)

# •Backtest engine: 
Signals are computed on bar t and traded on bar t+1, so there is no look-ahead bias. One-way transaction costs are set in basis points (COST_BPS).

# • Metrics: 
CAGR, volatility, Sharpe, max drawdown, Calmar, hit rate and turnover.

# • Walk-forward optimisation: 
Picks SMA parameters on a rolling 3-year window and trades them out of sample the following year.

# • Bootstrap: 
A block bootstrap puts a 90% confidence interval around each strategy's Sharpe ratio.

# • Data: 
TICKER and START at the top of the notebook are configurable. The default is SPY from 2010.


