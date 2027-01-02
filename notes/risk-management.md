# Risk Management Notes

- Position size should shrink when volatility rises, keeping risk per trade roughly constant.
- A stop based on volatility (e.g. ATR multiples) adapts better than a fixed percentage.
- Correlation matters: ten correlated positions are really one big bet.
- Max drawdown is the number that decides whether you can stick with a strategy.
- Set a risk budget before entry: decide the loss that invalidates the idea, then size from that number rather than from conviction.

- 2026-12-30: a kill-switch based on rolling drawdown only helps if it is tested on paths where it actually triggers; an untested stop is decoration.

- 2026-12-31: size for the worst plausible week, not the average week; if a normal bad week breaks the risk budget, the position is too large.

- 2027-01-01: size limits should be set from the worst plausible loss per position, not from average volatility, so a single gap cannot dominate the book.

- 2027-01-02: a stop-loss is only as good as the liquidity at the stop level; in thin books, assume slippage past the stop when sizing.
