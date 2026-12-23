# Risk Overlay — PIT Data Audit

> AI-generated content, subject to human review. Research only; used existing lawfully available public data (`data/history`). No new downloads, logins, or private APIs were used in this round.

## Decision Time

07:00 on T (matching the frozen pipeline's `as_of = T 07:00+08:00`). Execution occurs at T-day VWAP, so overnight gaps from the T−1 close to the T open **cannot** be avoided by decisions made on T.

## Signals

| Signal | Source Table | Calculation | Available Time | PIT Handling | Status |
|---|---|---|---|---|---|
| Market breadth (proportion above MA20) | daily_prices | Universe of 150 closes vs 20-day average | After T−1 15:00 | Calculate through T−1, shift one day | PIT_SAFE |
| EW trend 20D | daily_prices | Cumulative index of daily cross-sectional **median** returns (same as `agent/features/feature_engine.py`) | Same | Shift 1 | PIT_SAFE |
| EW drawdown 60D | daily_prices | Index / 60-day high − 1 | Same | Shift 1 | PIT_SAFE |
| EW volatility 20D | daily_prices | 20-day standard deviation × √252 | Same | Shift 1 | PIT_SAFE |
| SOX / NDX / S&P 500 overnight | market_overnight | Previous US trading day return | available_at 05:30 | as-of ≤ T 07:00; older than 96 hours treated as missing | PIT_SAFE |
| TSM ADR overnight | market_overnight | Same | 05:30 | Same | PIT_SAFE |
| Taiwan index futures night session | market_overnight | Night session close vs previous day | 05:05 | Same | PIT_SAFE |
| USD/TWD 5-day change | market_overnight (central bank) | close / close(5 observations earlier) − 1 | Previous day 17:00 | Same | PIT_SAFE |

## Verification

- **Reconciliation with official pipeline:** On six decision dates (2024-08-05, 2025-04-07, 2025-04-09, 2025-11-20, 2026-03-10, 2026-10-15), maximum difference between breadth / EW trend 20D / EW vol 20D / SOX / TSM / TXF night session and `fs.market` was ≤ 4e-16.
- Missing values: since 2024-07-01, missing rate 0% for each signal except USD/TWD 5D (0.9%). Missing values → that vote is not cast (never trigger risk-off because data is missing).
- Staleness protection: overnight data older than 96 hours is treated as missing to avoid reusing stale crash signals over long holidays.
- The 10/15 case also checked data visible at actual paper-trade generation time (2026-10-14 21:26): US 10/14 session and 10/15 05:05 night session were **not yet published** at that time.

## Not Used

- Margin financing balances, futures open interest, VIX: no lawful, login-free historical source with verifiable PIT status in this round (consistent with NOT_AVAILABLE in the Factor round).
- No future data or retroactively filled data was used.
