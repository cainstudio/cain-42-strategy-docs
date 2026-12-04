# CAIN-42: real benchmarks and external review — plan (2026-11-24)

FIRME AI CORPORATION · CAIN-42 · AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL

Purpose: move the organism's self-improvement evidence from constructed tasks to real, externally defined problems,
under the same governance (MCPGate on every model call and execution), preregistration, sealing and offline verification —
and get one result reproduced by someone outside the team.

## Status today

| Step | Status | Evidence |
|---|---|---|
| E173: self-selected solving process on real MATH (Level 5) and HumanEval | RUNNING (2026-11-24) | `artifacts/e173/`, preregistered `bfcaea11c` |
| SWE-bench Verified / Lite | BLOCKED | needs per-repository Docker environments (heavy for the production host) and roughly $20-60 of model calls for a meaningful sample; current key balance ~$5 |
| ARC-AGI-2 (public evaluation set) | NOT STARTED | data is public; needs a program-synthesis solver and a budget for model calls |
| External reproduction of E172 | NOT STARTED | review package published with E172 (`EXTERNAL_REVIEW_PACKAGE.md` pattern); no reviewer engaged |

## 1. SWE-bench (real software)

- **Variant:** SWE-bench Verified (500 human-validated issues) — start with a 50-issue preregistered subset, then scale.
- **Infrastructure:** a separate build host (not the production VPS) with Docker and ~200 GB disk; the official `swebench` harness
  produces the pass/fail verdicts — CAIN never scores its own patches.
- **Organism self-improvement on top:** the E172 pattern — the organism selects its own repair process (localisation strategy,
  test-first reproduction, patch review, budget allocation) on a development subset, at a fixed model-call budget per issue;
  confirmatory comparison vs the original process on sealed issues; replication on a second subset.
- **Governance:** every model call and every container run authorised through MCPGate; patches applied only inside the
  evaluation containers; signed per-issue receipts; OMEGA-sealed bundle.
- **Budget:** owner authorisation needed (estimate $20-60 for 50 + 50 + 25 issues with a small model; more with a larger one).
- **Honesty rule:** report the official harness numbers exactly; never compare to leaderboard entries that used different models or budgets.

## 2. ARC-AGI-2 (abstraction and reasoning)

- **Variant:** public evaluation set (120 tasks) — not the private leaderboard, and it must never be described as an official ARC Prize score.
- **Approach:** program synthesis (the model writes a Python transformation, executed in the sandbox against the demonstration pairs; only programs that reproduce every demonstration are submitted), with the organism selecting its own search process on the public training set.
- **Budget:** estimate $10-30 at a small model; owner authorisation needed.

## 3. External reproduction of E172

- **What to reproduce:** E172's confirmatory comparison (self-selected improvement process vs the earlier process) from the
  published bundle, plus a re-run of the replication from the frozen commit.
- **What we provide:** the signed bundle, the answer key, the offline verifier (no CAIN imports), the preregistration, and —
  under NDA, because the research source is not public — read access to the frozen commit for the re-run.
- **Who:** an independent academic or industry researcher in ML evaluation or AI safety with no financial tie to FIRME AI CORPORATION.
- **Deliverable:** a signed written report, published unedited beside the bundle as `EXTERNAL_REVIEW_REPORT.md`, whatever it concludes.
- **Outreach:** to be sent by a person on the team after owner approval (CAIN never sends outreach itself).

## Order

1. Finish E173 (real MATH + HumanEval, running now) and publish it, positive or negative.
2. Owner decides budget and host for SWE-bench; build the separate evaluation host.
3. Send the E172 review invitation (owner approval).
4. ARC-AGI-2 public-evaluation run.
