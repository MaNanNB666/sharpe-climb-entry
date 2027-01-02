# Mean Reversion Notes

- Ornstein-Uhlenbeck style signals assume price deviations decay back toward a mean.
- The half-life of reversion sets a natural holding period; trade much faster and noise dominates.
- Mean reversion fails hard in trending regimes, so a regime filter helps.
- Entry threshold trades off signal frequency against edge per trade.
- Check that the mean itself is stable: reverting toward a level that is drifting away is just catching a trend.

- 2026-12-30: OU half-life estimates are noisy on short samples; cap position holding time instead of trusting the point estimate.

- 2027-01-01: mean reversion needs a reason the price should come back (inventory, hedging flow, a peg); a stretched z-score alone is not a thesis.

- 2027-01-02: half-life estimates from an AR(1) fit are unstable in short samples; cap holding periods by a hard time stop instead of trusting the fitted half-life alone.
