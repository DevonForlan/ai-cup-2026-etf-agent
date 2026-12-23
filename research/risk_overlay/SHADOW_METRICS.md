# Shadow Metrics — foreign_5 / rev_3m_yoy (Research Only)

> AI-generated content, subject to human review. Research only; `config/strategy_quant_v1.yaml`, production scheduler, competition_day, DataPack integration, and official prediction logic were not modified; no commit was made at the time of the original report.

Tool: `research/risk_overlay/shadow_metrics.py` (manual execution only; not invoked by any production script). For each trading day T: compare v1 scores against v1 + 0.2 × candidate, recording rank differences, top-25 changes, next-day (VWAP T → close T) and five-day (VWAP T → close T+4) return differences. It **does not affect** official D-Plan, BUY / SELL, Quant v1, paper ledger, or scheduler.

Outputs: `research/risk_overlay/results/shadow_log.csv`, `reports/shadow_metrics/shadow_YYYY-MM-DD.json`.

## Backfill 2026-09-01–2026-10-15 (30 Trading Days; Five-Day Returns Available for 26 Days)

| Metric | foreign_5 | rev_3m_yoy |
|---|---|---|
| Score Spearman vs v1 (mean) | 0.973 | 0.994 |
| Top-25 overlap (mean) | 21.2 | 24.7 |
| Next-day return difference (mean, pp) | +0.02 | +0.01 |
| Five-day return difference (mean, pp) | +0.33 | -0.01 |
| Days with five-day return difference > 0 | 20/26 | 2/26 |

Five-day returns overlap (adjacent days share four days), and the sample is extremely small. Use only to accumulate evidence, not as a basis for decisions. rev_3m_yoy barely changes the top 25 (high overlap with v1).

Suggested use: manually run `--from <current date>` after the daily 17:00 evaluation. Scheduling requires separate approval (no scheduler modified during this round).
