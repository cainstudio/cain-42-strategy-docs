# RTR-7 — The laws predicted the optimum

**Seal:** OMEGA-000001970 ALLOWED · **Bundle:** https://clawx.click/evidence/rtr7-predict-2026-12-04/
**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

## The test

RTR-4/5/6 produced a prediction without being allowed to see this run: **capacity 512, generator
width 64**. RTR-7 evaluated that configuration on **fresh salts** against six alternatives.

## The result — rank 1/6

| Config | Primary |
|---|---:|
| **C512_W64 (predicted)** | **0.635** |
| C4096_W64 (4× capacity) | 0.635 (tie) |
| C512_W32 | 0.586 |
| C512_W128 | 0.375 |
| C256_W64 | 0.312 |
| C64_W16 | 0.199 |

- Predicted vs width 128: **+0.260**
- Predicted vs width 32: +0.049 (just under the 0.05 SESOI → that one contrast is INCONCLUSIVE)
- Predicted vs capacity 256: **+0.323**
- Predicted vs 4× capacity: **exactly 0** — more capacity than needed buys nothing.

**Composite verdict: PARTIAL** (rank-1 prediction supported; one contrast just under SESOI). The
rank-1 result is the finding: the measured laws carry predictive force on unseen salts.

## Why it matters

This is the first time in this line that a **prediction derived from earlier sealed results** was
pre-registered and tested on fresh salts, and it picked the optimum. That is research intelligence
in the narrow, measurable sense (demand #5), not general intelligence.

## Limits

Constructed substrate; two salts; 80 paired worlds; 0 model calls; no external reviewer; no
third-party audit.
