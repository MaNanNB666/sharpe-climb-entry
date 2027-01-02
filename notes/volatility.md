# Volatility Notes

- Volatility is the standard deviation of returns; it measures spread, not direction.
- A strategy can have positive average return and still be hard to hold if daily swings are large.
- Volatility clustering: calm and turbulent periods tend to bunch together, so a single full-sample number can hide regime changes.
- When comparing two variants, check whether lower volatility came from genuinely smoother returns or simply from trading less often.
- Realised volatility is measured from past returns; it describes what happened, and only loosely predicts the next window.

- 2026-12-30: realized volatility from hourly bars understates overnight/weekend gaps; annualizing it without a gap adjustment overstates Sharpe.

- 2026-12-31: compare volatility over matched windows when ranking variants; mismatched windows can manufacture a Sharpe difference out of calendar choice alone.

- 2027-01-01: volatility clustering means yesterday's realized vol is a decent prior for today; ignoring that persistence makes risk forecasts lag regime changes.

- 2027-01-02: implied vol usually trades above realized vol (the variance risk premium); selling that spread earns carry but loses abruptly when regimes break.
