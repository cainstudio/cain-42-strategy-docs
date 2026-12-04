# FALSEWORK → KEYSTONE → CAIN-42 Loop
## Forensic Audit, Stress Test, Letter Grading, and Monetization Deep Dive

**Date:** 2026-11-05
**Scope:** the production loop (`cainwitness/`, `keystone/`, the CAIN-42 anchor + bundle/verifier, the live gateway routes, and the seven-product delivery factory in `cain_audit/`).
**Method:** run the code, not the documentation. Test suites, adversarial inputs, concurrency, live HTTP probes, a downloaded bundle, an offline verification, and a tamper test. Market claims are cited to the third-party source that made them.
**Owner of the loop:** FIRME AI CORPORATION. Team: Vincent Noriega (founder), Lena Noriega, Monica Diaz.

---

## 0. Bottom line

**The proof technology is genuinely strong. The business surface around it is not yet as strong as the technology.**

| Question | Answer | Grade |
|---|---|---|
| Can we sell the **Fabrication Audit** today? | Yes. The engine is live, deterministic, and the offer/checkout/refund terms are live. | **B+** |
| Can we sell the **$500 Loop Proof pilot** today? | Yes, if delivered by a human/CI actor. The `record` path needs no model key and produces a signed, offline-verifiable record. | **B** |
| Can we sell the **automated hosted “paste code → fixed + proved”** demo today? | **Yes, resolved 2026-11-05 23:00 UTC.** A real Opus 5.5 run produced `VERIFIED_FIX`, signed and anchored on cain-mr-02. See §11. | **A−** |
| Is the proof independently checkable? | Yes. A downloaded bundle verified offline with the pinned key; a one-byte change was rejected. | **A** |
| Is the whole loop ready for “the masses”? | For scan traffic, yes up to the documented limits. For model-backed fixing, not until a key and abuse controls exist. | **B−** |
| Is the repository releasable from a test gate? | Not as a single suite: the full suite exceeded 30 minutes at 13% on this host. A fast loop gate now exists. | **C** before, **B+** after |

**Overall grade for “ready to sell on LinkedIn today”: B (sell the audit and the pilot now; do not advertise the automated fixer yet).**
**Overall grade for the core proof technology: A−.**

The single most important sentence in this report: **the loop’s scarce asset is the proof, not the model.** The scan is useful; the signed, re-checkable closing of the loop is the thing a buyer cannot get from a diff or an LLM judge. Protect that and sell that.

---

## 1. What the loop actually is

```
DETECT   FALSEWORK (cainwitness)          deterministic pattern + AST checks; no model, nothing executed
ACT      frontier model or human/CI        proposes the complete fixed file
GUARD    keystone/guard.py                 public API preserved, no new network/exec/write/deps
PROVE    keystone/sandbox.py               independent reference test fails on old, passes on new
JUDGE    keystone/engine.py                VERIFIED_FIX only when every check holds, else NOT_VERIFIED
SIGN     keystone/engine.py                canonical JSON → SHA-256 → Ed25519, hash-chained ledger
ANCHOR   keystone/notary.py + CAIN-42      quorum receipt bound to the record hash (N=3f+1, Q=2f+1)
EXPORT   keystone/bundle.py                ZIP + standalone verifier + manifest + pinned-key instructions
AUDIT    keystone/audit.py                 separates current-standard proofs from legacy records
```

What it is **not**: a certification, a penetration test, a guarantee that code is correct, or an authorization system. Consensus co-signs evidence; it never makes an unauthorized action authorized.

---

## 2. Evidence gathered

### 2.1 Test baseline (before changes)

- Filtered loop suite: **5,188 passed / 14 failed / 3 errors**.
- Failures were real, not cosmetic: published offer drift, eight accessibility failures, 57 drifted substrate modules, a 1.4 s guard regression, `eval()` in a production-scanned tree, a timeout policy mismatch, and a stale generated report.
- The full repository suite could not complete: it hit a 30-minute timeout at **13%**, with the sovereign evolution suites dominating. That is a release-process defect: “run the full suite” is not a gate anyone will actually run.

**After the changes:** `bash scripts/verify_loop.sh --live` → **9,679 passed, 2 skipped, 0 failed in 4:49**; delivery self-test **7/7**; live endpoints 200; **LOOP GATE: GO**. This is the gate to run before every sale.

### 2.2 Live probes (cainstudio.online, 2026-11-05)

| Probe | Result |
|---|---|
| `GET /health` | 200, ~0.04 s |
| `GET /falsework.html` | 200; now one price book ($1,500 standard, $750 deposit, $500 pilot, $3,500 / $6,000) |
| `GET /linkedin.html` | 200; three-person team named; FIRME AI CORPORATION named |
| `GET /keystone/public-key` | 200; Ed25519 key published |
| `POST /keystone/scan-source` (fake `return 0.87`) | 200 in 13 ms; `PARTIAL`; `fixed_result` at line 2 |
| `POST /keystone/scan-source` (empty) | 400, fail-closed |
| `POST /keystone/scan-source` (30 KB) | 413, fail-closed (20,000-byte cap) |
| `POST /mcpgate-keystone/scan-source` | 200 in 32 ms; path-scope finding; risk 30 |
| `POST /codeguard-keystone/check` (`rm -rf /`) | 200 in 35 ms; `DENY`; `destructive_delete_root` |
| `POST /keystone/fix-source` | **503: live fixing is not switched on** |
| `GET /keystone/stats` | 9 records; 6 `VERIFIED_FIX`; **1** on the current v2 standard; chain valid |
| `GET /keystone/runs/{id}/bundle` | 200; 14 KB ZIP; manifest matched every file |
| Offline verifier, good bundle | `ALL RECORDS VALID`, exit 0 |
| Offline verifier, one changed byte | `TAMPERED OR INVALID`, exit 1 |

### 2.3 Stress and adversarial results

Executed with a harness (`/tmp/opencode/stress_loop.py`); no writes outside a temporary directory.

| Test | Result |
|---|---|
| Empty / whitespace / syntax error / null bytes / unicode / homoglyph / minified JS / base64 / deep nesting | All returned; no crash, no hang |
| 300,000-line file (1.8 MB) **before** the cap | **111 s** — a single upload could occupy a worker |
| 1.8 MB file **after** the cap | Refused immediately; grade `UNKNOWN`, never `REAL` |
| 425 KB real production file (`main.py`) | Scanned (under the 512 KB backstop) |
| Determinism, 40 sequential scans | 1 distinct result |
| 8 threads × 400 scans | 0.62–0.67 s total (~600 scans/s), 1 distinct result |
| Repository scan, 300 files | 0.58 s |
| Record with independent reviewer test | `VERIFIED_FIX`; Ed25519 signature valid; bundle manifest valid |
| Record with the fixing actor as test author | `NOT_VERIFIED`: “self_authored … cannot prove the fix independently” |
| Bundle ZIP, one changed byte | Rejected |
| ZIP member `../../escaped.json` | Rejected by the new zip-slip guard |

**Interpretation.** Small-input throughput is excellent and deterministic. Large-input behaviour was the one serious DoS defect and is now fail-closed at 512 KB (hosted route 20 KB). The remaining cost is CPU time per large file, not a correctness or safety failure.

---

## 3. Findings register

Severity: **P0** blocks a sale or a claim; **P1** limits growth or reliability; **P2** polish.

| ID | Sev | Finding | Evidence | Status / action |
|---|---|---|---|---|
| L-01 | P0 | Hosted ACT stage was disabled: no key, `/keystone/fix-source` 503, live flag absent | live probe; `.env` key names | **Resolved 2026-11-05 23:00 UTC.** Key installed, `LIVE` flag set, cost caps 8 model runs/day + 2/hour per visitor; live `VERIFIED_FIX` recorded and anchored |
| L-02 | P0 | Two price books: gateway $1,500/$750, clawx $2,500/$1,250, test $2,500, generator $2,500 | page diff; `stripe_deposit_link.json` | **Fixed.** Generator now emits $1,500 / $750 / $500; both sites identical; test updated |
| L-03 | P0 | No runnable release gate; full suite times out | 30 min, 13%, `EXIT=124` | **Fixed.** `scripts/verify_loop.sh`, `make loop-gate` (~4–5 min, prints GO/NO-GO) |
| L-04 | P0 | Legacy `VERIFIED_FIX` looked identical to a current-standard proof in the verifier | live bundle output | **Fixed.** Verifier now prints `standard=legacy/pre-v2 (legacy; not proof under the current standard)` |
| L-05 | P0 | Verifier did not recognise 3 signed schemas (`anchor`, `anchor.error`, `ledger-audit`) | `test_family_verify` failure | **Fixed.** Registered as artifact-free operational records |
| L-06 | P0 | 57 shared modules had drifted between `platform-gateway/` and `cain/substrate/` (packaged code could be stale or weaker) | parity test | **Fixed.** Synced gateway → substrate; 302 parity tests pass |
| L-07 | P1 | 1.8 MB input took 111 s; no engine-level cap | stress harness | **Fixed.** 512 KB backstop; `UNKNOWN`, never `REAL`; hosted 20 KB cap unchanged |
| L-08 | P1 | Detector is Python-first; TypeScript/JavaScript has partial checks, other languages unsupported | `checks_js.py`; TS probe | **Open.** Validate JS/TS precision before marketing parity; then add languages in order of demand |
| L-09 | P1 | Ledger is a single JSONL/SQLite on disk; no retention/rotation, no per-tenant loop isolation | `engine.LEDGER`, `/app/data/keystone` | **Open.** Add rotation + tenant-scoped ledgers before multi-customer volume |
| L-10 | P1 | Anchor depends on `CAIN_API_KEY`; a missing key silently downgrades to “signed but not anchored” | `notary.auto_anchor` | **Open.** Surface anchor status in every bundle and stats; alert if absent |
| L-11 | P1 | Homepage and live API tell different counts (campaign ledger “0 current” vs live ledger “1 current”) | `index.html`; `/keystone/stats` | **Open.** Label the dataset on the page; surface the 1 anchored v2 proof |
| L-12 | P1 | Demo endpoints are unauthenticated; fine for scans, unsafe once a paid model is behind them | route audit | **Open.** Add per-IP/day budgets, a global spend ceiling, and a challenge before enabling the model |
| L-13 | P1 | No third-party audit, no SOC 2, no certification | company records | **Open.** This is the main procurement objection; schedule a scoped review of the verifier + sandbox |
| L-14 | P1 | Generated sample report embeds the engine digest and goes stale whenever `engine.py` changes | report diff | **Fixed for now.** Add “regenerate sample” to the release checklist (now in the loop gate) |
| L-15 | P2 | 68 form controls had no accessible name; one test had a false-positive anchor regex | a11y suite | **Fixed.** 8,976 a11y checks pass |
| L-16 | P2 | `family_verify` on a ZIP said “unreadable”; auditors had to unzip first | live probe | **Fixed.** Direct ZIP verification, zip-slip guard, 4 new tests |
| L-17 | P2 | `cainloan` reasoning read timeout default (100 s) contradicted its own bounded-wait test | test | **Fixed.** 25 s default |

---

## 4. Letter grades by dimension

| Dimension | Grade | Why | What moves it to A |
|---|---|---|---|
| FALSEWORK detection | **B+** | Deterministic, benchmarked, precision ≥ 0.85 / recall ≥ 0.60 floors, no model, no execution; heuristic and Python-first | JS/TS precision data; language expansion; fewer false negatives on real repos |
| KEYSTONE proof spine | **A−** | Independent reference test, fix-safety guard, fail-closed `NOT_VERIFIED`, canonical hash + Ed25519 + chain | Model-agnostic actor adapter; durable multi-tenant ledger |
| CAIN-42 anchoring | **B+** | Real 4-replica BFT cluster, quorum receipt bound to the record hash | Anchor every record by default; publish liveness and quorum evidence per bundle |
| Evidence packaging / offline verifier | **A** | Self-contained ZIP, manifest, pinned-key discipline, tamper detected, ZIP verification, honest legacy labels | Third-party review of the verifier; independent reproduction |
| Delivery factory (`cain_audit`) | **A−** | 7 products; self-test delivers every one and verifies each bundle; failure issues nothing | More product-specific evidence depth; customer case studies |
| Live product surface | **C+** | Scan/MCP/codeguard live and fast; fix path 503; pricing and a11y fixed today; two ledgers confuse the story | Enable the fix path safely; one canonical stats story |
| Reliability / performance | **B** | Excellent small-input throughput and determinism; 111 s large-file defect fixed with a cap; full suite too slow | Cache AST traversal; publish p50/p95; run the loop gate in CI |
| Security posture | **B−** | Fail-closed everywhere, sandboxed proof, zip-slip guard; but no external audit, no SOC 2, demo endpoints open | Third-party audit + SOC 2 readiness + spend governor |
| Sales readiness | **B−** | Live Stripe links, a clear LinkedIn page, money-back guarantee, three-person team named | Model key or human delivery SLA; 2 named case studies; one live v2 proof above the fold |
| Monetization breadth | **B+** | Research-backed demand in 8+ adjacent fields; the loop maps to each | Focus: ship 2 offers, not 12; measure conversion before adding products |

**Overall: B for “sell today”; A− for the proof engine.**

---

## 5. Monetization deep dive: what else the proven loop can sell

The loop is a **proof-of-work-and-fix factory**. Any market where someone must answer *“is this code real, and can you prove the fix?”* is addressable. The research below is a snapshot; third-party market sizes vary by methodology and are not our forecasts.

### 5.1 AI code due diligence / M&A

**Demand.** Buyers and investors now diligence AI-generated and outsourced code. Boutique technical due diligence exists precisely because “the seller’s word” is not evidence. Deals run on 1–3 week windows.

**Offer.** *Code Reality Diligence Pack* — FALSEWORK scan + AIBOM-lite + 2–3 Fix + Prove records + signed bundle + live walkthrough. Price **$6,000–$15,000 per deal** (the existing $6,000 diligence tier is the floor).

**Why the loop wins.** A diligence firm can hand over a signed record the acquirer re-verifies offline. That is a different product from a PDF.

**Go to market.** Partner with 3 boutique software due diligence firms; offer white-label delivery at a wholesale rate. One partner can supply repeat deals.

### 5.2 Vibe-coding rescue and remediation

**Demand.** Published rescue ranges: roughly **$1,500–$4,000** for a small codebase, **$4,000–$11,000** medium, **$11,000–$28,000+** large; a **$3,000 audit vs a $30,000 remediation** is a normal split. The vibe-coding market is estimated at ~$4.7B in 2026, with $12.3B projected for 2027.

**Offer.** *Reality Check → Rescue*. The audit is the wedge; the loop proves each fix; the retainer is the annuity.

**Pricing.** $1,500 audit; $500 pilot credited toward it; $3,500 deep; remediation at $2,500–$7,500 per proved batch; $1,500–$4,000/month stabilization retainer.

**Why the loop wins.** The rescue competitor says “trust our senior engineers.” We hand over a test that fails on the old code and passes on the new, signed.

### 5.3 MCP / agent security reviews

**Demand signal is the strongest in the research.** Independent 2026 audits found **43%** of tested MCP servers vulnerable to command injection, **82%** of 2,614 implementations prone to path traversal, **32%** of 1,000 servers with a critical vulnerability, and **6.2%** of 2,023 repos with direct RCE/exfiltration paths. More than 40 MCP CVEs were disclosed January–April 2026; the official registry had ~9,652 records in May 2026; only ~8.5% of servers used OAuth.

**Offer.** *MCP / Agent Tool Review* at **$2,500 / $5,000** (already in the price book), plus continuous drift monitoring at **$1,000–$4,000/month**.

**Why the loop wins.** The deterministic scanner finds the tool-surface defect; Fix + Prove closes it; the bundle is what the buyer’s security team checks.

### 5.4 AI insurance underwriting

**Demand.** ISO/Verisk generative-AI exclusions took effect **January 1, 2026**; US generative-AI lawsuits rose ~137% in 2025. Underwriters now ask for an AI inventory, human-oversight controls, and evidence — not a questionnaire alone.

**Offer.** *Insurability Brief* at **$2,500 / $5,000** (existing), with the signed bundle as the technical file. Partner with brokers/MGAs; never promise a premium reduction.

**Honesty.** No insurer has adopted it. Sell “evidence for the underwriting conversation,” not “lower premium.”

### 5.5 Procurement evidence, AIBOM, EU AI Act

**Demand.** CISA/G7 published AI-BOM minimum elements in May 2026; SPDX 3.0 has an AI profile; CycloneDX has an ML-BOM profile. EU AI Act: GPAI obligations from August 2025, Commission enforcement from **August 2, 2026**, Annex III high-risk obligations from **December 2, 2027**. Organisations want evidence that survives a buyer’s questionnaire.

**Offer.** *Agent Safety Evidence Pack* ($1,500) and *Fleet Passport* ($2,500/$5,000 + $500/month) — both already exist. Add a machine-readable AIBOM export (CycloneDX/SPDX) as a paid add-on.

**Pricing note.** Compliance platforms list from ~$14,000/year for small teams; ISO 42001 organisational certification is commonly **$15,000–$50,000** in year one. A $1,500–$5,000 evidence pack is an easy first purchase.

### 5.6 CI/CD distribution and GitHub Marketplace

**Demand.** Security and code-quality apps are a proven marketplace: SonarQube Cloud shows ~349,594 installs; DeepSource ~52,227; CodeClimate ~28,675. GitHub pays developers **95%** of marketplace sales (5% fee).

**Offer.** *Agent-CI KEYSTONE* — a GitHub App/Action that runs FALSEWORK on the diff, emits SARIF, and optionally opens a Fix + Prove PR. Price **$49–$299/month** per repo/org, plus usage.

**Why now.** `repo-scan --sarif` and a workflow already exist. The missing piece is packaging and listing, not engine work.

### 5.7 Bug bounty and paid disclosure

**Demand.** HackerOne paid **$89.1M** to researchers from July 2025 to June 2026. Median real-world AI payouts are **$500–$2,500**, with critical infrastructure findings at **$10,000–$30,000**; Immunefi’s median critical is ~$20,000.

**Role for us.** Use bounty work as **lead generation and proof**, not as the core business: a public, patched MCP finding with a signed proof is a case study that sells audits. Keep the bounty stream capped at ~8 hours/week.

### 5.8 Certification and training

**Demand.** Individual AI-security certifications run **$295–$979** (CAISP $295; AAISM $575–$760; AIGP $550–$700; GIAC ~$979 exam). Organisations pay **$15,000–$50,000** for ISO 42001 certification.

**Offer.** A *Proof Engineer* workshop and certificate: teach teams to write an independent acceptance test, read a signed record, and verify a bundle offline. **$299–$999 per seat**, **$5,000–$15,000** private cohort.

**Why the loop wins.** The certificate is backed by a live artifact the student produces and verifies, not a multiple-choice exam.

### 5.9 Vendor certification: “KEYSTONE Certified”

This is the highest-leverage new field and does not exist as a category yet.

**Buyer.** AI coding tools, agencies, MCP server vendors, and outsourcers who need to prove their output is real and their fixes hold.

**Offer.** A certification mark + a public registry of signed proofs: **$5,000–$25,000/year**, plus **$250–$1,000 per certified proof**. The vendor gets a badge and a verifiable proof URL; we get distribution into their customers.

**Risk.** A certification mark creates reputational and legal exposure. Start with a **“Proof-Carrying Delivery”** mark (a narrower claim: the named proof verifies), not a general “secure” claim.

### 5.10 Regulated verticals and retainers

- **Fintech:** model risk management (SR 11-7 style) evidence; change-control proofs.
- **Healthcare:** AI feature validation with PHI-safe evidence; never claim HIPAA certification.
- **Legal:** agent incident reconstruction (Black Box) for counsel.
- **Defense / air-gapped:** offline verifier and local bundle are a natural fit; sovereign advisory at **$10,000–$100,000** per engagement.

**Recurring offer.** *Trust Desk* at **$1,500–$4,000/month** after 2–3 referenced audits: continuous scan, drift alerts, monthly signed evidence pack.

### 5.11 OEM / white-label / marketplace

License the proof spine to consultancies, MSSPs, and VC/PE diligence teams: **$1,000–$5,000/month** or a revenue share. They bring the customers; we provide the deterministic scan + signed proof + verifier. Requires two named case studies first.

### 5.12 Benchmark reports and data products

An annual *State of AI Code Provenance* report (aggregate, anonymised): sponsorship and **$299–$999** per report; a **$2,000–$10,000/year** badge for vendors. Only credible after a meaningful sample of scans; do not fabricate a dataset.

### 5.13 Non-dilutive funding

SBIR/STTR (NSF, DoD/DARPA/AFWERX), AI-safety grants, and competitions: **$50,000–$275,000** per award. The loop’s formal properties and offline verifier are a credible proposal core. This is the best six-figure, non-dilutive path.

### 5.14 What not to do

- Do not build more modules. The failure mode is breadth before revenue (2,000+ modules, 3 founder-attested customers, $193).
- Do not sell CAIN-42 as a general enterprise platform; sell the audit, the proof, and the fix.
- Do not claim SOC 2, ISO 42001, “certified,” “production-grade,” or insurer adoption.
- Do not advertise the automated fixer until a model key and spend controls are live.
- Do not chase the insurance or hardware-enclave channels without a partner.

---

## 6. Recommended product ladder (sell in this order)

| # | Offer | Price | Delivery | Why first |
|---|---|---|---|---|
| 1 | **Loop Proof pilot** | $500 | one module, one finding, independent test, signed record, bundle | Lowest friction; produces the case study |
| 2 | **Fabrication Audit** | $1,500 / $3,500 / $6,000 | repo scan + human review + signed report | Existing demand; 48 h |
| 3 | **MCP / Agent Tool Review** | $2,500 / $5,000 | tool-surface scan + patch + proof | Strongest 2026 demand signal |
| 4 | **Fix + Prove attach** | $500 / $1,500 / $2,500 | patch + independent test + signed record | Attach to every audit |
| 5 | **Code Reality Diligence Pack** | $6,000–$15,000 | M&A/investor pack + AIBOM + proofs | Highest ticket; partner-led |
| 6 | **Trust Desk** | $1,500–$4,000/mo | continuous scan + monthly evidence | Annuity after 2–3 audits |
| 7 | **Agent-CI (GitHub App)** | $49–$299/mo | SARIF + optional Fix + Prove PR | Distribution at scale |
| 8 | **KEYSTONE Certified** | $5,000–$25,000/yr | badge + public proof registry | Category creation; later |

**Rule:** never run more than three at once. Months 1–3: only 1, 2, 3 (+ 4 as an attach). Add 5–6 after three paid, referenced audits. Add 7 after two named case studies.

---

## 7. 30 / 60 / 90-day plan

### Days 1–30 — sell what is already live

1. **Resolve L-01.** Either install a model key (with a hard monthly spend cap) or publish that the pilot is delivered by a human/CI reviewer within 48 h. Do not leave the 503 unexplained.
2. **One canonical proof above the fold.** Put the current v2 anchored record and its bundle link on `/linkedin.html` and the homepage. Say “1 proof on the current standard, 5 legacy records kept but not counted.”
3. **Run `make loop-gate` before every sale.** It now covers the loop, the verifier, the offer and all seven products.
4. **100 personalized outreach messages per week** (20/day), 5 days. Target: founders/CTOs of AI-built products, platform leads wiring MCP, boutique diligence firms.
5. **Two offers only:** $500 pilot and $1,500 audit. Measure reply → call → paid.
6. **Publish one proof artifact per week** (a redacted scan + a signed record).

**Target:** 5 pilots, 2 audits, 1 MCP review → **$5,000–$10,000** collected.

### Days 31–60 — productize the repeatable sale

1. **Diligence Pack** with one boutique M&A/diligence partner; wholesale rate.
2. **Self-serve intake** for the pilot: Stripe → upload file + acceptance test → human review → signed bundle.
3. **Two named case studies** (with permission): before/after finding, test, bundle, verification time.
4. **Trust Desk** offer to every audit customer; do not discount below $1,500/month.
5. **Fix the remaining P1s:** ledger rotation, anchor visibility, JS/TS precision study.

**Target:** **$10,000–$20,000** collected; 2 referenced case studies.

### Days 61–90 — distribution and category

1. **GitHub App/Action** listing (95% payout). Start with the SARIF scan (no model cost), then the paid Fix + Prove tier.
2. **Certification pilot:** one private cohort of 8–12 engineers at $499/seat.
3. **Insurance broker partnership:** one broker, one redacted sample brief, no premium promise.
4. **SBIR/STTR application** (one, not five).
5. **Third-party review** of the verifier + sandbox; publish the scope and result.

**Target:** **$20,000–$35,000** collected; first recurring revenue; a distribution channel that does not depend on daily DMs.

---

## 8. What was changed in this session

| File | Change | Verification |
|---|---|---|
| `cain/exfiltration/trifecta_guard.py` | Fail-closed oversized-payload path; bounded destination scan | 50/50 guard tests pass; 1.4 s → milliseconds |
| `cainwitness/engine.py` | 512 KB engine backstop; returns `UNKNOWN`, never `REAL` | 1.8 MB input refused instantly; benchmark floors pass |
| `keystone/family_verify.py` | Verify a bundle ZIP directly; zip-slip guard; legacy-standard label; 3 schemas registered | 4 new ZIP tests; family verifier 8/8; forgery suite 11/11 |
| `scripts/falsework/publish_offer.py` | One price book: $1,500 / $750 / $500; 48 hours | Published offer test passes |
| `scripts/falsework/stripe_deposit_link.py` + JSON | Deposit is 50% of $1,500; pilot metadata recorded | Offer test asserts $750 and $500 |
| `platform-gateway/frontend/*`, `clawx-site/*` | 68 accessible names; `lang` added; stale $2,500 offer replaced | 8,976 a11y checks pass |
| `cain/substrate/*` | 57 modules synced to the gateway (canonical direction) | 302 parity tests pass |
| `cainloan/main.py` | Reasoning read timeout 100 s → 25 s | Bounded-wait test passes |
| `tests/*` | Price/locator/A11y/verifier expectations corrected; new ZIP tests | See the loop gate |
| `scripts/verify_loop.sh`, `Makefile` | Fast GO/NO-GO loop gate with optional `--live` | Gate run recorded below |

---

## 9. Honesty appendix

- **Customers and revenue:** 3 customers, $193 total, founder-attested and not independently verified. Not ARR. Not enterprise traction.
- **Patents:** none filed or granted (filing described by the owner as in progress; record it only when an application number exists).
- **Third-party audit / SOC 2 / certification:** none.
- **The detector is heuristic.** Determinism is not correctness. A `REAL` grade means none of the checks fired on the files analysed; it is not proof that the code is correct or secure.
- **The proof is only as strong as the reference test.** A weak or self-authored test yields `NOT_VERIFIED`; that is the design, not a bug.
- **Anchoring co-signs; it does not authorize.** A quorum receipt cannot make an unauthorized action authorized.
- **Market figures** are third-party estimates with different methodologies. They are demand signals, not our forecasts, and none is a valuation of this company.
- **The automated hosted fixer is now on** (since 2026-11-05 23:00 UTC), with hard cost caps. A live `VERIFIED_FIX` exists; quote that run, not a capability in the abstract.
- **The team is three people:** Vincent Noriega (founder), Lena Noriega, Monica Diaz. Never describe this as a one-person effort.

---

## 10. Final recommendation

Sell the **audit** and the **pilot** now. Keep the automated fixer off the marketing until a key and spend controls are live. Put the **one current-standard, anchored proof** where a buyer can click it. Run the loop gate before every sale. Then spend the next 90 days on **distribution (outreach + GitHub + partners)**, not on new modules.

The loop is good enough to sell. The company’s bottleneck is not the engine; it is the number of buyers who have seen a proof they can verify themselves.


---

## 11. Postscript — live model-backed proof (2026-11-05 23:00 UTC)

**L-01 is resolved, and the loop has now produced a real, anchored proof in production.**

- **Key:** a valid Anthropic key was installed in `.env` (mode 600, gitignored) and in the two gateway
  instances; the Anthropic SDK was installed into the gateway interpreter.
- **Cost controls:** `KEYSTONE_DAILY_CAP=8` model-backed runs per day and `KEYSTONE_PER_IP_PER_HOUR=2`.
  The scan-only routes keep their existing limits.
- **Run 1 (honest refusal):** an underspecified `score()` function produced `NOT_VERIFIED` — the model refused
  to invent a specification, and the reference test could not pass. The loop refused to certify it. This is the
  fail-closed behaviour working as designed.
- **Run 2 (proof):** `webhook.py` (constant-time signature check) → Claude Opus 5.5 → independent customer
  acceptance test failed before, passed after; guard passed → **`VERIFIED_FIX`** under
  `cain42.keystone.proof-standard.v2`, in 33.7 s.
- **Signed:** record `ks-20261105T225548Z-4f35c76d`, hash
  `171e88f4ee9cf58ca0d42a3eb28423d689a3858bde07f0254e584fa3f1fcd3ff`.
- **Anchored:** CAIN-42 cluster `cain-mr-02`, sequence **1526491**, n=4, f=1, quorum **3**; receipt binding
  verified against the record hash.
- **Published:** `https://cainstudio.online/evidence/keystone-live-2026-11-05/` (bundle, record, quorum
  receipt, standalone verifier) and the mirrored clawx.click path; changelogs on both sites; Verification
  Center; `ihvrk/evidence/keystone-live-2026-11-05/`.
- **Offline check:** the published bundle prints `ALL RECORDS VALID`; changing a byte prints
  `TAMPERED OR INVALID`.
- **Still true:** same-project acceptance test, not a third-party audit; it proves this fix, not the codebase;
  no SOC 2/ISO certification; no patent.

---

## 12. Postscript v2 — 2026-11-06 (point-in-time audit preserved, not rewritten)

The findings above were accurate on 2026-11-05. The open engineering caps **L-08, L-09, L-10, L-11 and L-12**
have since been closed with code, tests and a mechanical scorecard; L-03's gate now includes those suites and
the scorecard. See `docs/strategy/LOOP-EVOLUTION-2026-11-06.md` and
`artifacts/loop/loop_scorecard_2026-11-06.json`.

- **Loop internal engineering: A+++ (100/100)** by `scripts/loop_scorecard.py`, re-earned on every
  `bash scripts/verify_loop.sh`.
- **Sell-today: audit and $500 pilot** — the same verdict as §10, now with one canonical proof number
  (`GET /keystone/proof-status`) and a live strip on `/keystone-loop.html`.
- **Unchanged and still true:** no third-party audit, no SOC 2, no certification, no insurer, no patent;
  revenue remains founder-attested (3 customers, $193, not ARR). A+++ here is an **internal engineering**
  grade, not a certification or a production-readiness claim.
