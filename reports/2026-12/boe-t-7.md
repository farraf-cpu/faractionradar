# BOE Bank Rate prediction - target 2026-12-17 (T-7)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-10T07:29:10.431271+00:00

## Final pick

**3.99%** BoE Bank Rate

- 68% CI: [3.74%, 4.24%] · sigma source: prior (inverse-MAE)
- 95% CI: [3.49%, 4.49%]
- Lean vs anchor: hold expected
- Sub-models used: anchor


## Outcome distribution (source: `unknown`)

| Outcome | Probability |
|---------|-------------|
| +50bp hike | 6.7% |
| +25bp hike | 24.2% |
| hold | 38.3% **(modal)** |
| -25bp cut | 24.2% |
| -50bp cut | 6.1% |
| -75bp or deeper | 0.6% |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | - | 0.05pp |
| anchor | 3.99% | 0.25pp |

## Method

`v2-outcome-distribution`: inverse-MAE blend of FF consensus + FRED
IUDSOIA (SONIA) current-rate anchor. Point + sigma discretized over 25bp
buckets via normal CDF integration for outcome probabilities.

## Positioning

First Phase 3 (GBP expansion) rate-decision predictor. BoE MPC meets
~8x/year. Bank Rate is the primary policy instrument. Distribution
covers standard hike50/hike25/hold/cut25/cut50/cut75+ outcomes.

## Change log

- **v2-outcome-distribution (2026-12-10)** - first ship. Phase 3 GBP expansion opens.
