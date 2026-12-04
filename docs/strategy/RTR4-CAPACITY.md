# RTR-4 — The capacity law of multi-generation RSI

**Seal:** OMEGA-000001964 ALLOWED · **Bundle:** https://clawx.click/evidence/rtr4-capacity-2026-12-04/
**Page:** `/rtr4.html` · **Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

## Result

With an identical mining policy and budget, only the store bound changes:

| Store bound | Sealed primary |
|---:|---:|
| 16 items | 0.005 |
| 32 | 0.026 |
| 64 | 0.118 |
| 128 | 0.224 |
| 256 | 0.567 |
| unbounded (~180) | 0.567 |

Spearman(log2 capacity, capability) = **0.886**. End-to-end gap **+0.562**. A 256-item store is
non-inferior to the unbounded reference **at this scale and substrate**.

## The series

RTR-1: capacity binds (0.576 vs 0.188). RTR-2: composition is not compression (0.191 vs 0.199).
RTR-3: partitioning is worse (0.076 vs 0.194). **RTR-4: capability rises monotonically with
capacity, and saturates at the scale of the substrate's reachable behaviours.**

**The combined law: capability is set by stored distinct behaviours; selection cannot substitute
for storage, and once the reachable behaviour set is covered, more storage stops paying.**

## Disclosures

- A1/A2: two aborted launches (a `cap_of(FROZEN)` bug; a >30 min scale) produced no retained
  measurement. Before any result the design was re-scaled (5 generations, 24 worlds/salt, k=24);
  same committed salts.
- Analysis correction: the noninferiority hypothesis H06 was first decided by the SESOI rule and
  Holm-adjusted; it is now decided by its CI bound and excluded from Holm. Rows unchanged.
- Constructed substrate; one host; 0 model calls; no external reviewer; no third-party audit.
