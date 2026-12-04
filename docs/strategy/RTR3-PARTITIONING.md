# RTR-3 — Partitioning does not recover a bounded library

**Seal:** OMEGA-000001961 ALLOWED · **Bundle:** https://clawx.click/evidence/rtr3-partitioning-2026-12-04/
**Page:** `/rtr3.html` · **Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

## The triad is complete

Three sealed experiments at an identical search budget and substrate:

| Repair | Result |
|---|---|
| RTR-1: no eviction (capacity) | GROW **0.576** vs recency-64 **0.188** |
| RTR-2: compose items to fit 64 | DISTILL64 **0.191** vs recency **0.199** |
| RTR-3: reserve a quota per regime | PART64 **0.076** vs recency **0.194**, GROW **0.584** |

None of the three bounded-memory repairs recovers the unbounded library. Recency, composition and
regime partitioning all fail; partitioning is the worst of the three.

**The law: the ceiling is set by the number of stored distinct behaviours, not by how the bounded
set is chosen.** Selection, compression and partitioning are bookkeeping; they cannot manufacture
capability that was never stored.

## What this means for the RSI programme

At this substrate the honest next step is not another retention heuristic. It is either
(a) genuinely larger memory, or (b) a substrate whose tasks need fewer distinct behaviours.
Repeating retention variants would be counting, not science.

## Honest status

16,128 generation-experiments across RTR-1/2/3; 0 model calls; verifier 109/109 on RTR-3; tamper
8/8. `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`. Team: Vincent Noriega
(founder) and his two co-founders.
