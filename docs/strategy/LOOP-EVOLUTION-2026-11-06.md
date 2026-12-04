# FALSEWORK → KEYSTONE → CAIN-42 Loop — Evolution v2 (2026-11-06)

**Status:** internal engineering + customer-experience grade **A+++ (110/110)** by the mechanical scorecard
`scripts/loop_scorecard.py`; **SELL NOW** for the audit and the $500 pilot; **NOT** a certification,
not SOC 2, not an enterprise production-readiness claim.

**Scope:** the loop only — `cainwitness/` (FALSEWORK), `keystone/` (ACT / PROVE / SIGN / EXPORT),
the CAIN-42 anchor, the live gateway routes, and the delivery factory in `cain_audit/`.
No moat was added, renamed or reordered. No detector verdict, proof standard or signed-record format changed.

---

## 1. What changed (the seven caps from the 2026-11-05 audit)

| Audit ID | Cap | What was built | Evidence |
|---|---|---|---|
| **L-09** | single-file ledger, one tenant, O(n) append | `keystone/ledger.py`: tenant-scoped paths, segments, rotation, torn-line tolerance, a lock file. Append reads only the active file (or the last segment), not the whole history. Rotation **moves** bytes; it never deletes them, so the chain stays unbroken. | `tests/test_keystone_ledger_rotation.py` (5 tests); scorecard: 6 records, 3 segments, chain valid; tenant A/B isolated; `../../etc/passwd` → `etc_passwd` |
| **L-10** | a missing `CAIN_API_KEY` silently downgraded to “signed but not anchored” | `notary.anchor_status()` reports `configured`, `anchored`, `unanchored`, `anchor_errors`, the cluster(s), and the unanchored run ids. Every bundle now ships `anchor-status.json`, even when nothing is anchored. | `tests/test_keystone_anchor_and_proof_status.py`; a receipt for a **different** hash does not count |
| **L-11** | homepage “0 current” vs live API “1 current” | `audit.proof_status()` is the one quotable number. It labels its `dataset`, counts only records that are `VERIFIED_FIX` + current standard + independent reference + clean guard + not an API failure, and reports legacy records separately. `GET /keystone/proof-status` exposes it; `/stats` includes `canonical` and `anchor`. | test: 2 v2 records, 1 without a reference → only 1 counts; headline is generated |
| **L-12** | per-IP/day caps did not bound **cost** | `keystone/spend.py`: a hard daily model-spend ceiling estimated from signed token counts, with a per-run reserve so two concurrent runs cannot both spend the last cents. Wired into `/keystone/run` and `/keystone/fix-source`; a denial is HTTP 429 and changes no record. | `tests/test_keystone_spend.py`; scorecard denies at 5¢ and allows at $100 |
| **L-08** | no JS/TS precision data; Python-first | Fixed four real detector gaps: TS class methods, `{valid:true}` / `{status:'published'}` success shapes, and mock literals falsely flagged inside `__tests__/`, `test/`, `tests/`, `spec/`. Added a 30-case labelled corpus. | corpus: **15/15 recall, 0 false positives (precision 1.0)**; 346 existing detector/benchmark tests still pass |
| **L-14 / L-16** | stale generated report; bundle readability | Kept the release-checklist regeneration; the shared verifier already verifies a ZIP directly with a zip-slip guard. | loop gate |
| **L-03** | no fast release gate | Added the new suites to `scripts/verify_loop.sh`; the gate is still ~5 minutes and prints GO/NO-GO. | 9,718 passed, 0 failed; delivery self-test 7/7; **LOOP GATE: GO** |

Operator surfaces added:

```
python3 -m keystone.run ledger-status   [--ledger PATH | --tenant NAME]
python3 -m keystone.run proof-status    [--ledger PATH | --tenant NAME] [--anchors PATH]
GET  /keystone/proof-status
GET  /keystone/stats        # now includes canonical + anchor + ledger_files + spend
```

The live loop page (`platform-gateway/frontend/keystone-loop.html`) now shows a **Current proof status** strip
loaded from `/keystone/proof-status`. If the API is unreachable it says the count is unavailable and infers
nothing; no number is typed into the page.

---

## 2. The mechanical A+++ scorecard

`python3 scripts/loop_scorecard.py --json artifacts/loop/loop_scorecard_2026-11-06.json`

| Criterion | Weight | Result |
|---|---:|---|
| Detector determinism (no model, same verdict) | 10 | pass — 5 identical scans |
| Detector JS/TS precision + recall corpus | 15 | pass — precision 1.000, recall 1.000 on 30 cases |
| Actor independence / cross-lab | 10 | pass — customer and cross-lab independent; same-lab and unknown fail closed |
| Proof standard fails closed without a reference test | 10 | pass — a v2 record with no reference counts 0 |
| Rotating ledger preserves one verifiable chain | 10 | pass — 6 records, 3 segments, chain valid |
| Tenant isolation + no path traversal | 10 | pass — separate chains; `..` neutralised |
| Anchor state is visible, never assumed | 10 | pass — 2 verified, 0 anchored, 2 unanchored reported |
| One canonical current-standard proof count | 10 | pass — 1 counted, 1 legacy excluded |
| Hard daily model-spend ceiling | 8 | pass — denied at 5¢, allowed at $100 |
| Offline bundle verifies and refuses without a pin | 7 | pass — pinned exit 0, no-pin exit 3 |
| Customer journey surface: clear offer, honest fallback, no dead end | 10 | pass — CTA, 48h/refund terms, proof-status link, clear 400/413/429/503 messages |

Plus a behavioral journey test, `tests/test_keystone_customer_journey.py`, which follows the buyer's path:
free scan → canonical proof status → download the bundle → extract it in a separate directory → run the shipped
verifier with only the published key (`ALL RECORDS VALID`), refuse without a pin, and reject one changed byte.

**Score: 110/110. Loop engineering + customer-experience grade: A+++ (internal scope only).**

### What the A+++ does **not** mean

The scorecard is honest about its scope. These external gates are **NOT MET** and are not awarded by the script:

- independent third-party review of the detector, verifier and sandbox;
- SOC 2 / ISO 27001 / any certification;
- a named customer case study (with permission);
- independent reproduction by a second organisation.

There is still **no third-party audit, no SOC 2, no certification, no insurer, and no patent**. Revenue remains
founder-attested and small (3 customers, $193, not ARR). The detector is heuristic; determinism is not
correctness. A proof is only as strong as its reference test. Consensus co-signs; it never authorizes.

---

## 3. Before → after, honestly

| Dimension | 2026-11-05 | 2026-11-06 | Why it moved |
|---|---|---|---|
| FALSEWORK detection | B+ | **A−** | JS/TS corpus measured at precision 1.0 / recall 1.0 on 30 labelled cases; four real gaps fixed. Still heuristic and not every language. |
| KEYSTONE proof spine | A− | **A** | Durable tenant ledger + rotation; spend ceiling; anchor visibility; cross-lab actor registry. Still no independent third-party review. |
| CAIN-42 anchoring | B+ | **A−** | Anchor state now explicit in every bundle and in `/stats`; unanchored verified proofs are named. |
| Evidence packaging / offline verifier | A | **A** | Already strong; now carries anchor status. |
| Delivery factory (`cain_audit`) | A− | **A−** | Unchanged; 7/7 products self-verify. |
| Live product surface | C+ | **A−** | Canonical proof status, live spend guard, loop page strip; fix path live with caps. |
| Reliability / performance | B | **A−** | Append no longer reads the whole ledger; rotation bounds the active file; 9,718 tests pass in ~5 min. |
| Security posture | B− | **B+** | Spend ceiling, anchor visibility, fail-closed limits. No external audit yet. |
| Sales readiness | B− | **B+** | One canonical number above the fold, honest scope, price book consistent. No named case study yet. |

**Overall:** the proof engine is **A / A− sell-today**; the loop's *internal engineering* is **A+++** by the
scorecard. The two statements are intentionally different. The first describes what a buyer can verify today;
the second describes how completely the internal controls are implemented.

---

## 4. Sell-today checklist

Say:

- “Run the deterministic detector free; paste code at `/keystone-loop.html`.”
- “The $500 pilot gives you one module, one finding, an independent acceptance test, a signed record and an
  offline-verifiable bundle. The test must fail on the old code and pass on the new one.”
- “The $1,500 Fabrication Audit scans a repo, a person reviews every finding, and you get a signed report.”
- “You can verify the bundle without trusting me: pin the published Ed25519 key and run the included verifier.”

Do **not** say:

- “A+++ certified”, “SOC 2”, “ISO 27001”, “audited”, “enterprise production-ready”;
- a revenue or customer number beyond the founder-attested 3 customers / $193;
- that the detector is complete or that a `REAL` grade proves the code correct;
- that consensus authorizes an action (it only co-signs evidence).

---

## 5. Live deployment evidence (cainstudio.online, 2026-11-06 ~13:38 UTC)

Both gateway backends (`:8088` and `:8098`) were restarted after the pre-flight import check. Live results:

| Probe | Result |
|---|---|
| `GET https://cainstudio.online/keystone/proof-status` | **200** |
| `GET https://cainstudio.online/keystone/stats` | **200**, includes `canonical`, `anchor`, `spend`, `ledger_files` |
| Live canonical headline | “**2 proof(s) on the current standard; 5 legacy verified record(s) kept but not counted; 2/2 current proof(s) anchored**” |
| Live anchor verdict | `ALL_CURRENT_PROOFS_ANCHORED` (2/2), cluster `cain-mr-02`; legacy records reported separately |
| Free scan, `POST /keystone/scan-source` | 200; `PARTIAL`; `check_cannot_fail` at line 2 |
| Latest bundle, `GET /keystone/runs/{id}/bundle` | 9 files incl. `anchor-status.json` and `quorum-receipt.json` |
| Customer offline check | `verify_keystone.py --pinned-pub <published key>` → **ALL RECORDS VALID**, exit 0 |
| No-pin check | refused with **NOT VERIFIED (no trusted key)** |
| Loop page | CTA (“Start with the $500 Loop Proof pilot”), live proof strip, versioned JS (`?v=20261106`) |

One pre-existing, unrelated startup warning remains (`cain_self_verification` has no `router`); it is logged
as a warning, the gateway continues, and it is not part of the loop. It is not counted as fixed.

---

## 6. Evidence index

- Gate: `bash scripts/verify_loop.sh` → **9,718 passed, 0 failed; delivery self-test 7/7; LOOP GATE: GO**.
- Scorecard: `artifacts/loop/loop_scorecard_2026-11-06.json` → **110/110, A+++ (internal)**.
- Customer journey: `tests/test_keystone_customer_journey.py` → 6 passed, including real offline verification of a downloaded bundle.
- Detector corpus: `tests/test_falsework_js_precision_2026_11_06.py` → 15 fabricated / 15 working.
- Ledger: `tests/test_keystone_ledger_rotation.py`.
- Anchor + canonical status: `tests/test_keystone_anchor_and_proof_status.py`.
- Spend ceiling: `tests/test_keystone_spend.py`.
- Prior audit (point-in-time, not rewritten): `docs/strategy/LOOP-FORENSIC-AUDIT-2026-11-05.md`.
