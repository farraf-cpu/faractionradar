# Empire State Manufacturing prediction — target 2026-12-15 (T-7)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-08T04:37:47.745720+00:00

## Final pick

**+13.6** Empire State General Business Conditions

- Regime: solid regional expansion
- 68% CI: [+8.6, +18.6] · sigma source: prior (inverse-MAE)
- 95% CI: [+3.6, +23.6]
- Lean vs consensus: no consensus
- Sub-models used: trend

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | — | 4.0 pts |
| trend | +13.6 | 5.0 pts |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of consensus (~4 pts) + FRED
GACDISA066MSFRBNY 3-mo trend (~5 pts). Empire State releases ~15th of
month — first regional Fed survey ahead of ISM Manufacturing on the 1st
business day of the following month.

## Positioning

Empire State is one of five regional Fed manufacturing surveys (Empire,
Philly, Dallas, Kansas City, Richmond). Weighted composite of the five
correlates ~0.85 with ISM Mfg headline. Empire is the earliest to publish
each month, so it's the leading edge of the regional composite signal.

## Phase 2 targets

- **New Orders sub-index** — Empire's New Orders leads national manufacturing
  by 1-2 months
- **Feed into ismmfg predictor** — as a leading sub-model alongside Chicago PMI

## Change log

- **v1-simple-blend (2026-09-03)** — first ship. 23rd event covered.
