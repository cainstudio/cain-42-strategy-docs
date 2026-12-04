# FALSEWORK → KEYSTONE → CAIN-42 Loop — Customer-View Forensic Audit (2026-11-06)

**Method:** used the loop the way a buyer would — the live pages, the free scan, the $500 checkout link, a downloaded
evidence bundle verified offline and tampered with — then stress-tested the detector on **blind code written before
reading its rules**, and the delivery path on a hostile customer repository. Every number below was measured in this
session; nothing is carried over from earlier docs.

**Bottom line:** **sell the done-for-you $500 pilot and $1,500 audit on LinkedIn today. Do not sell a self-serve
"scan your code and know it's clean" product to the masses.** Overall grade today: **B−** (was not a B+/A+++).

---

## 1. Grades

| Dimension | Grade | Evidence (measured 2026-11-06) |
|---|---|---|
| FALSEWORK precision | **A** | 0 false alarms on 32 blind working files; the new rules fire 0 times on 3.6M lines (stdlib, site-packages, this repo) |
| FALSEWORK recall (blind) | **C** | Round 1: **8/20 (0.40)** before fixes; Round 2 (held out, written after fixes): **5/12 (0.42)**. JS/TS: 0/3 before fixes |
| KEYSTONE proof spine + offline verifier | **A** | Live bundle verifies with the pinned key; refuses the key inside the bundle; a changed verdict or author → `TAMPERED OR INVALID` |
| CAIN-42 anchoring | **A−** | 2/2 current-standard proofs anchored on `cain-mr-02`; only 2 current-standard proofs exist |
| Paid-delivery safety (`repo-fix --verify`) | **F → B+** | Customer pytest ran with the operator's full env (API keys) + network. Fixed: bubblewrap, no network, cleared env, fail-closed. Negative control proves the old leak |
| Live surface / load | **A−** | 450/450 HTTP 200 at concurrency 15; p50 240–420 ms, p95 ≤ 1.2 s, ~40 rps on a shared host (load ~6) |
| Buy path | **C** | Stripe $500 link is live; the post-payment intake (`/loop/*`) is **404 — not deployed**; `clawx.click/keystone-loop.html` 404 (not linked) |
| Test-gate reproducibility | **B** | In `/root/keystone-venv` 3 loop tests failed (venv lacks `websockets`; a JS loader assumed `querySelector`). Fixed the JS; the venv gap remains |
| Commercial proof | **D** | No named case study, no third-party audit; revenue founder-attested and small |

**About the 11-06 "A+++ (110/110)" scorecard:** its "precision 1.0 / recall 1.0" comes from a 30-case corpus that the
detector was fixed against the same day — a tuning set, not a measurement. **Do not quote it.** Quote the held-out
round-2 figure below.

## 2. The headline finding — what FALSEWORK really is

A **high-precision, low-recall** pattern detector. When it flags something, it is almost always right (0 false
alarms in 32 blind working files). It **misses roughly 6 in 10 fabrications** written in shapes it has not seen
(a model `predict()` returning a fixed dict, `is_admin(...) or True`, an uptime of `99.99` typed in, an
"encryption" that reverses bytes). Every blind round since 10-29 has shown the same thing; adding rules per round
fixes that round and barely moves the next.

**Sales consequence:** the free scan is a great *hook* ("look, it found this in 2 seconds") and a terrible
*guarantee*. A `REAL` grade means "none of these checks fired", never "your code is clean". The paid audit must
include a person reading the files that came back `REAL`, not only reviewing the findings.

## 3. What was fixed in this session

| Fix | Files | Proof |
|---|---|---|
| **P0:** project tests in `repo-fix --verify` now run under bubblewrap: no network, `--clearenv`, `/root` and `/home` hidden, interpreter read-only, checkout writable. No bubblewrap → the proof fails closed (`<sandbox>` error). Opt-out only with `KEYSTONE_UNSANDBOXED_PROJECT_TESTS=1` | `keystone/repo.py` | `tests/test_keystone_repo_sandbox_2026_11_06.py` (4 pass); unsandboxed control leaks the key, sandboxed does not; existing 5 end-to-end project-test proofs still pass |
| 6 Python rules for round-1 misses: tautological check (`a == a`, `len(x) >= 0`), typed-in metrics, verdict without work, typed-in test summary, allow-everything lambda, clock/hash posing as a score | `cainwitness/checks_extra.py` | round 1 now 20/20 + 20/20 clean (regression only) |
| JS/TS: verdict keys (`verified`, `clean`, `allowed`…), scanner-named functions, `Math.random()` attributed to the enclosing function, TS `Promise<{…}>` return types no longer mistaken for the body | `cainwitness/checks_js.py` | same |
| Proof-strip loader guarded for DOMs without `querySelector` | `platform-gateway/frontend/keystone-loop.js` | loop runtime test passes |
| Blind corpora kept as tests (round 1 regression, round 2 held out with a 0-false-alarm assert and a recall floor, not a claim) | `tests/falsework_blind_1106b_cases.py`, `tests/test_falsework_blind_2026_11_06b.py` | 41 pass |

Suites run: FALSEWORK 407 passed; KEYSTONE loop/repo/journey 32 passed (system Python); new tests 45 passed.

## 4. Not done — owner actions before/while selling

1. **Commit + deploy** the detector changes (the live gateway still runs the old detector): commit the files in §3, then
   `python3 scripts/ops/rolling_deploy.py --dry-run --who owner --why "FALSEWORK blind-round fixes"`, then without `--dry-run`.
   The `repo.py` sandbox is effective immediately for the CLI (it runs from the tree).
2. **Deploy `/loop/*`** (paid intake + order page) — or, until then, handle intake by email: Stripe's confirmation must
   not land on a 404. Check the payment link's after-completion URL in the Stripe dashboard.
3. Add `websockets` to `/root/keystone-venv` so the documented gate reproduces there.
4. Optional: publish `keystone-loop.html` on clawx.click (trifecta parity).

## 5. What to say on LinkedIn today

Say:
- "FALSEWORK flags code that pretends to work — hard-coded scores, checks that can't fail, success with no work done.
  When it flags something it is nearly always right. It does not catch everything, so a person reviews your repo too."
- "$500 Loop Proof pilot: one module, one finding, an acceptance test **you** own that fails on the old code and passes
  on the fix, a signed record, and a bundle you verify offline with our published key — no trust in us required."
- "$1,500 Fabrication Audit: deterministic scan + human review of every file, signed report, 48 h."

Do not say: "catches all fake code", "precision/recall 1.0", "A+++", "certified", "audited", "SOC 2",
"production-ready", or any customer/revenue number beyond the founder-attested figures.

### Draft post (honest, ready to paste)

> AI coding tools write code that *looks* finished: a fraud score from `random()`, a signature check that returns
> `True`, a scanner that sleeps two seconds and reports zero vulnerabilities.
>
> We built FALSEWORK to catch that pattern deterministically — no LLM judge. On blind code we never tuned on it
> raised **zero false alarms**, and it finds a meaningful share of the fakes in seconds. It doesn't find all of them,
> which is why a person reviews every audit.
>
> Then KEYSTONE closes the loop: fix → an acceptance test *you* own must fail on the old code and pass on the new →
> signed, hash-chained, co-signed by a Byzantine quorum, verifiable offline without trusting us.
>
> Paste a file into the free scan: cainstudio.online/keystone-loop.html
> Want one module fixed and *proven*? $500 pilot — link in comments.

## 6. Honesty appendix

Detector figures are from small blind sets (40 + 24 files) written by one auditor; treat them as indicative. No
third-party audit, no SOC 2, no certification. Consensus co-signs evidence; it never authorizes. Team of three —
Vincent Noriega (founder), Lena Noriega, Monica Diaz.

---

## 7. Re-grade after fixes and deploy (2026-11-06, ~20:45 UTC)

Deployed `deploy/20261106T200844Z` (both gateways); detector fixes verified live on repeated requests.

| Dimension | Before | After | What changed (measured) |
|---|---|---|---|
| FALSEWORK precision | A | **A** | 0 false alarms on 47 blind working files across three rounds |
| FALSEWORK recall (held out) | C (0.40) | **C+ (0.47)** | Round 3, written after all rules: 7/15 caught. Rounds 1–2 now regression sets (32/32 caught) |
| KEYSTONE proof + offline verifier | A | **A** | unchanged |
| CAIN-42 anchoring | A− | **A−** | unchanged |
| Paid-delivery safety | F | **A−** | sandboxed project tests, fail-closed, negative control |
| Live surface / load | A− | **A−** | 450/450 at c=15 |
| Buy path | C | **A−** | Stripe → `/loop-paid.html` (200) → intake → `/loop/orders` → private order page; payment checked server-side against Stripe; fake id → `paid:false`, malformed → 400. Upload input now has an accessible name |
| Test gate | B | **A** | venv deps installed; JS guard; substrate parity restored; a11y fixed |
| Commercial proof | D | **D** | only customers fix this — no code can |

**Overall: B− → B+.** The ceiling is not code any more: it is held-out recall (~half of unseen fakes) and the
absence of a named customer result. The fastest grade-raiser is the first paid pilot delivered with permission
to name the customer.

**Quote:** "No false alarms on blind code; catches about half of unseen fabrications automatically; a person reviews
the rest." Never quote rounds 1–2 (tuned).

clawx.click still has no `/keystone-loop.html` (needs a Traefik route change by the owner; nothing links to it).
