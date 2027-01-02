# Position Sizing Notes

- Position size scales both return and drawdown; it does not improve a weak signal.
- A simple guardrail: size so that a bad week cannot force an exit before the idea has time to work.
- Kelly-style sizing is sensitive to estimation error, so fractional sizing is the practical version.
- Re-check sizing after volatility shifts: the same notional size is a larger bet when markets get jumpier.
- Cap size by liquidity as well as by risk: a position you cannot exit near the modelled price is larger than it looks.

- 2026-12-30: fractional Kelly (e.g. quarter-Kelly) trades a little growth for much smaller drawdowns when the edge estimate is uncertain.

- 2027-01-01: when several signals fire on correlated names, treat them as one bet for sizing purposes; counting them as independent overstates diversification.

- 2027-01-02: fractional Kelly (e.g. half-Kelly) trades a little growth for much shallower drawdowns; full Kelly assumes the edge estimate is exact, which it never is.
