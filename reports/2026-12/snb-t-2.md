# SNB Policy Rate prediction - target 2026-12-10 (T-2)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-08T12:02:52.395455+00:00

## Final pick

**-0.04%** SNB Policy Rate

- 68% CI: [-0.34%, 0.26%] · sigma source: prior (inverse-MAE)
- 95% CI: [-0.64%, 0.56%]
- Lean vs anchor: hold expected
- Sub-models used: anchor


## Outcome distribution (source: `unknown`)

| Outcome | Probability |
|---------|-------------|
| +50bp hike | 10.6% |
| +25bp hike | 23.3% |
| hold | 32.3% **(modal)** |
| -25bp cut | 23.3% |
| -50bp cut | 8.7% |
| -75bp or deeper | 1.9% |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | - | 0.05pp |
| anchor | -0.04% | 0.30pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IR3TIB01CHM156N current-rate anchor. Point + sigma discretized over
25bp buckets via normal CDF for outcome probabilities.

## Positioning

First Phase 8 (CHF expansion) rate-decision predictor. SNB meets
~4x/year (quarterly). 25bp buckets match
FOMC/ECB/BOE/BOJ/RBA for UI consistency.

## Change log

- **v2-outcome-distribution (2026-12-08)** - first ship. Phase 8 CHF expansion opens.
