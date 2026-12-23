# Risk Overlay Research — Summary

> AI-generated content; human review required. For research only, not an official document or investment advice.`config/strategy_quant_v1.yaml`, production scheduler, competition_day, DataPack integration, production prediction logic, competition mode were not modified; no commit, upload, or submission was made at the time of the research.

## Conclusion

**RISK_OVERLAY_STATUS = KEEP_BASELINE**.Do not create `config/strategy_risk_overlay_candidate.yaml`.

- All eight predefined rule-based overlays failed the preregistered gates (`research/risk_overlay/ACCEPTANCE_GATE.md`).
- OOS (12 windows) average returns were **all below** Quant v1: −0.06 to −0.47 pp per window.
- Mean MDD declined by only 0.2–0.5 pp, failing the criterion of ≥ 0.5 pp reduction with CI upper bound < 0.
- A structurally identical placebo (same deleveraging, randomly shifted timing) reduced MDD by about 0.33 pp on its own. Actual signals reduced it by only about another 0.12 pp.
- Overnight crash signals visible at 07:00 were mostly priced into the opening gap before VWAP execution; the next five days showed an average rebound instead.

## Design

- Baseline: Quant Core v1 (Revenue YoY 0.70 / MoM 0.30), stock selection remains unchanged.
- The overlay changes cash/exposure only: the research worker concentrates trades in the largest holdings, then passes them to the frozen `_finalize` for official checks. No stock substitutions or LLM use.
- 10 PIT signal votes: breadth, EW trend 20D, EW drawdown 60D, EW vol 20D, SOX, NDX, S&P 500, TSM ADR, Taiwan index futures night session, USD/TWD 5D.
- 5 triggers: SLOW / FAST / VOL / VOTE / GRADED.
- 4 actions: A increase cash to 12–16%; B suspend new additions; C reduce exposure by 15–19% + high-volatility cap; D graded actions.
- 8 candidates; 23 windows (DISCOVERY 11 / VALIDATION 6 / HOLDOUT 6).

## Key figures (12 OOS windows, official costs)

| Strategy | Mean return | Mean MDD | Worst 1D | Worst 5D | CVaR95 | Turnover (after day 1) | Fees and taxes/window | Gate |
|---|---|---|---|---|---|---|---|---|
| Quant v1 | 9.04% | 7.90% | −6.91% | −12.47% | −3.64% | 0.054 | 1.50M | baseline |
| A_SLOW | 8.90% | 7.64% | −6.35% | −11.48% | −3.52% | 0.114 | 1.68M | FAIL (R1 R4) |
| A_FAST | 8.76% | 7.61% | −6.88% | −12.24% | −3.48% | 0.196 | 1.93M | FAIL (R1 R3) |
| A_VOL | 8.81% | 7.59% | −6.38% | −11.50% | −3.53% | 0.091 | 1.60M | FAIL (R1 R4) |
| A_VOTE | 8.65% | 7.67% | −6.37% | −11.47% | −3.50% | 0.177 | 1.85M | FAIL (R1 R3 R4 R5 R6) |
| B_VOTE | 8.98% | 7.92% | −6.91% | −12.47% | −3.65% | 0.059 | 1.52M | FAIL (R1 R2 R3) |
| C_FAST (primary) | 8.66% | 7.43% | −6.82% | −11.94% | −3.41% | 0.253 | 2.08M | FAIL (R1 R3 R4 R5 R6 R7) |
| C_VOTE | 8.57% | 7.56% | −6.32% | −11.36% | −3.45% | 0.234 | 2.01M | FAIL (R1 R3 R4 R5 R6 R7) |
| D_GRADED | 8.75% | 7.42% | −6.34% | −11.41% | −3.42% | 0.152 | 1.78M | FAIL (R1 R3 R4 R6) |

- Compliance: 0 violations, 0 validation failures, 0 fallbacks. Action C passively drifted to 22.2% cash during the crash, exceeding the 22% research buffer but not the official 25% cap.
- Active Share: minimum 0.29 (≥ 0.20).
- Cost stress: return delta remained nearly unchanged under cost ×1.5 and +20 bp.

For complete figures, see `research/risk_overlay/RISK_OVERLAY_OOS_REPORT.md`.

## October 15 case study

- Neither 10/14 07:00 nor the actual paper workflow generation time (10/14 21:26) had any risk-off signal.
- SOX −4.3%, TSM −3.4%, and night session −1.75% became visible only at 10/15 07:00.
- Even an overlay sale of 7–10% of NAV that morning would have reduced losses by only about 0.04–0.06% of NAV (−5.65% → −5.59%).
- Reason: −4.76% of the day's −5.65% was attributable to the opening gap.

See `research/risk_overlay/CASE_STUDY_2026-10-15.md`.

## Shadow metrics

`research/risk_overlay/shadow_metrics.py` records foreign_5 / rev_3m_yoy rank differences, top-25 changes, and next-day/five-day return differences.

- Backfilled 30 days, 2026-09-01 to 10-15.
- Research only; no effect on D-Plan, BUY/SELL, or Quant v1.
- Not scheduled.

## Multiple testing

| Item | Count |
|---|---|
| Signal votes | 10 |
| Trigger rules | 5 |
| Actions | 4 |
| Candidates | 8 |
| placebo | 2 groups × 20 shifts |
| Main backtests | 207 (169 actual simulations; 38 with inactive overlay, bitwise identical to v1) |
| Cost stress | 216 |
| Placebo backtests | 480 |
| Mechanism tests | 3 (R08, Discovery) |

- Only 12 OOS windows and four crash windows: statistical power is insufficient.
- Even so, the direction is consistent: all overlays reduced returns.

## Recommendations

1. For the competition, retain Quant v1's original exposure (including its existing breadth-regime cash policy), without an overlay.
2. Stop tuning risk overlays. Tradable signals must be visible before 19:30 the previous evening; signals first visible after 07:00 are mostly reflected in the opening price.
3. Further risk research should focus on **ex ante** exposure, such as high volatility or event days known the previous evening. This requires new gates and approval.

## Reports

`research/risk_overlay/`: 

- ACCEPTANCE_GATE.md
- RISK_OVERLAY_DATA_AUDIT.md
- RISK_OVERLAY_SIGNAL_REPORT.md
- RISK_OVERLAY_OOS_REPORT.md
- CASE_STUDY_2026-10-15.md
- SHADOW_METRICS.md
- results/
