# Factor Ablation Report

> AI-generated content, subject to human review. Research only; Quant v1 (`config/strategy_quant_v1.yaml`) was not modified. Main statistics use official costs and paired comparisons with Quant v1 over the same windows.

Only two candidates remain after the computable gate conditions (G1/G3/G4/G5/G7–G11): `rev_3m_yoy` (revenue) and `foreign_5` (foreign institutional investors). Therefore, perform only the necessary ablation:
Revenue only (= Quant v1) / v1 + rev_3m_yoy / v1 + foreign_5 / v1 + both (0.2 each). The nine originally planned family combinations (REV / INST / TREND / LIQ) were not executed because their members had already failed computable conditions and the results could not change the gate conclusion (gate unchanged).

| Strategy | DISC Δ | VAL Δ | HOLD Δ | Mean OOS Δ | Median OOS Δ | OOS 95% CI | OOS Win Rate | Excess over placebo (pp) | permutation p |
|---|---|---|---|---|---|---|---|---|---|
| Revenue only (Quant v1) | 0 | 0 | 0 | 0 | 0 | - | - | - | - |
| v1 + rev_3m_yoy | +0.06 | +1.03 | +0.72 | +0.87 | +0.42 | [+0.36, +1.45] | 83% | +0.17 [-0.67, +0.98] | 0.693 |
| v1 + foreign_5 | +0.02 | +1.45 | +0.52 | +0.98 | +1.05 | [+0.05, +1.78] | 83% | +0.28 [-0.63, +1.26] | 0.586 |
| v1 + rev_3m_yoy + foreign_5 | -0.30 | +1.17 | +0.75 | +0.96 | +0.65 | [+0.17, +1.73] | 75% | +0.39 [-0.56, +1.45] | 0.5 |

Δ unit: return percentage points per window (pp). Excess over placebo = candidate Δ − average placebo Δ in the same window (single factor against 10 single-noise factors; combination against five double-noise factors).

**Conclusion:** The two-factor combination does not outperform either factor alone (OOS +0.96 pp vs +0.98 / +0.87 pp) and is −0.30 pp in DISCOVERY (only one of 11 windows wins). All improvements occur in VALIDATION / HOLDOUT, while pure noise factors also show +0.6–+0.7 pp in the same period. After accounting for noise, none of the three is statistically significant (p 0.50–0.69). Improvement cannot be attributed to any specific factor.
