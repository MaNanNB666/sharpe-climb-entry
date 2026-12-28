# Sharpe Ratio Notes

- Sharpe = (mean excess return) / (standard deviation of excess return).
- It rewards consistency, not just total return: two strategies with the same PnL, the smoother one scores higher.
- Annualising: multiply a daily Sharpe by sqrt(252) for trading days, only if returns are roughly independent.
- Watch out: Sharpe penalises upside volatility too, which is why Sortino exists.

## Reading a Sharpe estimate

- A Sharpe from a short sample has wide error bars; small differences between variants are usually noise.
- Autocorrelated returns make the naive annualisation too optimistic.
- Compare Sharpe alongside max drawdown and turnover, not on its own.
