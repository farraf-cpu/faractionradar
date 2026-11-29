# Construction Spending prediction — target 2026-12-01 (T-2)

**Model version:** `v1-simple-blend`
**Published:** 2026-11-29T22:54:16.510813+00:00

## Final pick

**+0.5%** m/m Construction Spending (total, nominal)

- Regime: modest expansion
- 68% CI: [+0.21%, +0.70%] · sigma source: prior (inverse-MAE)
- 95% CI: [-0.03%, +0.94%]
- Lean vs consensus: below consensus by 0.35pp
- Sub-models used: consensus, trend

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | +0.80% | 0.30pp |
| trend | -0.01% | 0.40pp |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED
TTLCONS 3-month m/m trend.

## Positioning

Nominal outlays across residential + nonresidential + public
construction. 2-month data lag makes trend competitive with consensus.
Residential-vs-nonresidential split (Phase 2) is where the leading
signal lives — housing pipeline vs manufacturing/infra pipeline
diverge under different macro regimes.

## Change log

- **v1-simple-blend (2026-11-29)** — first ship.
