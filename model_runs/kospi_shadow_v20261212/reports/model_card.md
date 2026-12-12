# KOSPI SHADOW COACH v4.0 — Model Card

## Status

**RESTRICTED_SHADOW**  
`signal_enabled=false`

## Current research prediction

- Candidate target date: 2026-12-14
- Intraday-up probability: 0.4644
- Research direction: FLAT
- Timing valid: False
- Actionable: **false** — Model promotion gate is closed; research output only.

## Validation

- OOS observations: 3661
- Model Brier: 0.248896
- Expanding-prior baseline Brier: 0.249795
- Brier improvement: 0.000899
- Bootstrap probability of beating baseline: 0.956
- Probability predictions are shrunk toward the training prior using inner time-series CV.

## Data

- Target provider: `yahoo_unofficial_fallback`
- Official target: `False`
- Target range: 2010-01-04 to 2026-12-10
- Factors: nasdaq, sox, sp500, us10y, us2y, usdk_rw, vix
- Collection warnings: 1

## Operating design

- Weekly/full mode performs leakage-controlled validation and refits the model.
- Daily/predict mode reuses the validated state and only refreshes data and the next-session probability.
- This remains a research system and does not execute trades.
