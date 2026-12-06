# Wholesale Inventories prediction — target 2026-12-09 (T-3)

**Model version:** `v1-simple-blend`
**Published:** 2026-12-06T23:06:31.550730+00:00

## Final pick

**+0.8%** m/m Wholesale Inventories

- Regime: wholesale buildup
- 68% CI: [+0.57%, +1.07%] · sigma source: prior (inverse-MAE)
- 95% CI: [+0.32%, +1.32%]
- Lean vs consensus: no consensus
- Sub-models used: trend

## Sub-model breakdown

| Sub-model | Value | Historical MAE |
|-----------|-------|----------------|
| consensus | — | 0.15pp |
| trend | +0.82% | 0.25pp |

## Method

`v1-simple-blend`: inverse-MAE-weighted mean of FF consensus + FRED
WHLSLRIMSA 3-month m/m trend.

## Positioning

Merchant wholesalers inventories — the leading sector in the
inventory-cycle chain. Full report ~day 9 (~1 week before Business
Inventories). Wholesalers absorb demand shocks first before feeding
back into mfg orders. Wholesale-to-sales ratio (Phase 2) is the
sharper signal for demand-vs-stock imbalance.

## Change log

- **v1-simple-blend (2026-12-06)** — first ship.
