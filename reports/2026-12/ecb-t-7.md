# ECB Rate prediction - target 2026-12-17 (T-7)

**Model version:** `v2-outcome-distribution`
**Published:** 2026-12-10T01:31:10.712640+00:00

## Final pick

**2.50%** ECB Deposit Facility Rate

- 68% CI: [2.25%, 2.75%] · sigma source: prior (inverse-MAE)
- 95% CI: [2.00%, 3.00%]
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
| anchor | 2.50% | 0.25pp |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED
ECBDFR current-rate anchor. Consensus MAE tight on rate-decision days
because analysts converge on likely move; anchor is no-change baseline.

## Positioning

First Phase 2 (EUR expansion) predictor. ECB Governing Council meets
~8x/year. Deposit Facility Rate is the primary ECB policy rate since
2022. Phase 2 target adds outcome distribution + eurodollar futures
implied rate similar to FOMC v2.

## Change log

- **v1-simple-blend (2026-12-10)** - first ship. Phase 2 EUR expansion opens.
