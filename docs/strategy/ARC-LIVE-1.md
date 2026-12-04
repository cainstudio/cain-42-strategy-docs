# ARC-LIVE-1 — BLOCKED_BILLING

**Seal:** OMEGA-000001966 ALLOWED · **Bundle:** https://clawx.click/evidence/arc-live-1-blocked-2026-12-04/
**Page:** `/arc-live.html` · **Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

## Result: blocked, not solved

A live-model ARC-AGI-2 campaign was run with `claude-haiku-4-5-20251001` under a **$3.00** hard cap.
**48 calls** completed, **$0.647901** estimated spend, then the provider returned
`Your credit balance is too low to access the Anthropic API.`

**No ARC solve is claimed.** A call being made is not a result; the run aborted before per-task rows
were written, so no per-task outcome was retained. This is a blocked record, published as a result.

## What the balance bought

Validated the live path end to end: real prompts, model-authored `transform(grid)` programs, an AST
import ban, isolated subprocess execution, a 5 s timeout, and a per-call ledger. The remaining
offline zero-LLM ARC result is **0/120**.

## Next live cycle needs

- Credit on the Anthropic key (the available balance is now exhausted).
- The same harness (`cain/arc_live/run.py`), with per-task rows persisted before any aggregate so a
  mid-run stop still yields a partial, honest result.

Team: Vincent Noriega (founder) and his two co-founders.
