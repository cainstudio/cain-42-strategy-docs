# CAIN-42 Ecosystem Business Strategy — 2027

**Company:** FIRME AI CORPORATION (California; founder-attested)
**Product system:** CAIN-42, a Byzantine trust fabric
**Plan date:** 2026-11-15
**Planning horizon:** 2027, with the 2026 last-mile sprint that makes 2027 possible
**Status:** board-level operating plan. Not a forecast, not an appraisal, not an offer to investors.
**Supersedes:** `FIRME-AI-CORPORATION-2027-STRATEGY.md` (2026-11-10) where the two differ. The earlier document is preserved.

---

## 0. One-page decision summary

CAIN-42 does not have a technology problem. It has a **demand, proof, focus, and last-mile problem**.

The measured baseline on 2026-11-15:

| Metric | Measured | What it means |
|---|---|---|
| Active paying subscribers | **1** | The business is pre-revenue in any meaningful sense |
| MRR | **$19.00** | One developer plan, not a market |
| Lifetime collected (Stripe) | **$115.00** | 18 months of work has not produced a repeatable sale |
| Real accounts / keys | **6 / 7** | The product has almost no users |
| Human visitors, 7 days | **54** | There is no inbound channel |
| Exact HTTP requests, 24h | **276,915** | Almost entirely bots and scanners; not demand |
| Sales leads | **2,979** | **0 have a contact address** |
| PROOFLOOP drafts | **60** | **59 pass review, 0 approved, 0 sent** |
| Products that self-verify | **7/7** (delivery engine) | Supply is real; distribution is not |
| Agentic 75 SKUs | **75 deliverable** | A catalogue, not a sales motion |
| Third-party audit / SOC 2 | **none** | Caps enterprise deal size |
| Patents filed | **none** (filing in progress, owner-attested) | No defensible legal moat yet |
| Team | **3** — Vincent Noriega (founder), Lena Noriega, Monica Diaz | One seller, limited delivery capacity |

**The 2027 goal is not "$1 billion." It is a defensible, compounding $480k year with a clear path to $1.8M in 2028 and $5M+ in 2029.**

That is the honest version of "millions." It is achievable with the assets already built. It is not achievable by building more assets.

### The four decisions this plan makes

1. **Sell evidence, not architecture.** The buyer does not want a Byzantine trust fabric. The buyer wants to pass a security review, close an enterprise deal, avoid an incident, or complete an acquisition. CAIN-42 is the machinery behind the evidence.
2. **Run three offers, not seventy-five.** Agent Trust Pack (audit + signed evidence), Fix + Prove, Trust Desk retainer. Everything else is expand-only.
3. **Buy distribution with proof, then with partners.** Founder-led outbound funds Q1–Q2. White-label partners and one enterprise pilot carry Q3–Q4.
4. **Earn trust before claiming it.** Execute the IP assignment, publish two named case studies, commission one scoped third-party review, and stop using self-assigned grades in public.

### The number

| Scenario | 2027 revenue | What has to be true |
|---|---|---|
| Conservative | **$287k** | Founder sells and delivers; 25 paid engagements; 2 retainers |
| **Base** | **$479k** | 42 audits/reviews; 28 fixes; 7 retainers; 2 partners; 1 enterprise pilot |
| Upside | **$957k** | Partner channel produces 30%+; 3 enterprise pilots; 12 retainers |
| Stretch | **$1.4M+** | One OEM/white-label contract or 5+ enterprise pilots land |

The base case assumes **90 paid engagements in 12 months**, about 1.7 per week. That is a sales execution plan, not a product plan.

---

## 1. The honest starting point

### 1.1 What is genuinely strong

These are real, measured, and unusual for a three-person company:

- **A working evidence spine.** Signed bundles, hash-chained records, Ed25519 signatures, and offline verifiers that import no CAIN code. Very few competitors can hand a buyer a verifier.
- **A delivery engine that self-verifies.** `python3 -m cain_audit.cli selftest` produces and verifies seven products. A failed delivery exits non-zero and issues nothing.
- **A real runtime.** MCPGate, capability tokens, fail-closed decisions, 16-stage causal execution, ARGUS assurance, AETHER-33 memory governance.
- **A real detector.** FALSEWORK grades modules REAL / PARTIAL / STUB / UNKNOWN and cross-checks routes against engines. It has found real fabrication in real repositories.
- **A live, healthy estate.** `cainstudio.online`, `mcpgate.online`, and `clawx.click` all return 200; TLS and routing are working.
- **A large, if sprawling, asset base.** 8,655 Python files, ~654k lines of Python, 6,275 documents, 75 engine-backed Agentic 75 SKUs.
- **A credible strategic position.** The "proof plane" is a real gap between control-plane vendors (Zenity, Palo Alto, Microsoft, Cisco) and the auditor/insurer's need for portable, independently checkable evidence.

### 1.2 What is not working

- **One paying customer.** $19/month. Three cancellations. Stripe available balance $0.
- **Zero contactable pipeline.** 2,979 URL-only leads. The old $6.5M "pipeline" was a list of websites, not buyers.
- **Zero outbound.** 60 drafts, 59 ready, 0 approved, 0 sent. The send path existed but had no credential and no human approval.
- **Zero inbound.** 50–54 human visitors per week, falling. The site receives 277k requests/day from bots; that is not an audience.
- **Zero case studies.** No named customer outcome. No third-party audit. No SOC 2.
- **Zero focus.** 75 SKUs, 7 priced products, 10 revenue streams, dozens of evolution layers. A buyer cannot tell what to buy.
- **Zero legal completion.** The IP assignment is drafted, not executed. No patent has been filed. The corporation is founder-attested.
- **A credibility tax.** Years of "A++++", "200/200", "production-ready", and self-awarded grades have trained technical buyers to discount CAIN's claims. The current claim registry is better; the market has not seen it yet.

### 1.3 The uncomfortable comparison

| | CAIN-42 | A typical seed-stage AI security startup |
|---|---|---|
| Product depth | Very high | Moderate |
| Users | 6 | 50–500 |
| Paying customers | 1 | 10–50 |
| Case studies | 0 | 5–20 |
| Third-party audit | 0 | 1 |
| Sales capacity | 1 founder | 2–5 AEs |
| Capital | ~$0 | $2M–$8M |
| Revenue | $115 lifetime | $200k–$2M ARR |

The gap is not code. The gap is **market contact**.

---

## 2. Diagnosis: why superior technology has not produced money

### 2.1 The value equation

Revenue is not a function of technical sophistication. It is approximately:

```
Revenue = Reachable buyers
        × Pain intensity
        × Proof that the pain is reduced
        × Ability to pay
        × Urgency
        ÷ Friction (trust, procurement, price, effort)
```

CAIN scores high on pain relevance and technical proof. It scores near zero on reachable buyers, proof transfer (case studies), and urgency creation. Multiplying a large number by zero gives zero.

### 2.2 The seven gaps

**Gap 1 — Demand gap (the binding constraint).**
There is no repeatable way for a buyer to discover CAIN, understand it in 30 seconds, and start a paid conversation. 54 human visitors/week and 0 contactable leads means the funnel has no top. Every other gap is downstream of this one.

**Gap 2 — Proof-transfer gap.**
CAIN can prove its own work cryptographically. It cannot yet prove to a buyer that a *similar buyer* got a *business result*. Buyers do not buy verifiers; they buy de-risked decisions. One named case study is worth more than 10,000 tests.

**Gap 3 — Focus gap.**
75 Agentic 75 SKUs, 7 products, 10 streams, and multiple evolution layers compete for one seller's attention. The buyer hears a catalogue and assumes the company is unfocused. The seller cannot become expert in 75 stories.

**Gap 4 — Last-mile gap.**
The outbound machine was built but never switched on: no SMTP credential, no approved drafts, no sends. A sales machine that cannot send is a content library.

**Gap 5 — Capacity gap.**
Three people, one of whom sells, delivers, writes, and operates. At $5k average deal size and 2–3 delivery days per engagement, the founder is the ceiling on revenue. Without a delivery hire or partner channel, the business cannot exceed roughly $400k–$500k.

**Gap 6 — Trust gap.**
CAIN sells trust while asking buyers to trust CAIN's self-signed evidence. That is structurally awkward. The answer is not more cryptography; it is third-party validation, named references, scoped methodology, and professional indemnity insurance.

**Gap 7 — Category gap.**
"Byzantine trust fabric" is an architecture description, not a buying category. No buyer has a budget line called "trust fabric." They have budget lines for security assessments, compliance evidence, incident response, due diligence, and platform engineering.

### 2.3 What is *not* the problem

- **Not model quality.** The local models are weak, but the audits are deterministic engines; the model is optional.
- **Not the verifier.** The verifier works.
- **Not the website uptime.** All three sites are healthy.
- **Not the number of features.** There are too many, not too few.
- **Not the valuation narrative.** A higher valuation does not create a customer.

### 2.4 The one-sentence diagnosis

**CAIN-42 has built a world-class supply side and almost no demand side; the 2027 job is to convert technical proof into buyer proof, and buyer proof into repeatable revenue.**

---

## 3. 2027 thesis and positioning

### 3.1 Thesis

**The control plane is crowded. The proof plane is open.**

Zenity, Palo Alto, Microsoft, and Cisco are competing to own agent identity, policy, and dashboards. They all produce logs that the vendor itself controls. None of them gives a buyer a portable, offline-verifiable record that survives leaving the vendor's platform.

CAIN-42 should not compete on control-plane breadth. It should own the **independent evidence layer** that sits beside any control plane:

> **For AI companies selling agents into enterprises, CAIN-42 is the independent proof layer that turns "trust us" into a signed record the buyer can verify offline — delivered in 48 hours for a fixed fee.**

### 3.2 Positioning statement

- **Category:** Agent Trust Evidence / the proof plane.
- **Tagline:** *Don't trust us. Verify.*
- **Promise:** A signed, tamper-evident record of what an agent was authorized to do, what it actually did, and that the record has not been altered — verifiable by anyone, without importing CAIN code.
- **Proof:** Every delivery includes an offline verifier. Every claim in the report is reproducible from the bundle.

### 3.3 Message by buyer

| Buyer | What they hear | What they actually buy |
|---|---|---|
| AI startup founder | "Your enterprise buyer will ask for evidence. We produce it in 48 hours so you don't lose the deal." | Deal acceleration |
| AI dev agency | "Your client's security team will ask how you know the AI code is real. We give you a signed report under your brand." | Client retention and margin |
| VC / M&A | "Before you wire the money, we tell you which parts of the AI product are real, stubbed, or faked." | Deal risk reduction |
| Enterprise platform team | "Your agents touch production. We give you a fail-closed boundary and a signed record your auditor can verify." | Incident and audit risk reduction |
| Insurer / broker (2028) | "A technical file that supports an underwriting decision." | Better risk selection |

### 3.4 What we are not

- Not a chatbot.
- Not an observability dashboard.
- Not an API gateway.
- Not a compliance certification body.
- Not a replacement for Zenity, Palo Alto, Microsoft, or Cisco.
- Not a $1B company in 2027.

---

## 4. The ecosystem: what we sell and to whom

### 4.1 Layer map

| Layer | Assets | 2027 role | Commercial status |
|---|---|---|---|
| **Trust substrate** | CAIN-42 runtime, 7 moats, MCPGate, ARGUS, AETHER-33, E61–E77 | Delivery machinery; never the first sentence to a buyer | Included in every engagement |
| **Evidence spine** | KEYSTONE, signed bundles, hash chains, Ed25519, offline verifiers | The differentiator in every deliverable | Core to all offers |
| **Detectors** | FALSEWORK, MCP security scanner, drift, contamination, PII, memory integrity | The reason a buyer pays | Productised |
| **Delivery engine** | `cain_audit`, seven self-verifying products | Turns a detector into a paid artifact | 7/7 self-test |
| **Product catalogue** | Agentic 75, KEYSTONE family, Fleet Passport, Black Box, Insurance Brief | Menu behind the three core offers | Expand-only |
| **Storefront** | `cainstudio.online` | One offer, one CTA, proof, pricing, booking | Needs conversion rebuild |
| **Technical funnel** | `mcpgate.online` + free scanner | Free scan → email → paid review | Needs email capture |
| **Proof vault** | `clawx.click` | Public evidence page and client portal | Needs packaging |
| **Brand** | CAIN-42 / FIRME AI CORPORATION | Category and company | Needs discipline |

### 4.2 The product portfolio: 3 + 1

**Core offer 1 — Agent Trust Pack (the wedge).**
A fixed-scope review of one agent or MCP server: per-tool risk verdicts, authority and delegation review, fail-closed policy recommendations, a signed evidence bundle, and an offline verifier. Delivered in 48–72 hours.
Price: **$2,500 / $5,000 / $7,500** (standard / deep / enterprise diligence).

**Core offer 2 — Fabrication Audit (the cash engine).**
For companies buying or shipping AI-generated code: grade every module REAL / PARTIAL / STUB / UNKNOWN, cross-check routes against engines, list specific defects, and deliver a signed bundle an acquirer or investor can verify.
Price: **$1,500 / $3,500 / $6,000**.

**Core offer 3 — Trust Desk (the recurring engine).**
Monthly re-scan of agents, MCP servers, and evidence; drift alerts; a monthly signed bundle; a 30-minute review call; a named analyst.
Price: **$2,500 / $4,000 per month**, annual prepay preferred.

**Add-on — Fix + Prove.**
For every finding the customer wants fixed: a patch, an independent reference test that fails before and passes after, a re-scan, and a new signed record.
Price: **$1,200 per fix** (range $500–$2,500).

**H2 wedge — MCPGate Pilot.**
A 30-day design-partner pilot of the runtime gateway inside the customer's cluster: capability tokens, fail-closed policy, kill switch, signed decisions, and an evidence export.
Price: **$15,000 pilot + $2,500/month** if retained. Only after two named case studies.

**Everything else is expand-only.** Fleet Passport, Black Box, Insurance Brief, AETHER-33, Agentic 75 SKUs, benchmark reports, and OEM licensing are sold only when a customer asks or when a partner requires them.

### 4.3 Ideal customer profiles

**ICP 1 — AI-native startup (10–100 people), primary.**
Sells an agent or MCP product to enterprises. Has a security questionnaire, a Fortune 500 pilot, or a funding round in progress. Pain: the buyer's security team asks for evidence the startup does not have. Budget: $2.5k–$10k, fast decision.
Trigger events: enterprise pilot, SOC 2 request, first big logo, Series A, agent incident.

**ICP 2 — AI development agency / product studio, primary.**
Builds AI features for clients. Needs to prove quality and security to retain accounts. Pain: a client asks "is this real?" or "is this safe?" Budget: $2.5k–$7.5k per project, repeatable. Also the best white-label partner.
Trigger: client security review, lost deal, delivery dispute.

**ICP 3 — VC / PE / M&A diligence, secondary cash.**
Invests in or acquires AI companies. Pain: the code is AI-generated and nobody knows what is real. Budget: $5k–$25k, deal-driven, urgent.
Trigger: term sheet, diligence window, red flag.

**ICP 4 — Mid-market / enterprise deploying MCP, H2.**
Runs agents against production systems. Pain: no authority boundary, no audit trail, board/auditor pressure. Budget: $15k–$50k pilot. Slow, needs references and a third-party letter.

**Deprioritised for 2027:** insurers (no signed insurer), hardware/TEE buyers (no TEE), sovereign defense (long cycle), individual developers (no budget).

### 4.4 Offer ladder and price architecture

| Rung | Offer | Price | Delivery | Purpose |
|---|---|---|---|---|
| 0 | Free MCP scan + emailed report | $0 | instant | Capture demand |
| 1 | Fabrication Audit | $1,500 | 48h | First paid yes |
| 2 | Agent Trust Pack | $2,500–$7,500 | 48–72h | Core revenue |
| 3 | Fix + Prove | $1,200/fix | 3–5 days | Expand account |
| 4 | Evidence / Trust Pack | $5,000–$10,000 | 3–5 days | Buyer-facing evidence |
| 5 | Trust Desk | $2,500–$4,000/mo | ongoing | Recurring revenue |
| 6 | MCPGate pilot | $15,000 + $2,500/mo | 30 days | Enterprise wedge |
| 7 | White-label / OEM | $2,000/mo or 20% rev-share | ongoing | Distribution |
| 8 | Self-serve SaaS | $99–$499/mo | self-serve | Only after inbound exists |

**Pricing rules**

- Price the risk avoided, not the hours.
- Always quote three tiers; anchor at the middle.
- Require 50% upfront for new clients; 100% upfront under $2,500.
- Annual prepay on retainers: 10% discount, cash upfront.
- Raise prices after three named references; never compete on being cheap.
- Keep the $19 developer plan as a developer tier, not the flagship.

---

## 5. Strategy: five phases

### Phase 0 — The last mile (15 November – 31 December 2026)

**Objective:** prove that a stranger will pay, before planning anything bigger.

- Add the sending credential (SMTP password or Resend key).
- Review and approve 20 READY drafts.
- Send 100 personalized messages per week, capped at 40/day.
- Publish one public teardown per week with a signed bundle.
- Create Stripe payment links for $1,500 / $3,500 / $6,000.
- Execute the IP assignment and file the § 1.351-3 statement.
- Close **1 paid audit** and deliver it in 48 hours.

**Gate 0 (31 Dec 2026):** 300+ sends, 10+ replies, 4+ calls, **1 paid engagement**, 1 public proof artifact. If not, the offer or the list is wrong — not the technology.

### Phase 1 — First cash (Q1 2027)

**Objective:** six paid engagements, two case studies, one retainer conversation.

- 100 outbound messages/week; 20% of time on follow-up.
- 6 audits/reviews at an average of $4,000.
- 1 Trust Desk retainer at $2,500/month.
- Publish 2 case studies (named or anonymised with permission).
- Rebuild `cainstudio.online` around one offer and one CTA.
- Add email capture to the free MCP scanner.
- Get quotes for a scoped third-party review.

**Gate 1 (31 Mar 2027):** $35k–$40k collected, 6 paid engagements, 1 retainer, 2 case studies, 1,200 sends. If 500 sends produce <2% replies, change the offer/ICP before changing the product.

### Phase 2 — Repeatability (Q2 2027)

**Objective:** prove the motion works without the founder doing every step.

- 9 audits/reviews; 3 retainers; 2 evidence packs.
- Hire one delivery analyst/engineer (gate: $40k monthly run-rate or 3 retainers).
- Standardise the delivery checklist to 1.5 days per audit.
- Sign the first white-label partner (agency or MSSP).
- Publish the third-party review letter.
- Launch the paid Trust Desk page and Stripe subscription.

**Gate 2 (30 Jun 2027):** $82k quarter, 3 retainers, 1 partner signed, 1 hire, delivery margin >60%.

### Phase 3 — Channel (Q3 2027)

**Objective:** revenue that does not depend only on the founder's inbox.

- 12 audits/reviews; 5 retainers; 3 evidence packs.
- 2 active white-label partners; 20% referral or 30% margin.
- One enterprise design-partner pilot ($15k).
- 4 public teardowns/month; 2 conference CFPs; 1 webinar.
- Free scanner: 200 scans/month, 30% email capture.
- Hire a partnerships/AE role on a commission-heavy plan (gate: 6 retainers + partner pipeline).

**Gate 3 (30 Sep 2027):** $137k quarter, 5 retainers, 2 partners, 1 enterprise pilot, partner-sourced revenue ≥10%.

### Phase 4 — Platform wedge (Q4 2027)

**Objective:** convert services credibility into a product/partner flywheel.

- 15 audits/reviews; 7 retainers; 4 evidence packs.
- 1 enterprise pilot converted to $2,500/month.
- 2 partners producing 6 deals/quarter.
- Package the client evidence portal (view, verify, export).
- Decide: raise prices 20–30% for 2028; or launch a $99–$499 self-serve tier if inbound supports it.
- Prepare 2028 enterprise/OEM plan with real pipeline.

**Gate 4 (31 Dec 2027):** $200k+ quarter, $450k–$500k year, 7 retainers, 2 partners, 1 enterprise contract, 2 named case studies, 1 third-party review.

---

## 6. Revenue model and financial plan

### 6.1 Base case by quarter

| Revenue line | Q1 | Q2 | Q3 | Q4 | 2027 total |
|---|---:|---:|---:|---:|---:|
| Audits / Agent Trust Packs | $24,000 | $40,500 | $60,000 | $75,000 | **$199,500** |
| Fix + Prove | $4,800 | $9,000 | $12,000 | $17,500 | **$43,300** |
| Evidence / Trust Packs | $5,000 | $10,000 | $18,000 | $24,000 | **$57,000** |
| Trust Desk retainers | $5,000 | $22,500 | $41,250 | $63,000 | **$131,750** |
| Partner / white-label | $0 | $0 | $6,000 | $18,000 | **$24,000** |
| Enterprise pilot | $0 | $0 | $0 | $20,000 | **$20,000** |
| Self-serve | $0 | $0 | $0 | $3,000 | **$3,000** |
| **Total revenue** | **$38,800** | **$82,000** | **$137,250** | **$220,500** | **$478,550** |

### 6.2 Volume assumptions

| Unit | Q1 | Q2 | Q3 | Q4 | 2027 |
|---|---:|---:|---:|---:|---:|
| Paid audits/reviews | 6 | 9 | 12 | 15 | **42** |
| Average price | $4,000 | $4,500 | $5,000 | $5,000 | $4,750 |
| Fixes sold | 4 | 6 | 8 | 10 | **28** |
| Evidence packs | 1 | 2 | 3 | 4 | **10** |
| Retainers at quarter end | 1 | 3 | 5 | 7 | **7** |
| Partner deals | 0 | 0 | 2 | 6 | **8** |
| Enterprise pilots | 0 | 0 | 0 | 1 | **1** |

### 6.3 Scenarios

| Scenario | Revenue | Assumptions |
|---|---:|---|
| Conservative | **$287k** | 60% of base; 25 engagements; 2 retainers; no partner |
| **Base** | **$479k** | 42 audits, 28 fixes, 7 retainers, 2 partners, 1 pilot |
| Upside | **$957k** | 2× base; 12 retainers; 4 partners; 3 pilots |
| Stretch | **$1.44M** | 3× base; one OEM/white-label contract or 5+ pilots |

### 6.4 Cost plan

| Cost | 2027 estimate | Note |
|---|---:|---|
| Founder draw | $24,000 | Deliberately low; adjust with owner |
| Contract delivery/design | $36,000 | $3k/month |
| First delivery hire (from Q2) | $90,000 | $10k/month × 9 |
| Tooling, hosting, API | $12,000 | $1k/month |
| Sales and marketing | $24,000 | $2k/month; no paid ads until Q3 |
| Legal, IP, patent | $15,000 | Assignment, provisional, contracts |
| Third-party review / pen test | $12,000 | Scoped, not full SOC 2 |
| Insurance (E&O/cyber) | $4,000 | Required for enterprise |
| Travel and events | $12,000 | Speak, do not sponsor |
| Accounting/admin | $6,000 | |
| Contingency (10%) | $21,000 | |
| **Total costs** | **$256,000** | Excludes founder equity compensation |

**Base-case operating result:** ~$222k before tax.
**Conservative-case result:** ~$31k before tax.
**Break-even:** ~$21k/month revenue, reached in Q2 under the base case.
**Cash requirement:** $25k–$35k buffer for legal, review, and 60 days of runway. No venture capital is required for the base case.

### 6.5 Path to millions (plan, not forecast)

| Year | Revenue | Mix | What must be true |
|---|---:|---|---|
| 2026 | $115 collected | 1 subscription | Baseline |
| 2027 | **$0.29M–$0.96M** (base $0.48M) | 55% services, 30% retainers, 15% partner/enterprise | 42 audits, 7 retainers, 2 case studies |
| 2028 | **$1.4M–$2.4M** (base $1.8M) | 40% services, 35% recurring, 25% partner/enterprise | 25 retainers, 60 audits, 4 partners, 3 enterprise |
| 2029 | **$4M–$7M** | 30% services, 40% recurring, 30% platform | OEM, enterprise appliance, self-serve |
| 2030 | **$10M–$15M** | 55% recurring/platform | Category position, channel, audit letter, references |

The first realistic million-dollar year is **2028**, not 2027. Anyone who says otherwise is selling a narrative, not a plan.

---

## 7. Distribution engine

### 7.1 Founder-led outbound (Q1–Q2)

- **Volume:** 100 personalized messages/week, 40/day cap, 6 touches.
- **Targeting:** ICP 1 and 2 only. One specific finding per message from the public repo or MCP server.
- **Offer:** one sentence, one price, one 15-minute call link. No deck, no attachment.
- **Follow-up:** day 1, day 3, day 7, day 14, day 21, day 30. Stop after six.
- **Expected:** 5% reply, 2 calls/week, 1 proposal/week, 0.5–0.8 deals/week by Q2.
- **Tooling:** the existing PROOFLOOP office; no new build.

**Leading indicator:** sends per week. If sends are below 100, nothing else matters.

### 7.2 Proof content (compounding)

- **One public teardown per week:** run the scanner on a public MCP server or AI repo, publish the finding, the signed bundle, and the verifier link.
- **Channels:** LinkedIn (primary), X, Hugging Face, GitHub, the CAIN site.
- **Format:** 1 technical post + 1 short video + 1 bundle link.
- **Rule:** never publish an unfixed vulnerability. Disclose privately first; publish only with permission or after the fix.
- **Target:** 10k impressions/week by Q2; 3 inbound conversations/week by Q3.

### 7.3 Free scanner funnel

- **Product:** `mcpsecurityscanner.mcpgate.online` — free scan, instant report, email required for the PDF.
- **CTA:** "Want the full review and a signed evidence bundle? Book a 15-minute call."
- **Target:** 100 scans/month by Q2; 500/month by Q4.
- **Conversion:** 20% email capture, 5% call booking, 2% paid.
- **Build:** only the email capture and report delivery. No new engine.

### 7.4 Partner channel (Q3–Q4)

- **Who:** 20 AI dev agencies, 10 MSSPs, 5 boutique security consultancies, 3 VC portfolio platforms.
- **Model:** white-label the report and bundle; partner keeps 30% or pays $2,000/month for unlimited standard audits.
- **Why they say yes:** they already have the client relationship and need a credible evidence product; CAIN has the engine.
- **Support:** partner kit, 1-hour training, co-branded sample, shared pipeline.
- **Target:** 10 conversations, 4 signed, 2 producing by Q4; 30% of Q4 revenue from partners.

### 7.5 Inbound, SEO, and community

- **SEO targets:** "MCP security scanner", "AI agent security audit", "AI code fabrication audit", "MCP server security review", "AI due diligence code audit".
- **Content:** one comparison page per competitor category (not per vendor), one methodology page, one pricing page, one case-study page.
- **Community:** MCP registry, GitHub, Hugging Face, OWASP GenAI, AI security meetups, 2 CFPs per quarter.
- **Rule:** speak, do not sponsor. A talk is proof; a booth is expense.

### 7.6 Channel economics

| Channel | Cost per lead | Close rate | When it works |
|---|---:|---:|---|
| Founder outbound | ~$2 (time) | 2–5% | Immediately |
| Proof content | ~$0 | 1–3% inbound | 60–90 days |
| Free scanner | ~$5 | 2–4% | 90–120 days |
| Partner | 20–30% margin | 10–20% | After 2 case studies |
| Conference talk | ~$1k travel | 3–8% | After 1 case study |

---

## 8. Trust and credentials roadmap

| When | Action | Cost | Why |
|---|---|---|---|
| Q4 2026 | Execute IP assignment; § 1.351-3 statement; cap table | ~$2k legal | The corporation must own the IP before it can sell or raise |
| Q4 2026 | File provisional patent (PP-03 first) | ~$3k–$8k | Optionality; not a revenue plan |
| Q1 2027 | Publish security.txt, disclosure policy, scope letter, MSA, DPA | ~$1k | Enterprise buyers ask on day one |
| Q1 2027 | Two named or anonymised case studies with verifiable bundles | $0 | The highest-ROI trust asset |
| Q2 2027 | Scoped third-party review of the evidence spine and verifier | $8k–$15k | Converts "self-signed" into "externally reviewed" |
| Q2 2027 | E&O / cyber insurance | $3k–$5k/yr | Required for enterprise and diligence work |
| Q3 2027 | SOC 2 Type I readiness (not certification) | $10k–$20k | Only if enterprise pipeline demands it |
| Q4 2027 | SOC 2 Type I if pipeline > $300k | $15k–$30k | Otherwise defer to 2028 |
| 2028 | SOC 2 Type II, ISO 27001 if needed | $40k+ | Enterprise scale only |

**Rules**

- Never claim SOC 2, ISO 42001, or "independent audit" before the report exists.
- Publish a claim registry with an evidence label for every public claim.
- Use "designed to support" for regulatory mappings; never "compliant."
- Say "co-signed by the vendor-operated validator quorum," not "co-signed."
- Say "tamper-evident," not "tamper-evident."

---

## 9. Product and engineering roadmap

### Build (only these)

1. **Trust Pack delivery polish** — one command, one template, one verifier, 1.5-day turnaround.
2. **Client evidence portal** — a logged-in page to view, verify, and export bundles. Read-only. No new engine.
3. **Free scanner funnel** — email capture, report delivery, booking CTA.
4. **Billing for retainers** — Stripe subscription, invoices, dunning.
5. **MCPGate pilot hardening** — deployment guide, Helm values, 2 customer environments.
6. **Claim registry automation** — every public claim has an evidence link.

### Freeze

- New moats or evolution layers.
- New Agentic 75 SKUs.
- New detectors unless a paying customer asks.
- Hardware/TEE work.
- Insurance underwriting product.
- Multi-agent research and benchmarks.
- Mobile apps, chat UI, or social features.

### Engineering allocation

- **60%** delivery tooling and customer-facing reliability.
- **25%** paid customer requests.
- **10%** security and evidence maintenance.
- **5%** exploration, capped.

If a week has no customer-driven engineering, the week is over-engineered.

---

## 10. Operating model and team

### 10.1 Roles in 2027

| Person | Primary | Secondary | Time split |
|---|---|---|---|
| **Vincent Noriega** (founder) | Selling, partnerships, pricing | Delivery lead, public proof | 60% sell / 40% deliver until $50k/month |
| **Lena Noriega** | Operations, finance, contracts, compliance | Customer onboarding | 70% ops / 30% customer |
| **Monica Diaz** | Delivery quality, evidence packs, research | Content and case studies | 70% delivery / 30% content |
| Contractor (Q1) | Design and content | Landing pages, case studies | 20 hours/month |
| Hire 1 (Q2) | AI security analyst / delivery engineer | Audit delivery, verifier support | Gate: $40k/month or 3 retainers |
| Hire 2 (Q3) | Partnerships / account executive | Partner pipeline, inbound | Gate: 6 retainers + partner pipeline |
| Hire 3 (Q4) | Customer success / analyst | Retainer delivery, renewals | Gate: $70k/month |

### 10.2 Cadence

- **Monday:** pipeline review, 20 sends, week plan.
- **Tuesday–Thursday:** 20 sends/day, calls, delivery.
- **Friday:** publish one proof artifact; update the scorecard; one customer conversation.
- **Monthly:** pricing review, claim registry review, kill-list check, cash review.
- **Quarterly:** gate review; hire/no-hire; product freeze review.

### 10.3 Weekly floor (non-negotiable)

- 100 personalized sends.
- 5 replies.
- 2 calls booked.
- 2 proposals sent.
- 1 paid artifact delivered.
- 1 public proof artifact published.
- 1 case-study or testimonial update.

If the weekly floor is missed two weeks in a row, stop all building and fix the funnel.

---

## 11. Metrics, gates, and kill criteria

### 11.1 Dashboard (12 numbers)

1. Cash collected (Stripe).
2. MRR / ARR.
3. Contactable pipeline value.
4. Sends this week.
5. Reply rate.
6. Calls booked.
7. Proposals sent.
8. Paid engagements this month.
9. Active retainers.
10. Named case studies.
11. Delivery margin.
12. Days of runway.

**Do not put traffic, LOC, test count, or SKU count on the dashboard.** They are inputs, not outcomes.

### 11.2 Gates

| Gate | Date | Pass condition | If failed |
|---|---|---|---|
| G0 | 31 Dec 2026 | 300 sends, 10 replies, 4 calls, 1 paid audit | Change offer/ICP; do not build |
| G1 | 31 Mar 2027 | $35k collected, 6 engagements, 1 retainer, 2 case studies | Diagnose conversion; consider partner-led |
| G2 | 30 Jun 2027 | $82k quarter, 3 retainers, 1 partner, 1 hire | Freeze hiring; fix delivery margin |
| G3 | 30 Sep 2027 | $137k quarter, 5 retainers, 2 partners, 1 pilot | Stop enterprise; go deep on services |
| G4 | 31 Dec 2027 | $450k–$500k year, 7 retainers, 2 partners | Re-plan 2028 around what worked |

### 11.3 Kill criteria

- **Offer kill:** 500 sends, <2% reply, <1% call booking → the offer or list is wrong. Rewrite the offer; do not add features.
- **Channel kill:** partner channel <10% of revenue by Q3 → the partner model is wrong; go direct.
- **Product kill:** a product with no paid use for 90 days → freeze it; do not market it.
- **Enterprise kill:** a pilot stalled >90 days → stop enterprise sales; focus on services and retainers.
- **Hire kill:** a hire without a gate → do not hire. Contractors only.

---

## 12. Risks and mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | Founder is the only seller | High | High | Hire/partner by Q2; 100 sends/week; document the sales script |
| 2 | No case studies → no trust | High | High | First 3 audits at a discount for a named reference |
| 3 | Claims credibility tax | Medium | High | Claim registry, third-party letter, precise wording |
| 4 | Enterprise sales cycle exceeds cash | High | High | Do not chase enterprise before Q3; services fund the wait |
| 5 | One customer concentration | Medium | Medium | No customer >30% of revenue by Q3 |
| 6 | Delivery quality incident / false negative | Medium | High | Scope letters, methodology, E&O insurance, peer review |
| 7 | Partner cannibalises direct deals | Medium | Medium | Territory and account rules; partner margin, not price cut |
| 8 | Big vendor bundles proof for free | Medium | High | Speed, neutrality, offline verifier, fixed price |
| 9 | Key-person risk | Medium | High | Document delivery; cross-train Lena and Monica; verifier is the product |
| 10 | Legal/IP not assigned | High | High | Execute assignment in Q4 2026; file provisional |
| 11 | Price war | Medium | Medium | Never compete on price; compete on proof and speed |
| 12 | Regulatory narrative shifts | Low | Medium | Sell buyer evidence, not regulation fear |

---

## 13. First 90 days (week by week)

### Weeks 1–2 (16–29 November 2026): switch on the last mile

- Add SMTP/Resend credential.
- Run preflight; approve 20 READY drafts.
- Send 100 messages; follow up on all.
- Publish one public teardown with a signed bundle.
- Create Stripe payment links for three tiers.
- Book 2 calls.
- Execute the IP assignment; start the provisional patent.

### Weeks 3–4 (30 November–13 December): first paid yes

- 100 sends/week.
- Send 10 proposals.
- Close 1 paid audit; deliver in 48 hours.
- Publish case study #1 (with permission).
- Rebuild the homepage hero around one offer.

### Weeks 5–6 (14–27 December): repeat

- 100 sends/week.
- Close 2 more audits.
- Offer the first Trust Desk retainer.
- Publish case study #2.
- Get 3 quotes for a third-party review.

### Weeks 7–8 (28 December–10 January): systematise

- Write the delivery checklist and scope letter.
- Build the retainer Stripe subscription.
- Add email capture to the scanner.
- Review the 30-day scorecard; adjust ICP if reply rate <3%.

### Weeks 9–12 (11 January–7 February): hit the Q1 gate

- 6 paid engagements.
- 1 retainer signed.
- 1,200+ sends.
- 2 case studies live.
- 1 partner conversation started.
- Decide on the Q2 delivery hire.

### By 15 February 2027

- **$35k–$40k collected.**
- **6 paid engagements.**
- **1–2 retainers.**
- **2 named references.**
- **1 third-party review quote.**
- **A repeatable 48-hour delivery.**

---

## 14. The 48-hour start

### Today

1. Add the SMTP password or `RESEND_API_KEY`.
2. Run `preflight`, `review`, `approve-ready --limit 10 --yes`, then `send --limit 10 --execute --yes`.
3. Publish one public teardown with a signed bundle and a verifier link.
4. Message 5 warm contacts: "I built a 48-hour evidence review for AI agents. Can I show you in 15 minutes?"
5. Create three Stripe payment links: $1,500, $3,500, $6,000.

### Tomorrow

1. Send 20 more personalized messages with one specific finding each.
2. Add the scanner email-capture CTA.
3. Follow up on every open and reply.
4. Book 1 call.
5. Write 1 proposal with a fixed price and a 48-hour delivery date.

**The only metric that matters in the next 48 hours is: did a stranger agree to a paid conversation?**

---

## 15. What we will not do in 2027

- No new moats, evolution layers, or architecture.
- No new Agentic 75 SKUs.
- No 75-SKU sales pitch; one offer at a time.
- No enterprise platform sales before two named case studies.
- No SOC 2 spend before a $300k enterprise pipeline.
- No paid advertising before organic proof works.
- No hiring before the gate; contractors only.
- No conferences as an attendee; speak or do not go.
- No valuation, unicorn, or "A++++" talk in customer conversations.
- No traffic, LOC, or test-count vanity metrics on the dashboard.
- No claim that a self-signed bundle is "independently verified."
- No "AI does it all" positioning; the proof is the product.

---

## Appendix A — Measured baseline (2026-11-15)

| Item | Value | Source |
|---|---|---|
| Active paying subscribers | 1 | Stripe live |
| MRR | $19.00 | Stripe live |
| Lifetime collected | $115.00 | Stripe live |
| Canceled subscriptions | 3 | Stripe live |
| Stripe available balance | $0.00 | Stripe live |
| Real accounts | 6 of 76 | accounts DB |
| Real API keys | 7 of 255 | billing DB |
| Human visitors (7d) | 54 | site_metrics |
| Human views (7d) | 183 | site_metrics |
| Exact requests (24h) | 276,915 | Traefik log |
| Sales leads | 2,979 | sales pipeline |
| Contactable leads | 0 | sales pipeline |
| Nominal pipeline | $6,771,500 | sales pipeline |
| Risk-weighted pipeline | $0 | sales pipeline |
| PROOFLOOP drafts | 60 | proofloop office |
| Drafts READY | 59 | review gate |
| Drafts approved / sent | 0 / 0 | proofloop office |
| Delivery self-test | 7/7 | cain_audit |
| Agentic 75 SKUs | 75 deliverable | catalogue |
| Third-party audit | none | capability audit |
| Remote model credential | missing | capability audit |
| Outbound email credential | missing | capability audit |
| Social credentials | X, LinkedIn, Facebook missing | capability audit |
| Repo size | 51,862 files; 8,655 Python files; ~654k LOC | git |
| Team | 3 | owner directive |

## Appendix B — Assumptions

- Average audit price rises from $4,000 to $5,000 as references accumulate.
- 5% reply rate on personalized outbound with a specific finding; 25% close from calls.
- 1.5 delivery days per standard audit; 2.5 per deep review; 3 per evidence pack.
- Retainers begin at $2,500/month and rise to $3,000/month with references.
- Partner margin 20–30%; partner deals average $3,000 to CAIN.
- One delivery hire in Q2 at $10k/month fully loaded.
- No venture capital; cash buffer $25k–$35k.
- No paid ads until Q3; no SOC 2 until Q4 at the earliest.
- Prices are proposals, not validated market rates.
- Revenue is a plan, not a forecast; every number must be replaced by a ledger entry.

## Appendix C — Source documents

- `docs/strategy/CASH-FIRST-90-DAY-PLAN-2026-11-14.md`
- `docs/strategy/CAIN-AS-A-BUSINESS-OPERATOR-PLAYBOOK.md`
- `docs/strategy/REVENUE-INTEGRITY-AND-LAST-MILE.md`
- `docs/strategy/OUTCOMPETE-4-ENEMIES-2027.md`
- `docs/strategy/KEYSTONE-FAMILY.md`
- `docs/strategy/AGENTIC-75-PRODUCTS.md`
- `docs/legal/FIRME_AI_TECHNOLOGY_ASSIGNMENT_AGREEMENT.md`
- `reports/CAIN42_FORENSIC_AUDIT_2026-11-14.md`
- `artifacts/workstation/sales-pipeline.json`
- `/app/data/ops/ops-snapshot.json`
- `artifacts/revenue/revenue-path.json`

---

**Bottom line:** CAIN-42 is a proof engine that has not yet become a proof business. 2027 is won by sending messages, delivering evidence, publishing outcomes, and signing partners — not by shipping another layer. The technology is already sufficient to earn the first million. The missing input is market contact, and that is a human activity, not an engineering one.
