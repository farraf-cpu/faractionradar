# Core CPI prediction — target 2026-12-10 (T-7)

**Model version:** `v1.2-simple-blend`
**Published:** 2026-12-03T18:54:15.736735+00:00

## Final pick

**+0.2%** m/m Core CPI (ex food + energy)

- Regime: on-target core inflation
- 68% CI: [+0.07%, +0.37%] · sigma source: prior (inverse-MAE)
- 95% CI: [-0.08%, +0.52%]
- Lean vs consensus: no consensus
- Sub-models used: trend

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | - | 0.08pp |
| cleveland_fed | - | 0.06pp |
| trimmed_mean | - | 0.10pp |
| trend | +0.22% | 0.15pp |

## Method

`v1.1-simple-blend`: inverse-MAE-weighted mean of FF consensus +
Cleveland Fed daily nowcast (when CPI cycle active) + FRED CPILFESL
6-month m/m trend.

## Positioning

Core CPI (ex food + energy) is the Fed's actual inflation focus.
Headline CPI is noisier from oil/food volatility; Core CPI strips
those to show underlying inflation trend. Sticky-Fed indicator —
prints >0.3% m/m sustain hawkish pressure; <0.2% opens easing path.

## Change log

- **v1-simple-blend (2026-12-03)** — first ship.
