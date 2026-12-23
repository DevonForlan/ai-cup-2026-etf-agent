# Factor Research / Quant Candidate v2 — Summary

> AI-generated content; human review required. For research only, not an official document or investment advice.`config/strategy_quant_v1.yaml`, production scheduler, DataPack integration, competition mode were not modified; no commit, upload, or submission was made at the time of the research.

## Conclusion

**FACTOR_RESEARCH_STATUS = INSUFFICIENT_EVIDENCE → Recommendation: retain frozen Quant v1. Do not create `config/strategy_quant_candidate_v2.yaml`.**

- Three candidates passed the literal criteria of the 13 predefined gates (`research/factor_research/ACCEPTANCE_GATE.md`, established before results and unchanged):`foreign_5`, `rev_3m_yoy`, `rev_3m_yoy+foreign_5`.
- However, pure-noise placebo factors (weight 0.2) also showed an average apparent improvement of +0.70 pp in the same OOS windows (p95 +1.24 pp). None of the three exceeded placebo p95; excess after subtracting placebo was +0.17 to +0.39 pp, permutation p 0.50–0.69.
- Improvements were concentrated in VALIDATION (bull market, 2025-07 to 2026-01); DISCOVERY was near zero (negative for the combination). OOS comprised only 12 windows of 24 days → INSUFFICIENT_STATISTICAL_POWER.
- Under the user's instruction not to force a Candidate v2 without a clear gate pass, literal gate passage that cannot be distinguished from noise is not a clear pass.

## Quant v1 baseline

IC5 +0.048（t 2.63; DISC +0.025 / VAL +0.097 / HOLD +0.037）.W1–W5 reproduced: +5.38% / −10.58% / +31.53% / −4.76% / +1.71%.Median random-baseline percentile across 12 OOS windows: 66.7.

## All factors

| Factor | Family | PIT | IC5 | t | ΔIC DISC | ΔIC VAL | ΔIC HOLD | corr(v1) | OOS Δret (pp) | Classification |
|---|---|---|---|---|---|---|---|---|---|---|
| rev_yoy | revenue | PIT_SAFE | +0.053 | 2.76 | +0.001 | +0.001 | +0.000 | +0.94 | - | V1_COMPONENT |
| rev_mom | revenue | PIT_SAFE | +0.009 | 1.11 | +0.006 | +0.003 | -0.001 | +0.57 | - | V1_COMPONENT |
| rev_yoy_accel | revenue | PIT_SAFE | +0.008 | 0.63 | +0.003 | -0.004 | +0.004 | +0.42 | +0.46 | SCREEN_PASS_GATE_FAIL |
| rev_mom_accel | revenue | PIT_SAFE | -0.006 | -0.55 | +0.005 | +0.001 | -0.000 | +0.31 | +0.76 | SCREEN_PASS_GATE_FAIL |
| rev_consec_yoy_pos | revenue | PIT_SAFE | +0.040 | 2.67 | +0.001 | +0.000 | +0.002 | +0.63 | +0.41 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| rev_yoy_slope6 | revenue | PIT_SAFE | +0.034 | 2.60 | -0.002 | +0.004 | +0.002 | +0.45 | +0.59 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| rev_yoy_stab6 | revenue | PIT_SAFE | -0.027 | -1.71 | +0.000 | -0.003 | +0.000 | -0.39 | +0.46 | SCREEN_PASS_GATE_FAIL |
| rev_3m_yoy | revenue | PIT_SAFE | +0.056 | 2.93 | +0.003 | +0.002 | +0.003 | +0.79 | +0.87 | GATE_PASS_NOT_DISTINGUISHABLE_FROM_PLACEBO |
| rev_ttm_yoy | revenue | PIT_SAFE | +0.034 | 1.80 | +0.002 | -0.004 | +0.003 | +0.58 | +0.19 | SCREEN_PASS_GATE_FAIL |
| rev_yoy_vs_trend | revenue | PIT_SAFE | +0.027 | 2.09 | -0.002 | +0.003 | -0.002 | +0.53 | +0.79 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| foreign_5 | institutional | PIT_SAFE | +0.043 | 3.87 | +0.009 | +0.012 | +0.004 | +0.06 | +0.98 | GATE_PASS_NOT_DISTINGUISHABLE_FROM_PLACEBO |
| foreign_20 | institutional | PIT_SAFE | +0.023 | 2.24 | +0.005 | +0.006 | -0.006 | +0.08 | +1.22 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| trust_5 | institutional | PIT_SAFE | -0.005 | -0.57 | +0.004 | -0.002 | -0.001 | +0.02 | +0.78 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| trust_20 | institutional | PIT_SAFE | +0.009 | 0.38 | +0.002 | +0.000 | -0.009 | +0.03 | +0.20 | SCREEN_PASS_GATE_FAIL |
| dealer_20 | institutional | PIT_SAFE | +0.009 | 0.58 | +0.005 | -0.005 | -0.001 | -0.04 | +0.24 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| inst_total_20 | institutional | PIT_SAFE | +0.026 | 1.98 | +0.004 | +0.004 | -0.001 | +0.08 | +0.67 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| foreign_accel | institutional | PIT_SAFE | +0.028 | 2.83 | +0.004 | +0.009 | +0.008 | +0.00 | +0.37 | SCREEN_PASS_GATE_FAIL |
| mom_20 | trend | PIT_SAFE | +0.027 | 0.80 | +0.002 | +0.005 | -0.001 | +0.16 | +0.23 | SCREEN_PASS_GATE_FAIL |
| mom_60 | trend | PIT_SAFE | +0.020 | 0.65 | -0.000 | -0.018 | +0.002 | +0.21 | +0.95 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| mom_60_skip5 | trend | PIT_SAFE | +0.021 | 0.74 | -0.001 | -0.017 | +0.002 | +0.20 | +1.20 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| reversal_5 | trend | PIT_SAFE | +0.003 | 0.29 | +0.004 | -0.010 | +0.001 | -0.07 | +0.56 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| dist_52w_high | trend | PIT_SAFE | +0.026 | 0.98 | +0.003 | +0.005 | +0.002 | +0.15 | -0.07 | SCREEN_PASS_GATE_FAIL |
| ma60_dist | trend | PIT_SAFE | +0.027 | 0.98 | -0.002 | +0.008 | -0.003 | +0.19 | -0.16 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| trend_consistency | trend | PIT_SAFE | +0.025 | 1.58 | +0.006 | +0.001 | -0.003 | +0.18 | -0.01 | SCREEN_PASS_GATE_FAIL |
| lowvol_20 | risk | PIT_SAFE | -0.047 | -1.73 | -0.001 | +0.017 | +0.002 | -0.28 | +0.74 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| low_downside_vol | risk | PIT_SAFE | -0.032 | -1.35 | -0.002 | +0.012 | +0.003 | -0.21 | +0.80 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| low_beta_60 | risk | PIT_SAFE | -0.052 | -1.84 | -0.002 | +0.020 | +0.004 | -0.29 | +0.59 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| low_idio_vol_60 | risk | PIT_SAFE | -0.035 | -1.34 | -0.003 | +0.017 | +0.001 | -0.29 | +0.65 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| low_mdd_60 | risk | PIT_SAFE | -0.017 | -0.79 | -0.001 | +0.003 | +0.002 | -0.10 | +0.51 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| size_value_20 | liquidity | PIT_SAFE | +0.026 | 1.04 | -0.003 | +0.006 | +0.003 | +0.31 | -0.00 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| illiquidity | liquidity | PIT_SAFE | +0.002 | 0.48 | +0.002 | +0.000 | -0.002 | -0.17 | +1.43 | SCREEN_PASS_GATE_FAIL |
| abnormal_volume | liquidity | PIT_SAFE | -0.007 | -0.46 | +0.002 | -0.006 | +0.006 | +0.03 | +0.38 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| earnings_yield | valuation | PIT_SAFE | -0.008 | -0.36 | +0.011 | -0.013 | -0.004 | -0.26 | -0.48 | SCREEN_PASS_GATE_FAIL |
| book_to_price | valuation | PIT_SAFE | -0.030 | -1.26 | +0.005 | -0.001 | -0.002 | -0.37 | +0.04 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| div_yield | valuation | PIT_SAFE | -0.018 | -0.83 | +0.009 | -0.020 | -0.001 | -0.30 | -0.57 | REJECTED_SCREEN (NO_INCREMENTAL_VALUE) |
| roe_proxy | quality | PIT_SAFE | +0.018 | 1.08 | +0.008 | -0.009 | -0.004 | +0.22 | -0.37 | SCREEN_PASS_GATE_FAIL |
| eps_ttm_growth | quality | PIT_SAFE | +0.035 | 2.19 | +0.004 | -0.000 | +0.002 | +0.37 | +0.22 | SCREEN_PASS_GATE_FAIL |
| mops_count_5 | event | PIT_CONDITIONAL | +0.014 | 0.32 | +0.001 | +0.000 | +0.000 | - | -0.04 | REJECTED_PIT |

Not obtained (NOT_AVAILABLE; see FACTOR_DATA_AUDIT.md): gross and operating margins, quarterly ROE/ROA, cash flow, debt ratio, margin trading, securities lending, disposition/watch-list stocks, complete ex-rights/ex-dividend histories, etc. No lawful, PIT-verifiable historical source accessible without login was found.

## Gate candidate details (12 OOS windows, official costs)

| Strategy | OOS Δ | 95% CI | DISC/VAL/HOLD Δ | Mean MDD (v1) | Worst window (v1) | post-day1 Turnover (v1) | Fees and taxes (v1) | Minimum Active Share | Median Sortino (v1) | CVaR95 1d (v1) | Random percentile (v1) | Violations | Sensitivity ×0.8–×1.2 | Cost stress ×1.5 / +20bp | Excess over placebo |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F_foreign_5 | +0.98 | [+0.05, +1.78] | +0.02/+1.45/+0.52 | 7.39% (7.90%) | -20.78% (-21.64%) | 0.058 (0.054) | 1,511,036 (1,501,761) | 0.318 | 4.53 (3.78) | -3.48% (-3.64%) | 76.0 (66.7) | 0 | +0.72…+0.92 | +0.98 / +0.98 | +0.28 pp, p=0.586 |
| F_rev_3m_yoy | +0.87 | [+0.36, +1.45] | +0.06/+1.03/+0.72 | 7.75% (7.90%) | -21.24% (-21.64%) | 0.038 (0.054) | 1,444,956 (1,501,761) | 0.320 | 3.87 (3.78) | -3.62% (-3.64%) | 76.4 (66.7) | 0 | +0.76…+0.88 | +0.88 / +0.88 | +0.17 pp, p=0.693 |
| A_REV3M+FOREIGN5 | +0.96 | [+0.17, +1.73] | -0.30/+1.17/+0.75 | 7.77% (7.90%) | -20.93% (-21.64%) | 0.048 (0.054) | 1,479,039 (1,501,761) | 0.318 | 4.15 (3.78) | -3.62% (-3.64%) | 75.9 (66.7) | 0 | +0.70…+0.99 | +0.96 / +0.96 | +0.39 pp, p=0.5 |

## Special checks

- **rev_3m_yoy**: Strongest single-factor IC5 (+0.056), but correlation with v1 scores is 0.79 (REDUNDANT). Literal gate pass; +0.17 pp after subtracting placebo, p=0.69.
- **foreign_5**: Low correlation with v1 (0.06, complementary), IC5 t 3.87, positive ΔIC in all three periods. Literal gate pass; +0.28 pp after subtracting placebo, p=0.59. The strongest candidate for continued shadow (paper) observation during the competition.
- **foreign_accel**: Positive ΔIC in all three periods, but portfolio OOS +0.37 pp and HOLDOUT −0.36 pp → G1/G2 fail.
- **dist_52w_high**: Positive ΔIC in all three periods, but portfolio OOS −0.07 pp → G1 fail, sensitivity FRAGILE.
- **Valuation**: earnings_yield (OOS −0.48 pp), roe_proxy (−0.37 pp), and eps_ttm_growth (+0.22 pp, G1/G5 fail) all failed; book_to_price and div_yield failed DISCOVERY screening. Value-factor IC was negative in this period. A new fetcher is also needed (G13 CONDITIONAL).
- **illiquidity**: OOS +1.43 pp, exceeding placebo p95, but failed G2 (incomplete cost-stress data) and G5 (negative HOLDOUT ΔIC); correlation with size −0.80 indicates small-cap exposure. Not adopted.
- **regime timing**: Taiwan index futures night session / overnight US equity returns were positively correlated with subsequent five-day equal-weight returns (0.16–0.27). This concerns exposure/cash decisions, not stock-selection factors; excluded from this round.

## Multiple testing

- 38 factors tested for IC (36 candidates + 2 v1 components) × 3 periods × 3 horizons.
- 1,948 portfolio backtests: 83 non-baseline, non-placebo strategy configurations; 15 placebo configurations; 1,756 at official costs, and 48 each at cost ×1.25 / ×1.5 / +10bp / +20bp.
- Selecting the best of 83 configurations can readily create an apparent improvement of roughly +1 pp per window through selection bias; placebo controls directly quantified this effect.
- Only 12 OOS windows (strongly driven by the same market conditions)→ **INSUFFICIENT_STATISTICAL_POWER**.

## Recommendations

1. Keep Quant v1 (Revenue YoY 0.70 / MoM 0.30) frozen; do not create Candidate v2.
2. During the competition, record foreign_5 / rev_3m_yoy ranking differences in daily paper reports as shadow metrics (research only, no effect on orders); reassess after accumulating more OOS windows.
3. For any future reassessment, require placebo p95 as a necessary criterion (proposed for the next gate revision, subject to separate approval).

## Report index

`research/factor_research/`: ACCEPTANCE_GATE.md, FACTOR_LITERATURE_REVIEW.md, FACTOR_DATA_AUDIT.md, FACTOR_IC_REPORT.md, FACTOR_ABLATION_REPORT.md, FACTOR_SENSITIVITY_REPORT.md, FACTOR_OOS_REPORT.md; Raw results `research/factor_research/results/`.
