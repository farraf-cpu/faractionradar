# ISM Services PMI prediction — target 2026-12-03 (T-2)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-01T04:52:05.738531+00:00

## Final pick

**54.6** (diffusion index; 50 = expansion threshold)

- Regime: modest expansion
- 68% CI: [53.5, 55.7] · sigma source: prior (inverse-MAE)
- 95% CI: [52.4, 56.8]
- Lean vs consensus: in line with consensus
- Sub-models used: consensus, anchor

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | 54.6 | 1.1 pts |
| anchor | 54.5 | 2.7 pts |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of consensus + naive last-known
anchor. ISM Services PMI is not published on FRED (proprietary) so no trend
sub-model in v1. Same architecture as ISM Manufacturing predictor.

Services is ~70% of US GDP so market reaction to ISM Services surprises is
typically larger than ISM Mfg. Sub-index breakout is what traders watch:
Business Activity, New Orders, Employment. Headline PMI is a composite.

Phase 2 target: add S&P Global Services PMI (released 3-5 days ahead) as
a leading sub-model. S&P Global publishes preliminary "flash" and final
readings; final correlates ~0.75 with ISM Services headline.
