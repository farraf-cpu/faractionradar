# BOC Overnight Rate prediction - target 2026-12-09 (T-4)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-05T09:32:20.983735+00:00

## Final pick

**2.27%** BOC Overnight Rate

- 68% CI: [2.12%, 2.42%] · sigma source: prior (inverse-MAE)
- 95% CI: [1.97%, 2.57%]
- Lean vs anchor: hold expected
- Sub-models used: anchor


## Outcome distribution (source: `unknown`)

| Outcome | Probability |
|---------|-------------|
| +50bp hike | 0.6% |
| +25bp hike | 19.6% |
| hold | 59.5% **(modal)** |
| -25bp cut | 19.6% |
| -50bp cut | 0.6% |
| -75bp or deeper | 0.0% |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | - | 0.05pp |
| anchor | 2.27% | 0.15pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IRSTCI01CAM156N current-rate anchor. Point + sigma discretized over
25bp buckets via normal CDF for outcome probabilities.

## Positioning

First Phase 6 (CAD expansion) rate-decision predictor. BOC meets
~8x/year on Wednesdays roughly every 6 weeks. 25bp buckets match
FOMC/ECB/BOE/BOJ/RBA for UI consistency.

## Change log

- **v2-outcome-distribution (2026-12-05)** - first ship. Phase 6 CAD expansion opens.
