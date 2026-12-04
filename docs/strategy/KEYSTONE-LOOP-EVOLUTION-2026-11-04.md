# FALSEWORK → KEYSTONE → CAIN-42: Forensic Audit & Maximum Loop Evolution

**Date:** 2026-11-04
**Scope:** `cainwitness/` (FALSEWORK), `keystone/` (KEYSTONE), the CAIN-42 evidence/anchor path, the campaign
runner, the public routes and the published evidence.
**Status:** implementation + measured results, not a forecast and not a valuation claim.

---

## 0. Executive verdict

The loop is the product, and the loop was open.

FALSEWORK could find real defects. KEYSTONE could fix a curated sample, prove it with a hand-written reference
test, sign the record and chain it. CAIN-42 could co-sign the record hash on the PBFT cluster. But on real
repositories the campaign called the fixing function with **no reference test**, so by the engine's own rule every
real-repo result was `NOT_VERIFIED`. The loop detected and acted, but never independently proved. At the same time
the **fix-safety** contract was unenforced: a model could repair the named defect while deleting a public function,
adding a dependency or opening a socket, and the record would still say `VERIFIED_FIX`.

Measured before this work:

| Fact | Value |
|---|---|
| Campaign ledger records | 31 |
| `VERIFIED_FIX` | 5 |
| `NOT_VERIFIED` | 26 |
| Of the 26, records whose only reason was "Claude API error / credit balance" | 12 |
| Those 5 `VERIFIED_FIX` records carrying an independent reference test | **0** |
| Those 5 records meeting today's standard | **0** |
| Those 5 fixes still matching the current repo file | **0** (all files changed since) |
| Guard checks on any record | **0** (the guard did not exist) |
| Public demo ledger records | 8 (5 `VERIFIED_FIX`, 4 with a reference test, all legacy) |

The loop was not a fraud; it was honest about its limits in the code and in the docs. But the evidence ledger could
be read as "five verified fixes" when the current standard would not verify them. That gap is now closed by
`standard: cain42.keystone.proof-standard.v2`, a fix-safety gate, a project-test proof, a ledger audit and a
per-record anchor.

**The moat is not the model and not the detector alone. The moat is the closing loop: a deterministic finding, a
reversible patch, an independent witness, and evidence that survives the vendor.** That is the only part a
competitor cannot copy by calling the same model.

---

## 1. What was actually broken (forensic findings)

### F-01 — The real-repo loop could not reach `VERIFIED_FIX`
`scripts/keystone_campaign/run_campaign.py` called `engine.fix_one(..., None)`. The engine correctly refuses to call
a fix verified without an independent reference test. So the campaign produced proposals, never proofs. The 5 legacy
`VERIFIED_FIX` records predate that rule.

**Impact:** zero current, reproducible, independent fix proofs on real code.

### F-02 — No fix-safety gate
The fixing step is told to keep public functions and add no dependencies/network/file writes. Nothing checked it.
A model that deletes `verify_token` and returns `True` elsewhere could pass its own test.

**Impact:** a green record could hide a regression or a new capability.

### F-03 — The retry only handled one failure
The loop retried once when the model's own test passed on the original. It did **not** retry when the reference test
failed on the fix, when FALSEWORK still reported the defect, when new blocking findings appeared, or when the fix
broke the public API. It recorded `NOT_VERIFIED` immediately.

**Impact:** avoidable failures; a model given the exact reason often repairs it.

### F-04 — Real-project capability was written and never merged
The `falsework-high-precision` worktree contained a complete commit (`dc65bab2d`) that passes the project's packages
to the sandbox, supports methods/classes and awaits async results, and hardens the remote-object boundary. It was
not in `HEAD`.

**Impact:** only standard-library, plain-function files could be proved.

### F-05 — Anchoring was a build step, not part of the loop
`keystone/trail.py` anchored the whole ledger after the fact, requiring an operator key and a manual run. A single
run had no receipt in its bundle. CAIN-42's contribution was real but disconnected from the record that earned it.

**Impact:** the "CAIN-42 + KEYSTONE + FALSEWORK" story was true in a build artifact, not in the per-run evidence.

### F-06 — No ledger-level truth audit
Nothing separated "authentic legacy record" from "meets today's standard". The five old `VERIFIED_FIX` records were
counted next to a v2 proof.

**Impact:** public and internal numbers could overstate the loop.

### F-07 — Two published artifacts were stale
The clawx copy of `vericoding-keystone-demo.js` was behind the cainstudio copy, and the published FALSEWORK sample
report did not match what the current engine produces. Both tests caught it.

**Impact:** the public evidence no longer matched the engine.

### F-08 — A real false-security bug, found by FALSEWORK
`platform-gateway/cain_self_verification.py` (`SecurityBoundaryAuditor`) returned `True` unconditionally from
`_check_auth`, `_check_tenant_scope`, `_check_validation`, `_check_rate_limit` and `_check_audit_logging`.
`audit_path()` then reported `is_secure=True` for every required control without observing anything.

**Impact:** a boundary audit that could never fail. This is the exact defect class FALSEWORK exists to find.

### F-09 — Pre-existing test failures (not introduced here)
`tests/test_keystone_family_products.py` has two failures at `HEAD`, reproduced in a clean worktree:
`swarm.prove(bad, good)` and `vibeguard.prove(code, clean)` return `verified=False`. They are unrelated to the
FALSEWORK/KEYSTONE loop work and should be handled by the family owner.

---

## 2. What was built (this session)

### 2.1 Merged real-project capability
`keystone/sandbox.py`, `keystone/engine.py` and `keystone/run.py` now accept `deps_dir`/`--deps`, support objects
that stay in the target sandbox, settle async results, and keep the judging side unable to truth-test or compare a
remote object. Tests: `tests/test_keystone_deps_1104.py`, `tests/test_keystone_remote_objects_1104.py`.

### 2.2 Fix-safety gate — `keystone/guard.py`
Deterministic, static, no execution. It refuses a fix that:

- removes or renames a public function, class, method or `__all__` entry;
- removes a parameter, adds a required parameter, or changes sync/async;
- adds a third-party import;
- adds network/process capability (`subprocess`, `socket`, `urllib.request`, `requests`, ...);
- adds `eval`/`exec`/`compile`/`__import__`, `os.system`, `sys.exit`, `os._exit`, `shutil.rmtree`;
- adds a file write (`open(..., "w"/"a"/"x"/"+")`).

Warnings (not blocks) cover a wholesale deletion and a no-op. Violations become `NOT_VERIFIED` reasons and are
recorded in `guard` on the signed record.

`tests/test_keystone_guard.py`: 15 tests.

### 2.3 Retry on a real failure — `keystone/engine.py`
The loop now retries when the fix is unsafe, still defective, breaks the reference test or introduces a new blocking
finding. The model receives the exact reasons. A weak test still gets the original one-shot retry; a second weak
test ends the round. `attempt_log` and `claude.attempts` make the round auditable.

`tests/test_keystone_loop_evolution.py`: 8 tests.

### 2.4 Project-test proof — `keystone/repo.py`
A real repository already has tests the model did not write. `verify_fix_with_project_tests` runs the project's tests
twice in a **throwaway git worktree** (never in the live tree), once with the original file and once with the fixed
file. It requires:

- at least one test that did not pass before and passes after;
- no test that passed before fails or errors after;
- no collection error on the fixed file.

It then appends a signed, chained `cain42.keystone.project-proof.v1` record naming its parent KEYSTONE record. The
standalone family verifier knows the schema and re-checks both code digests offline.

This is the missing independent witness for real code, and it costs **no additional model call**.

`tests/test_keystone_repo.py`: 6 tests (including regression, no-witness, changed-file and offline verification).

### 2.4b Detector-authored witness tests — `keystone/oracles.py`
The loop no longer needs a human reference test for the defect classes whose property is unambiguous:

- `rng_fabrication` → **determinism**: the same input must give the same answer on two calls.
- `fixed_result`, `unconditional_verdict`, `check_cannot_fail`, `always_pass`, `hardcoded_success_claim` →
  **input dependence**: two different inputs must not produce exactly the same answer.
- `unconditional_verdict`, `unverified_signature_count`, `fixed_result` with a signature-like parameter →
  **forgery rejection**: an invalid credential must not be accepted.

The test is generated from the **original** source and the finding, before the model runs. It is conservative: an
unknown parameter type, a method, an async function, `*args`/`**kwargs` or an unsupported check returns `None`, and
the loop stays `NOT_VERIFIED`. A generated test is only accepted when it fails on the original and passes on the
fix, so a weak oracle cannot create a false proof.

`tests/test_keystone_oracles.py`: 8 tests, including an end-to-end `VERIFIED_FIX` on a random metric and an
unconditional auth verdict with no caller-supplied test, and a weak-oracle rejection.

### 2.5 Repository CLI — `keystone/run.py`
```
python -m keystone.run repo-scan <dir> [--max-files N] [--include-tests] [--sarif <file>]
python -m keystone.run repo-fix <dir> --max N [--deps <dir>] [--reference-tests <dir>] [--verify] [--apply] [--anchor]
python -m keystone.run repo-verify <dir> <run-id-or-sequence> [--ledger <path>]
python -m keystone.run record <path> --fixed <file> --reference-test <file> --actor <name> --test-author <name>
python -m keystone.run anchor <run-id-or-sequence> [--ledger <path>]
python -m keystone.run ledger-audit [--ledger <path>]
```
`repo-fix --verify` closes the loop end to end: scan → rank → propose → sign → prove with project tests → sign.
`--apply` writes a proved fix atomically, with a `.keystone.bak` beside it and a `py_compile` check; it refuses when
neither the KEYSTONE record nor the project proof verified the fix, or when the file changed since it was read.
`repo-scan --sarif` emits SARIF 2.1.0 for GitHub code scanning and any SARIF consumer.

`record` is the human/CI actor path. It uses the same prover, guard and signature. Independence is explicit: a
reference test is `independent` only when its author differs from the actor; a self-authored test is recorded as
such and cannot produce `VERIFIED_FIX`.

### 2.6 CAIN-42 per-record anchoring — `keystone/notary.py`
`notarize()` posts `{digest: record_hash, request_id: run_id}` to `/api/v1/quorum/notarize` and validates the
receipt's binding: same digest, same request, `n >= 3f+1`, `quorum >= 2f+1`, `quorum <= n`, a sequence, a cluster
and a configuration hash. `anchor_record()` appends the receipt locally (fsynced). A receipt that does not bind is
never stored. The anchor is an add-on: the signature and chain stand without it.

`tests/test_keystone_notary.py`: 8 tests.

### 2.7 Ledger audit — `keystone/audit.py`
Separates current-standard proofs from legacy records, counts independent-test coverage, guard blocks and API
failures, and names every legacy `VERIFIED_FIX` that would not meet today's bar. It never rewrites a record.

`tests/test_keystone_ledger_audit.py`: 3 tests.

### 2.8 Public route and evidence improvements
- `POST /keystone/fix-source` accepts an optional independent `reference_test`; the model never sees it; the test is
  written to a temp file and run in a separate sandbox. Without it the record is `NOT_VERIFIED` and says why.
- `/keystone/runs/{run_id}/bundle` includes `quorum-receipt.json` when that run is anchored.
- `engine.scan()` now carries the offending `snippet` in the finding, so the evidence names the code, not just the
  line.
- `ledger_stats()` now exposes `verified_rate`, `guard_blocked`, `retried`, `model_seconds_total` and `schemas`.

### 2.9 Real bug fixed (dogfood)
`SecurityBoundaryAuditor` now takes an explicit `observations` map and a `db_path`; every check returns `True` only
when an observation for that `(method, path)` says the control is present. With no observation the audit fails
closed. FALSEWORK's re-scan of the fixed file: `REAL`, 0 findings.

`tests/test_cain_self_verification.py`: 5 tests.

### 2.10 Stale published artifacts and naming
- `clawx-site/vericoding-keystone-demo.js` synced from cainstudio.
- FALSEWORK sample report regenerated on both roots from the current engine.
- `scripts/falsework/publish_offer.py` now says **FIRME AI CORPORATION** (it had regressed to "FIRME AI").

### 2.11 Real defects the tightened loop found and fixed
The campaign re-scan was run after the fixes, not trusted from the old `findings.json`:

- `SecurityBoundaryAuditor` (three copies: `platform-gateway/`, `cain/substrate/`, `build/lib/`) claimed five controls
  present without observing any of them. Now it takes explicit observations and fails closed.
- Five BFT benchmark/soak scripts wrote `node_ed25519.pem` with default permissions and then ran `chmod -R a+rX` over
  the key directory. Keys are now created `0600` and re-chmodded to `0600` after the readable-tree step.
- `cain/legion/continuity.py`, `cain/govverify/enforcement.py`, `cain/substrate/identity_api.py` and
  `platform-gateway/identity_api.py` compared a digest/tenant with `==`. They now use `hmac.compare_digest`.
- `platform-gateway/academy_exam.py` returned a hard-coded `pass_percent: 90`; it now computes
  `round(100 * PASS_SCORE / TOTAL, 1)`.
- Two remaining campaign findings were reviewed and recorded as false positives with reasons
  (`mission3_range._opa_allows` is the range's explicit OPA stand-in; `govfederation/lab.py` compares a list of reason
  codes, not a secret).

After these fixes the campaign scan is **3,216 files, 8 CRITICAL / 22 MEDIUM raw**, all of which are the reviewed
fixture/false-positive categories above; the actionable count is **0**. The public dogfooding section was regenerated
from that scan and now says **0 actionable findings after exclusions, 0 current-standard proofs, 5 legacy proofs**.

---

## 3. Measured verification

| Suite | Result |
|---|---|
| FALSEWORK (`test_cainwitness`, benchmark, blind, evolution, precision, report) | **404 passed** |
| KEYSTONE loop (engine, guard, repo proof, oracle, notary, audit, deps, remote objects, sandbox, bundle, routes, trail) | **136 passed** in `/root/keystone-venv` |
| CAIN audit + product catalogue + site sync + self-verification | **53 passed** |
| BFT/identity/continuity/academy regression sample | **98 passed, 1 flaky failure** that passed when re-run alone |
| Campaign scan after fixes | 3,216 files; 8 CRITICAL / 22 MEDIUM raw; **0 actionable after reviewed exclusions** |
| Campaign ledger audit | 31 records, 5 legacy `VERIFIED_FIX`, **0 current-standard**, 5 without independent reference, 12 API failures |
| Live demo ledger audit | 8 records, 5 legacy `VERIFIED_FIX`, 4 with reference test, 1 without |

The audit is intentionally unflattering. That is the point: a proof system that flatters itself is not a proof
system.

---

## 4. The A+++ loop (target state)

```
DETECT   FALSEWORK: deterministic finding + snippet + stable fingerprint + severity
TRIAGE   rank by severity × reach × blast radius; dedupe; mark reviewed false positives with a reason
ACT      actor registry: frontier model, human engineer, or customer CI; code passed as data
GUARD    static contract: public API, dependencies, capabilities, file writes, exits
PROVE    (a) the independent reference test, isolated from the code it judges
         (b) the project's own tests, in a throwaway checkout
         (c) the model's own test, supporting evidence only
JUDGE    VERIFIED_FIX only when every required proof holds; otherwise NOT_VERIFIED with every reason
SIGN     canonical JSON → SHA-256 → Ed25519 → hash chain; standard recorded on the record
ANCHOR   CAIN-42 PBFT quorum receipt (N=3f+1, Q=2f+1), bound to the record hash
EXPORT   bundle: records + signed head + pinned key + standalone verifier + receipt + README
AUDIT    ledger audit against the current standard; legacy never silently promoted
```

**The five invariants of the loop**

1. **No independent witness, no verified fix.** The fixer's own test is never sufficient.
2. **No safety, no verified fix.** A repair may not break the public contract or add a capability.
3. **No rewrite of evidence.** A later proof is a new, signed, chained record.
4. **No overclaim.** Legacy records are labelled legacy; API failures are not verdicts.
5. **Consensus co-signs, never authorizes.** A quorum receipt is not a judgment about the fix.

---

## 5. Maximum-evolution roadmap

### Phase 1 — Close the loop (DONE this session)
- [x] Merge deps/classes/async support.
- [x] Fix-safety gate + retry.
- [x] Project-test proof + `repo-fix --verify`.
- [x] Human/CI actor path with explicit test independence.
- [x] Per-record CAIN-42 anchor + receipt in the bundle.
- [x] Ledger audit + v2 standard.
- [x] Public route accepts an independent test.
- [x] Dogfood a real FALSEWORK finding and fix it fail-closed (boundary auditor, BFT key permissions, constant-time
  compares, academy pass-percent).
- [x] Fix stale published artifacts and the corporate name; regenerate the public dogfooding section from a fresh
  scan with legacy proofs labelled.

### Phase 2 — Make it the default (next 30 days)
- [x] **CI distribution (initial).** `.github/workflows/keystone-loop.yml`: deterministic FALSEWORK scan + SARIF on
  every PR, and a manual one-fix job that runs `repo-fix --verify --apply` and uploads the signed ledger.
- [x] **Detector oracle library for the top checks.** `keystone/oracles.py` closes the common deterministic classes
  without a human test; a weak oracle is rejected by the prover.
- [x] **SARIF + PR annotation (initial).** `repo-scan --sarif` emits rule, level, line, snippet and a stable
  fingerprint per finding.
- [x] **Customer-test intake.** `keystone.run customer <path> --fixed <file> --acceptance-test <file>
  --customer <name>` records `reference_test_author=customer:<name>`, `reference_test_author_lab=customer` and
  `customer=<name>`. `/keystone/fix-source` accepts `test_author`, and `cain_audit.deliver` refuses a Fix + Prove
  delivery whose acceptance test is not declared independent. A customer test is independent of the model by
  construction; the declaration is recorded, not assumed.
- [x] **Auto-anchor every verified run.** `notary.auto_anchor` runs after every `VERIFIED_FIX` /
  `VERIFIED_BY_PROJECT_TESTS` record when `CAIN_API_KEY` is present, from `sample`, `stdin`, `file`, `record`,
  `customer`, `repo-fix` and `repo-verify`. A failed anchor is printed and recorded as an error entry; it never
  changes the verdict. **Live status (2026-11-05):** an operator free-trial key is provisioned in `.env` and the
  gateway forwards it; a v2 `VERIFIED_FIX` record (`ksh-20261105T112903Z-9befe643`, sequence 8) was anchored on
  `cain-mr-02`, cluster sequence 1493452, quorum **3/4**, and its bundle carries `quorum-receipt.json`. The key is a
  first-party operator key, not a customer. **Fixed while proving it:** the live receipt nests `n/f/quorum` under
  `membership`, which the verifier and the local anchor entry did not read; both now do, and a mismatched membership
  or a short member list fails closed.
- [x] **Cross-lab reviewer.** `keystone/actors.py`: a customer/human/CI author is independent; two different known
  model labs are `cross_lab` independent; the same lab or an unresolved name fails closed (`same_lab` /
  `unknown_lab`) and the record says so. Labs are **declared**, not verified; the signed record carries the
  declaration. A same-lab reference test is refused after the repair rounds so it cannot spend a paid retry.
- [x] **Deployment parity (found while anchoring).** Traefik load-balances `:8088` and `:8098`; `go-live.sh` now
  restarts and health-gates **both** gateway instances. On 2026-11-05 the green instance was still running the
  previous day's code, so half the public traffic could miss a fix. Evidence bundles are now `Cache-Control:
  no-store`; a bundle cached before anchoring was served without its quorum receipt.

### Phase 3 — Make it a business (90 days)
1. **Fix + Prove** at $500/$1,500/$2,500, sold on top of every Fabrication Audit. The deliverable is the signed
   bundle, not a diff.
2. **Fabrication Audit** at $1,500/$3,500/$6,000 using the same detector and the same evidence spine.
3. **Continuous loop retainer** at $1,500–$4,000/mo: weekly scan, fixed-and-proved queue, signed evidence pack.
4. **Only after two referenced audits:** self-serve scanner and OEM licensing.

### Phase 4 — Widen the moat (6–12 months)
- Multi-language: JavaScript/TypeScript already have `cainwitness/checks_js.py`; add `repo-scan` for JS/TS.
- Language-agnostic patch guard (tree-sitter) and SARIF-native output.
- Signed patch application via `git apply` in a throwaway worktree, with the bundle containing the exact diff.
- Per-tenant ledgers and a public transparency log (Rekor anchor of each ledger head).
- Third-party audit of FALSEWORK's precision/recall and the guard's bypass resistance.

---

## 6. Metrics that decide whether the loop is real

Track these weekly, never by hand:

| Metric | Definition | Target |
|---|---|---|
| `detection_precision` | reviewer-confirmed findings / all serious findings | > 0.85 |
| `detection_recall` | confirmed defects found / all known defects in the blind set | > 0.90 |
| `fix_proposal_rate` | files with a proposed fix / files with a finding | > 0.70 |
| `independent_verification_rate` | `VERIFIED_FIX` + `VERIFIED_BY_PROJECT_TESTS` / proposals | > 0.50 |
| `guard_block_rate` | unsafe proposals / all proposals | reported, not gamed |
| `regression_rate` | fixes that break a previously passing test / verified fixes | 0 |
| `time_to_proof` | median wall-clock from finding to signed proof | < 10 min |
| `cost_per_verified_fix` | model + compute cost / verified fixes | falling |
| `anchor_rate` | verified fixes with a quorum receipt / verified fixes | > 0.90 |
| `legacy_verified_without_reference` | legacy records that would not meet v2 | 0 going forward |

If `independent_verification_rate` stays low, the product is a scanner, not a proof business. If
`regression_rate` is non-zero, the guard is incomplete and must be extended before any customer delivery.

---

## 7. Honesty invariants (do not override)

- No third-party audit, no SOC 2, no certification.
- Customers remain founder-attested and small; do not describe revenue as ARR.
- The 5 legacy campaign `VERIFIED_FIX` records do **not** meet the v2 standard and are not counted as current.
- The agno run in `artifacts/keystone-real-bugs/2026-11-04-agno-delete` used a throwaway key, was not on the live
  ledger, and its reference test was written by the same session as the fix. It demonstrates the loop on real code;
  it is not an independent review.
- CAIN-42 consensus co-signs a hash. It cannot make an unverified fix verified, grant authority, or override a
  denial.
- The project-test proof is only as strong as the project's tests; it proves the tested behaviour, not the system.
- FALSEWORK is heuristic and deterministic. Determinism is not correctness.
- The team is Vincent Noriega (founder), Lena Noriega, Monica Diaz. Never describe this as a one-person effort.

---

## 8. Files that carry the evolution

| File | Role |
|---|---|
| `cainwitness/engine.py`, `checks_extra.py`, `checks_js.py` | DETECT |
| `keystone/engine.py` | ACT / PROVE / JUDGE / SIGN; v2 standard |
| `keystone/guard.py` | fix-safety contract |
| `keystone/sandbox.py` | isolated proof, deps, remote objects, async |
| `keystone/repo.py` | repo scan + project-test proof |
| `keystone/notary.py` | CAIN-42 quorum anchoring |
| `keystone/audit.py` | ledger truth audit |
| `keystone/bundle.py`, `family_verify.py` | EXPORT + offline verification |
| `keystone/trail.py` | ledger-wide CAIN-42 trail |
| `platform-gateway/routers/keystone_demo.py` | public loop surface |
| `scripts/keystone_campaign/run_campaign.py` | continuous loop |
| `tests/test_keystone_guard.py`, `test_keystone_repo.py`, `test_keystone_loop_evolution.py`, `test_keystone_notary.py`, `test_keystone_ledger_audit.py` | the new invariants |
