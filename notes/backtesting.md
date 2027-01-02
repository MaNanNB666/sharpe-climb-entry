# Backtesting Pitfalls

- Look-ahead bias: using data that would not have been known at trade time inflates results.
- Overfitting: tuning parameters until the sample looks perfect usually fails out of sample.
- Survivorship bias: testing only on assets that still exist hides the losers.
- Always keep a hold-out period the strategy has never seen.
- Transaction costs and slippage belong inside the backtest, not as an afterthought: a high-turnover variant can look best gross and worst net.

- 2026-12-30: walk-forward splits should keep a gap (embargo) between train and test when labels overlap in time, otherwise leakage flatters the Sharpe.

- 2026-12-31: report the number of variants tried alongside the best Sharpe; a winner picked from many tries needs a higher bar than a single pre-registered idea.

- 2027-01-01: report the number of variants tried alongside the best Sharpe; a best-of-many number without the trial count is not comparable to a single pre-registered test.

- 2027-01-02: keep a frozen copy of the data snapshot used for each backtest; vendor restatements can quietly change history and make old results irreproducible.
