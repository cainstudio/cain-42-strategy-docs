# FIRME AI CORPORATION — 2027 Business Strategy: 12 Investments on the 7 Moats

Written 2026-11-10. CAIN-42 is a Byzantine trust fabric; this document decides where FIRME AI CORPORATION puts its time and money in 2027 so the fabric earns as much as possible.

**Starting point (measured 2026-11-10):** $115 collected ever in Stripe, $19 a month recurring, 2 paying customers, 0 PROOFLOOP orders, 0 GitHub App installs. The engineering is strong (306/306 PROOFLOOP and jail tests pass). The market does not know the company exists. Every choice below therefore favors **cash soon and proof that compounds** over new building.

**Rules this plan obeys** (from `CAIN-AS-A-BUSINESS-OPERATOR-PLAYBOOK.md`):
- Every investment maps to one of the 10 canonical revenue streams. No 11th stream is added.
- Never run more than three revenue streams at once; the stage gates decide when the next one opens.
- No new CAIN modules unless a paying customer needs them.

---

## The 12 investments, ranked

| # | Investment | Moats used | Stream | Price | 2027 realistic | 2027 stretch |
|---|---|---|---|---|---|---|
| 1 | **MCP / AI Agent Security Review** (the cash engine) | 2, 5, 6 | 2 | $2.5k / $5k / $7.5k | $105k | $240k |
| 2 | **PROOFLOOP GitHub App** (self-serve) | 4, 6 | 7 + 5 | $99 / $299 a month + $500 per proven fix | $50k | $150k |
| 3 | **Bug bounties + responsible disclosure with PROOFLOOP** | 6 | 9 | $500–$10k per finding | $10k | $40k |
| 4 | **Trust Desk retainer** (continuous monitoring) | 1, 7 | 3 | $1.5k–$4k a month | $72k | $200k |
| 5 | **Fabrication Audit** (FALSEWORK on AI-built code) | 4, 6 | 1 | $1.5k / $3.5k / $6k | $37k | $90k |
| 6 | **Signed Evidence / Compliance Pack** | 4 | 4 | $2k–$10k per pack | $32k | $100k |
| 7 | **Agent spend guard + kill switch** (agents that move money) | 5, 7 | 3 add-on | $2.5k setup + $500 a month | $15k | $75k |
| 8 | **MCPGate design-partner pilots** (runtime gateway in the customer's cluster) | 1, 2, 3, 5 | 3 → 8 | $2k–$5k a month pilot | $0–$30k | $150k |
| 9 | **White-label / OEM licence of the proof engine** to security firms | 4, 6 | 8 | $1k–$5k a month or revenue share | $12k | $60k |
| 10 | **"PROOFLOOP Verified" benchmark report + badge** | 1, 4 | 10 | $299–$999 a report; $2k–$10k a year per badge | $5k | $40k |
| 11 | **Non-dilutive funding: SBIR / DARPA / AI-safety grants** | all 7 | funding, not a stream | $150k–$300k per award | $0 (if not awarded) | $275k |
| 12 | **Credibility assets:** signed IP assignment, third-party pen test, SOC 2 Type I, one provisional patent | all 7 | cost, not revenue | spend ≈ $15k–$45k | unlocks #1, #8, #9 | — |
| | **Total revenue (excluding grants)** | | | | **≈ $340k–$370k** | **≈ $1.15M** |
| | **With one grant awarded** | | | | | **≈ $1.4M** |

**Low case:** under $100k if the daily selling does not happen. The table is a model built from the stated prices and volumes, not a forecast.

---

## Why each one, and what already exists

### 1. MCP / AI Agent Security Review: the cash engine
- **What it sells:** for one MCP server or agent, a per-tool verdict on which calls can do damage and which need human approval, plus a signed bundle the buyer verifies offline.
- **Already built:** `mcp-security-scanner/engine.py`, `python3 -m cain_audit.cli mcp`, `cain/mcp_proxy.py` (policy), the signed bundle and offline verifier, and the live sample report.
- **Why first:** it is the fastest money (days, not months), it needs no new code, and every engagement becomes a case study that unlocks #4, #8 and #9.
- **2027 target:** 30 reviews (stretch 60). Raise the price from $500 founding to $2,500 after three references.
- **Kill rule:** none. This funds everything else.

### 2. PROOFLOOP GitHub App: the distribution engine
- **What it sells:** every pull request gets a sweep, a sandboxed exploit witness and a signed proof. FREE (25 checks a month), PRO $99, TEAM $299, and a $500 proven fix offered when an exploit is confirmed.
- **Already built:** `keystone/ghapp.py`, `keystone/ghapp_plans.py`, one-click registration, quotas, install-to-lead recording. Deployed 2026-11-10.
- **Why:** it is the only investment that can grow without a person in every sale, and every install is a qualified lead for #1.
- **Spend:** about $100 a month of model API credit; the GitHub Marketplace listing.
- **2027 target:** 300 free installs, 40 paying accounts, 30 proven fixes.
- **Kill rule:** under 50 installs by June 2027 means the app stays a lead-generation tool and the paid tiers wait.

### 3. Bug bounties + responsible disclosure
- **What it is:** run PROOFLOOP on popular open-source AI and MCP projects, verify each finding by hand, report it privately (huntr, GitHub Security Advisories, vendor programs), and offer a fix with signed proof.
- **Already built:** the sweep, polyglot witnesses (Python, JS/TS, Go, Java, Rust, C/C++), and the jail. A first private candidate exists (a LazyLLM SSRF).
- **Why:** cash in weeks, and every accepted fix or CVE is public proof that sells #1 and #2. It is also the honest answer to "will it go viral."
- **Rule:** never publish an unfixed vulnerability; hand-verify everything. A false alarm on a famous project costs more than ten wins earn.

### 4. Trust Desk retainer: recurring revenue
- **What it sells:** monthly re-scan of the client's agents and MCP servers, drift alerts and a monthly signed evidence bundle.
- **Already built:** `cain_sentinel.py` (moat 7), `trust_state.py` (moat 1), drift engines, the evidence spine, the daily Rekor anchor.
- **Why:** recurring revenue is what raises the company's value, at roughly 5–10× the yearly amount versus about 1× for one-off services.
- **Gate:** opens after 3 paid, referenced reviews. Target 6 clients (stretch 15).

### 5. Fabrication Audit (FALSEWORK)
- **What it sells:** for companies buying AI vendors or shipping AI-written code, a grade of what is real versus stubbed or faked, with a signed bundle.
- **Already built:** `cainwitness/engine.py` (1,620 lines) and `cain_audit audit`, with standard, deep and diligence tiers.
- **Best buyers:** acquirers and investors doing technical due diligence, who are used to paying $5k–$25k for this kind of work.

### 6. Signed Evidence / Compliance Pack
- **What it sells:** "your buyer is asking for evidence": a tamper-evident, offline-verifiable record of agent controls, ready for a customer's security questionnaire.
- **Already built:** `keystone/bundle.py` (byte-reproducible since 2026-11-10), `cain/worm_export.py`, `cain/compliance.py`, Authority Notary v3.
- **Rule:** sell buyer evidence, never EU AI Act fear (that deadline moved to December 2027).

### 7. Agent spend guard + kill switch
- **What it sells:** for teams whose agents move money or change production, a velocity circuit breaker, three-signature settlement for large actions, and a tested kill switch.
- **Already built:** `cain/econ/` (economic guard v3, deployed today), `cain/quarantine.py` (1,052 lines), CAINPay, the Fleet Passport and Black Box products in `cain_audit/products.py`.
- **Why:** agent payments are the fastest-growing source of risk in 2027. The tie to moats 5 and 7 is direct.
- **Sold as:** an add-on to #1 and #4, not a separate sales motion.

### 8. MCPGate design-partner pilots
- **What it sells:** the runtime gateway (capability tokens, fail-closed policy, signed decisions) running inside the customer's cluster.
- **Already built:** `cain/mcp_proxy.py` (single-use capability tokens), `deploy/helm/mcpgate-boundary`, `deploy/helm/mcpgate-appliance`.
- **Why last of the big four:** the most valuable long-term and the slowest to sell. Enterprise platform sales are on the kill list until case studies exist.
- **Gate:** two named case studies. Then sell 2 paid pilots, not licences.

### 9. White-label / OEM licence
- **What it sells:** security consultancies and MSSPs rebadge the review and the proof engine. They have the customers FIRME AI CORPORATION lacks.
- **Gate:** two named case studies (playbook rule).

### 10. "PROOFLOOP Verified" benchmark + badge
- **What it sells:** a public, re-checkable score for an MCP server or agent framework, and a yearly badge.
- **Already built:** `cainbench`, `guardian-scorecard`, `trajectorygate`, the signed evaluation format already published for PROOFLOOP.
- **Timing:** Q4 2027, once findings have a track record. A badge from an unknown issuer is worth little.

### 11. Non-dilutive funding
- **What:** one NSF SBIR Phase I application in Q1 2027, plus a DoD/AFWERX AI-assurance topic or an AI-safety grant.
- **Why:** the Byzantine notary, offline verifiers and proof loop are a strong research story; an award is the single largest cash event available without giving up equity.
- **Cost:** about 60–80 hours of writing.

### 12. Credibility assets
- **What and cost:**
  - **Sign the Technology Assignment Agreement.** Free; the IP is not inside the corporation until it is signed.
  - **Third-party pen test** of the gateway: about $10k–$25k.
  - **SOC 2 Type I:** about $10k–$20k with a compliance platform.
  - **One provisional patent** on the proof standard (PP-03): about $2k–$5k with an attorney.
- **Why:** these unlock #1 at higher prices, plus #8 and #9. Buy them from revenue, in that order, not before the first paid reviews.

---

## How to spend 2027

**Time (the team of three, about 120 hours a week in total):**

| Share | Work |
|---|---|
| 40% | Selling: the daily five, follow-ups, calls, partners |
| 30% | Paid delivery (#1, #4, #5, #6) |
| 15% | Public proof: bounties, disclosures, posts (#3) |
| 10% | Keeping PROOFLOOP and the GitHub App working; only fixes customers need |
| 5% | Grants and credibility (#11, #12) |

**Money (spend only from revenue, in this order):** model API credit (~$100/mo) → infrastructure kept at about $200/mo → pen test → SOC 2 Type I → provisional patent → a part-time salesperson on commission once monthly revenue passes $15k.

**Sequence (never more than three streams at once):**

| Quarter | Active streams | Also |
|---|---|---|
| Q1 2027 | #1 MCP review, #5 fabrication audit, #3 bounties (streams 2, 1, 9) | GitHub App free tier for leads; SBIR application; sign the IP assignment |
| Q2 2027 | #1, #4 Trust Desk, #2 proven fixes + app paid tiers (gate: 3 referenced reviews) | Pen test |
| Q3 2027 | #4, #6 evidence packs, #9 OEM (gate: 2 named case studies) | #7 as an add-on; SOC 2 Type I |
| Q4 2027 | #4, #8 MCPGate pilots, #10 badge | Provisional patent; seed conversations if revenue passes $300k a year |

---

## Do not invest in (2027)

The insurance underwriting protocol (no insurer), the hardware-enclave notary (no TEE hardware), the trajectory clearinghouse, SparseLogic, weight-alchemist, model-compressor, spatial-synthesizer, arbitrage, new microservices, more catalogs or "monetization avenue" lists, and marketing based on a 72-hour soak that has not passed. They are real code or real ideas, but none has a buyer in 2027, and each one takes hours away from the 12 above.

## Scoreboard (review every Friday)

| Metric | Today | End of Q1 2027 | End of 2027 |
|---|---|---|---|
| Messages sent | 0 | 1,200 | 5,000 |
| Paid reviews / audits | 0 | 8 | 45 |
| Recurring revenue per month | $19 | $3k | $25k–$40k |
| GitHub App installs / paying | 0 / 0 | 60 / 5 | 300 / 40 |
| Public proofs (accepted fixes, CVEs, case studies) | 0 | 10 | 40 |
| Cash collected in the year | — | $40k | $340k (stretch $1.15M) |

**If 2027 hits the stretch case:** about $1.15M revenue with $300k–$480k a year recurring. At early-stage multiples that values FIRME AI CORPORATION at roughly $3M–$8M, up from about $600k today, and makes a seed round realistic. This is a modelled outcome, not a promise; the inputs are the messages sent and the reviews delivered.
