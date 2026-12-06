# Consumer Credit prediction — target 2026-12-07 (T-1)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-06T23:13:03.581571+00:00

## Final pick

**+$15.6B** m/m Consumer Credit change (Fed G.19)

- Regime: healthy borrowing
- 68% CI: [+$11.3B, +$20.0B] · sigma source: prior (inverse-MAE)
- 95% CI: [+$6.9B, +$24.3B]
- Lean vs consensus: above consensus by $1.4B
- Sub-models used: consensus, trend

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | +$14.2B | $5.0B |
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

- **v1-simple-blend (2026-12-06)** — first ship.
