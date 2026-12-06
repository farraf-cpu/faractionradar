# Monthly Treasury Budget prediction — target 2026-12-10 (T-4)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-06T23:23:30.395957+00:00

## Final pick

**-$284.4B** federal surplus/deficit (Monthly Treasury Statement)

- Regime: wide monthly deficit
- 68% CI: [-$324.4B, -$244.4B] · sigma source: prior (inverse-MAE)
- 95% CI: [-$364.4B, -$204.4B]
- Lean vs consensus: no consensus
- Sub-models used: anchor

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | — | $15.0B |
| anchor | -$284.4B | $40.0B |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED
MTSDS133FMS same-month-last-year anchor. Year-ago is preferred over
3-mo mean because of strong quarterly tax-payment seasonality
(April surplus, Sep/Jan/Jun corporate quarterly payments).

## Positioning

Federal fiscal balance the market watches for Treasury supply guidance
and Fed liquidity effects. Wide deficits (< -$200B) pressure Treasury
issuance; surprising surpluses (rare, tax-season only) reduce
near-term supply. Debt-ceiling episodes make this print market-moving.

## Change log

- **v1-simple-blend (2026-12-06)** — first ship.
