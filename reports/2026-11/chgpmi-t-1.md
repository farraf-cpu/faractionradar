# Chicago PMI prediction — target 2026-11-30 (T-1)

**Model version:** `v1-simple-blend`
**Published:** 2026-11-29T22:16:15.381579+00:00

## Final pick

**54.6** Chicago Business Barometer (0-100 diffusion index)

- Regime: modest regional expansion
- 68% CI: [52.4, 56.8] · sigma source: prior (inverse-MAE)
- 95% CI: [50.3, 59.0]
- Lean vs consensus: in line with consensus
- Sub-models used: consensus, anchor

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | 54.2 | 2.5 pts |
| anchor | 55.3 | 4.0 pts |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of consensus + naive anchor.
MNI Chicago Business Barometer is subscription-only (not on FRED), so no
trend sub-model in v1. Same architecture as ISM Mfg/Svc predictors.

Chicago PMI leads ISM Manufacturing by ~2 business days (releases last
business day of month; ISM Mfg is 1st business day of following month).

## Phase 2 targets

- **National ISM Mfg cross-check** — historical Chicago→ISM correlation is
  ~0.75; use Chicago as a nowcast input to ISM Mfg predictor
- **New Orders sub-index** — Chicago publishes sub-indices; New Orders leads
  headline by 1-2 months

## Change log

- **v1-simple-blend (2026-09-03)** — first ship. 22nd event covered.
