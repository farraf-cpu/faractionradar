# Consumer Credit prediction — target 2026-12-07 (T-4)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-03T18:44:04.185951+00:00

## Final pick

**+$17.9B** m/m Consumer Credit change (Fed G.19)

- Regime: healthy borrowing
- 68% CI: [+$9.9B, +$25.9B] · sigma source: prior (inverse-MAE)
- 95% CI: [+$1.9B, +$33.9B]
- Lean vs consensus: no consensus
- Sub-models used: trend


## Empirical accuracy (live, from resolved predictions)

| Metric | Value |
|--------|-------|
| Prior MAE claim | 8.00 B |
| Resolved predictions | 2 |
| Empirical MAE | 5.3 B |
| Hit rate (ourCall closest) | 0% (0/2) |


## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | — | $5.0B |
| trend | +$17.9B | $8.0B |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED
TOTALSL 3-month m/m trend (millions-to-billions).

## Positioning

Federal Reserve G.19 report. Combined revolving (credit cards) +
non-revolving (auto + student loans) consumer credit outstanding.
Volatile series — student-loan reclassifications and auto-loan seasonal
shifts can flip signs month-to-month. Revolving-credit sub-index
(Phase 2) is the cleaner consumer-confidence signal.

## Change log

- **v1-simple-blend (2026-12-03)** — first ship.
