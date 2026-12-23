# Future Research Backlog

> Record ideas only; **do not implement in production** or change Quant v1 during the competition. Each item requires a new preregistered gate and explicit approval. AI-generated content, subject to human review.

| # | Idea | Source / Evidence | Status |
|---|---|---|---|
| 1 | Reevaluate foreign_5 / rev_3m_yoy **after the official competition ends**, using shadow records accumulated during the competition (`data/shadow_metrics/shadow_history.csv`): at least 40 new trading days and outperformance of a structurally matched placebo | Factor Research (INSUFFICIENT_EVIDENCE); shadow logging active | Observing |
| 2 | Use only ex-ante exposure signals visible before 19:30 the previous evening, such as known event dates, previous-day high volatility, and clusters of monthly revenue releases | Risk Overlay: overnight signals available only at 07:00 are largely reflected in opening gaps (10/15 case −4.76% / −5.65%) | Not started |
| 3 | Study cash policy: whether v1 breadth-regime cash (risk_off 10–18%) is itself effective or should be more neutral; compare against placebo | Risk Overlay found that v1 already held more cash during crash windows | Not started |
| 4 | Quantify discrepancies between competition VWAP fills and actual official settlement (slippage / voids), feeding back into simulation cost assumptions | DataPack `prev_day_orders` / `void_reasons` | Awaiting competition data |
| 5 | Use volatility and correlation of the 25-stock portfolio itself, rather than the universe index, in risk research; preregister the gate | Risk Overlay | Not started |

## Out of Scope

- Another large-scale factor mining or parameter search round (avoid multiple testing).
- LLM decisions on exposure, instruments, or weights.
