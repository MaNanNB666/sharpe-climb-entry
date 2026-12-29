# Backtesting Pitfalls

- Look-ahead bias: using data that would not have been known at trade time inflates results.
- Overfitting: tuning parameters until the sample looks perfect usually fails out of sample.
- Survivorship bias: testing only on assets that still exist hides the losers.
- Always keep a hold-out period the strategy has never seen.
- Transaction costs and slippage belong inside the backtest, not as an afterthought: a high-turnover variant can look best gross and worst net.
