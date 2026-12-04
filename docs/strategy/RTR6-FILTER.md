# RTR-6 — Is the width-128 collapse noise?

**Seal:** OMEGA-000001969 ALLOWED · **Bundle:** https://clawx.click/evidence/rtr6-filter-2026-12-04/
**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

At capacity 512 and width 128 (5 generations, 2 salts × 20 worlds):

| Arm | Primary |
|---|---:|
| W64_REC (reference) | **0.601** |
| W128_REC (unfiltered) | 0.362 |
| W128_SUP2 (min support 2) | 0.371 |
| W128_SUP3 (min support 3) | 0.363 |
| W128_UTIL (coverage retention) | **0.429** |

**Verdict:** `FILTER_RECOVERS` supported (+0.067 from utility retention); `MATCHES_WIDTH64`
**not supported** (−0.172, far outside the 0.05 margin).

**The finding:** the collapse is *partly* low-support noise and *partly* a generator-ordering
effect. At width 128 the support ranking changes which bridges are mined, so post-hoc filtering
cannot restore what width 64 found. Breadth is not monotone in this generator; width must be chosen,
not maximised.

This completes the two-factor picture: capacity bounds the ceiling while scarce (RTR-4); generator
width bounds it once capacity is sufficient, but only up to an optimum (RTR-5); over-breadth is a
different failure that filtering only partly repairs (RTR-6).
