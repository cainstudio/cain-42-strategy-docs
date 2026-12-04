# RTR-8 — The optimum transfers to a second substrate

**Seal:** OMEGA-000001972 ALLOWED · **Bundle:** https://clawx.click/evidence/rtr8-cross-2026-12-04/
**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

## The test

RTR-4/5/6 predicted **capacity 512, width 64**, and RTR-7 confirmed it rank 1 on `perm_deep`.
RTR-8 tests whether that rank-1 prediction **transfers to a different substrate** — the
`boolean_circuit` domain (different semantics, same array interface) — on fresh salts.

## The result — rank 1/6 again

| Config | Primary (boolean_circuit) |
|---|---:|
| **C512_W64 (predicted)** | **0.764** |
| C4096_W64 (4× capacity) | 0.764 (tie) |
| C512_W32 | 0.690 |
| C512_W128 | 0.583 |
| C256_W64 | 0.558 |
| C64_W16 | 0.497 |

- Predicted vs width 128: **+0.181**
- Predicted vs width 32: +0.074
- Predicted vs capacity 256: **+0.206**
- Predicted vs 4× capacity: **0** (more memory than needed buys nothing)

Composite preregistered verdict: **PARTIAL** (rank-1 holds; one contrast under the 0.05 SESOI).

## What this adds

The capacity/breadth law is **not substrate-specific**: the same predicted configuration is rank 1
on a second compositional substrate. That is the strongest offline generality result in this line.

## Limits

Two constructed substrates; two salts each; 0 model calls; no external reviewer; no third-party
audit.
