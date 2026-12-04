# AI INSURANCE: THE FASTEST ENTERPRISE WEDGE FOR CAIN-42
## How to make money in the AI-insurance value chain without becoming an insurer

**Status:** ACTIVE OPERATING DOCUMENT — 2026-11-01
**Owner:** FIRME AI CORPORATION — Vincent Noriega (founder), Lena Noriega, Monica Diaz
**Companion:** `72-HOUR-REVENUE-SPRINT.md` (§1.2 fact 5, offer #1, product 4.5)
**No new moat. No new engine. This is packaging + channel.**

---

## 0. WHY INSURANCE IS THE RIGHT WEDGE

Insurance is the only buyer in this market with **money, a deadline, and a legal reason to demand proof**:

1. **The buyer's contract now demands it.** Fortune 1000 buyers write **AI indemnification, SLA performance
   guarantees, and proof of AI insurance** into contracts as standard conditions. Armilla states plainly:
   *"proof of AI coverage is becoming a standard procurement requirement the way SOC 2 did."*
2. **Coverage is fast; evidence is slow.** Armilla's AI liability is *"bindable in 24 hours"* — the bottleneck
   is not the carrier, it is the **technical file** the underwriter needs to price the risk.
3. **Underwriting is explicitly technical.** Armilla: *"Our underwriters price AI risk from a technical review
   of each system."* They also say they connect insureds with specialist partners for *"AI agent security
   platforms to audit and testing services."* That is a named partner channel, not a hypothetical.
4. **Governance evidence is the accepted signal.** Armilla uses **ISO/IEC 42001-aligned governance evidence
   alongside technical evaluation**. Certification is a proxy; a *technical review* is the input.
5. **The market is under-supplied.** No standardised rate schedule exists for AI liability; insurers are
   adding exclusions because they cannot measure the exposure. ISO has a generative-AI exclusion template
   published and an **agentic AI exclusion in progress**. A market that excludes what it cannot measure will
   pay for measurement.

**The one-sentence thesis:**

> **Insurers and brokers do not need another dashboard. They need a technical risk file they can put in the
> underwriting folder, and a causation record they can use at claim time. CAIN already produces both.**

---

## 1. HOW THE MONEY ACTUALLY FLOWS

| Layer | Who | What they buy | Sales cycle | Our product | Our price |
|---|---|---|---|---|---|
| **Insured** | AI vendor / deployer | A submission file that gets them quoted, renewed, or out of a stalled enterprise deal | **days** | Insurability Brief | **$2,500 / $5,000** |
| **Broker** | Retail/wholesale broker placing AI risk | A technical appendix so the submission is complete on first look | **days–weeks** | Insurability Brief (white-label) | **$1,000–$2,500 per submission** |
| **MGA / coverholder** | Armilla-type MGA, Lloyd's coverholder | Per-risk technical evaluation to support pricing and terms | **weeks–months** | Underwriting Evidence Pack | **per-assessment fee** |
| **Carrier / capacity** | Lloyd's syndicate, reinsurer | Portfolio-level measurement of agent exposure | **months** | Fleet attestation + portfolio report | partnership |
| **Claim** | Insurer, insured, counsel | Causal reconstruction: what the agent did, under what authority | **days** | Claim Causation Pack (Black Box) | **$2,500–$10,000** |
| **Renewal** | Insured / broker | Proof that controls still hold since binding | **recurring** | Continuous Attestation | **$500–$1,500/mo** |

**Where the 72-hour money is:** the top two rows. Insured and broker. Both are small, fast decisions,
both have a document deadline, and neither requires a carrier to adopt anything.

**Where the ceiling is:** the bottom three rows. Slower, but recurring and defensible.

---

## 2. THE FOUR PRODUCTS

### 2.1 INSURABILITY BRIEF — $2,500 (one product) / $5,000 (fleet, ≤10 agents) · 5 business days
**The 72-hour conversation, 5-day delivery.**

**Trigger (buyer's words):** *"Our enterprise customer requires proof of AI insurance before signature, and
our broker says the underwriter needs a technical review."* / *"Our renewal is in three weeks and the carrier
added an AI exclusion."*

**What it contains:**
1. **Agent inventory** — every agent, model, tool, and authority boundary, in one table (the AIBOM that
   procurement and underwriters now ask for by name).
2. **Control evidence** — what the agent can reach, what is gated, what is logged, what can be stopped and
   how fast, with the test that demonstrated it.
3. **Technical findings** — the same detector output we sell in offer #2/#3, written for an underwriter, not
   for a developer.
4. **Signed, hash-chained evidence bundle** with a standalone verifier — so the underwriter can check it
   without trusting us.
5. **Limitations page** — what we did not test, what we could not observe, what remains unknown. This page is
   why the file is credible.

**Engines:** `mcp-security-scanner` + `cainwitness` + `keystone/actuary.py` + `keystone/bundle.py`.

**Why $2,500 is cheap to the buyer:** an AI liability premium lands in the **$5,000–$25,000/year** range for
early-stage companies (no published schedule; broker-described bands), tech E&O medians are ~$3,700/year, and
a single enterprise contract at stake is worth 10–100× the brief. Price against the **deal**, not the hour.

**Honest limit:** we produce evidence; the underwriter prices. We do not promise a premium reduction, and we
say so in writing, because no published evidence yet shows certification reduces AI premium.

---

### 2.2 WARRANTY EVIDENCE PACK — $3,500–$7,500 · 10 business days
**For vendors selling against a performance guarantee.**

Armilla's warranty product responds when an **agreed KPI is missed** — no need to prove a model error.
Underwriting it requires a measured rate the insured can evidence and control. That is exactly what CAIN's
loop produces: a deterministic detector, an independent test, and a signed record.

**What it contains:**
- The KPI baseline, measured — not asserted.
- The test harness that re-measures it (so the buyer can re-run it).
- A signed chain of measurements over time, so degradation is visible before a claim.
- A **claims-ready causation record**: when the KPI was met, when it was not, and what changed.

**Engines:** `cainbench` / `keystone/agentci.py` + `keystone/recorder.py` + `keystone/actuary.py`.

**Buyer:** AI vendors whose enterprise MSA contains an SLA or accuracy guarantee; their broker.

---

### 2.3 CONTINUOUS ATTESTATION — $500–$1,500/month
**Renewal is the recurring revenue, not the audit.**

Underwriters care about the state at binding; carriers care about **drift after binding**. This is a monthly
signed attestation: agent inventory delta, new tools, new authority, control drift, incidents, and a fresh
fleet score — delivered as a bundle the insured forwards to their broker.

**Engines:** `caindrift` + `keystone/actuary.py` + `keystone/recorder.py` + Trust Desk delivery.

**Why it sticks:** it makes the next renewal cheaper to place and gives the broker a reason to keep the
account. It converts a one-off $2,500 into $6,000–$18,000/year.

---

### 2.4 CLAIM CAUSATION PACK (BLACK BOX) — $2,500–$10,000 per claim
**The highest-urgency purchase in the entire catalogue.**

At claim time three questions decide who pays: **what did the agent do, what was it authorized to do, and
what could it reach?** Most insureds cannot answer any of them, because agent logs are partial, mutable, or
gone.

**What it contains:**
- A replayable, hash-chained timeline.
- Authority reconciliation: granted vs. exercised.
- 5-layer fact segregation — OBSERVED / VERIFIED / DERIVED / UNVERIFIED / COUNTERFACTUAL — so the file cannot
  be attacked for overstating.
- Redaction-safe: the record **still verifies after redaction**, so it can be shared with counsel, the
  carrier, and the counterparty.

**Engines:** `keystone/recorder.py` + `cain/isolation/provenance_chain.py`.

**Buyer:** insured (to defend), insurer (to evaluate), broker (to manage the relationship). Price per
activation, with a **$1,000/month standby** retainer so the logs are pre-agreed before anything happens.

---

### 2.5 The partnership play (weeks 2–8, not 72 hours)
Become a **named technical-assessment partner** for one MGA or broker. Two shapes:

- **Referral panel:** they send insureds who need a technical file; we charge the insured a fixed fee; they
  get a complete submission. No commission, no licensing problem.
- **Per-submission evaluation:** they pay per risk reviewed. This is the version that scales, and it is the
  only one that can become real recurring revenue.

Target list: **Armilla** (Lloyd's coverholder/MGA — explicitly points insureds to audit/testing partners),
**Harbor** (funded to measure and insure agents), **Munich Re aiSure** (AI performance insurance),
AI-focused brokers (**Lockton**, **Alton Risk**, **Risklytics**, **Vouch**, **Embroker**).
Capacity behind Armilla: **Chaucer, AXIS, Convex** — the people who ultimately care about the file.

**Do not** pitch a carrier first. The carrier's cycle is quarters. Pitch the broker and the insured, who have
a document due this month.

---

## 3. THE 72-HOUR INSURANCE SPRINT

### Hour 0–2 — pick 15 targets
- 5 **AI vendors** with an enterprise-sounding product and a public agent feature (their deal is likely
  blocked on a COI or an AI questionnaire).
- 5 **brokers** who publicly place AI risk (search: "AI liability insurance broker", "AI E&O", "AI exclusion
  tracker").
- 5 **MGAs / insurtechs** that need technical risk data (Armilla, Harbor, PiiBIT/Convr-type underwriting
  platforms, AIUC).

### Hour 2–5 — produce one sample artifact
Run the real pipeline on a public surface and produce a **redacted, signed sample Insurability Brief**. One
real finding, one real bundle, one real verifier. This is the entire sales asset. No slides.

### Hour 5–7 — send 15 messages (see §5)
Attach the sample. Ask one question: *"is a technical file the blocker on your current submission?"*

### Hour 7–10 — publish the artifact
Put the sample bundle and the public key where a broker can verify it. The pitch is not "trust us" — it is
"run this yourself in 30 seconds."

### Day 2 — deliver
First paid brief, even at $2,500. Send 15 more messages.

### Day 3 — convert to recurring
Offer the **standby retainer** or **monthly attestation** to the same buyer. One happy insured with a renewal
coming is worth more than ten cold brokers.

**Realistic 72-hour outcome:** 1 brief ($2,500) or 1 claim pack ($2,500) + 6–10 conversations.
**Week 1–2:** 2 briefs + 1 broker relationship. **Month 2:** first per-submission or retainer revenue.

---

## 4. PRICING LOGIC (so nobody discounts in a panic)

| Buyer's stake | Our price | Ratio |
|---|---|---|
| Enterprise deal stalled at security review | $2,500 | <1% of a $500k contract |
| AI liability premium $5k–$25k/yr | $2,500 | 10–50% of one year's premium, once |
| Claim exposure (limit up to $5M per model at Armilla) | $2,500–$10,000 | <0.2% of the limit |
| Broker commission on a $25k premium (10–15%) | $1,000–$2,500 fee | paid out of one placement |

If a buyer says "too expensive," the answer is not a discount — it is a smaller scope: one agent, one product,
one control set, same price floor of **$1,500**. Never free.

---

## 5. OUTREACH COPY

**To an AI vendor (insured side):**

> Subject: the AI insurance question in your next enterprise contract
>
> Hi [name] — more enterprise buyers now require **proof of AI insurance** (and an AI indemnity) before
> signature, and the underwriter needs a technical review of your agents before they can quote. Most vendors
> have nothing to hand over, so the deal waits.
>
> I produce that file: agent inventory, authority boundaries, the controls you can actually demonstrate, and
> a signed evidence bundle the underwriter verifies offline. $2,500, five business days.
>
> Sample attached — it is a real bundle with a real verifier, not a deck. Worth 15 minutes?

**To a broker:**

> Subject: technical appendix for AI agent submissions
>
> Hi [name] — you're placing AI liability where the carrier wants a technical review and the insured can't
> produce one. I write that appendix: agent inventory, tool reach, gating, logging, kill-switch evidence, and
> a signed bundle the underwriter can check.
>
> Fixed fee, five days, white-labelled to your brand. Happy to do the first one at no charge so you can see
> whether it shortens the placement.

**To an MGA / carrier innovation team:**

> Subject: per-risk measurement for agentic AI exposures
>
> Hi [name] — you're writing or excluding agentic AI risk without a standard way to measure it. We produce a
> deterministic, evidence-derived fleet score (0–1000, no evidence = no score), plus a signed bundle that
> travels with the submission and a causation record at claim time.
>
> Worth a 20-minute call to see whether it fits your underwriting file? No exclusivity requested.

---

## 6. WHAT WE MUST NOT SAY (and why)

| Never say | Say instead |
|---|---|
| "We are an insurer / MGA / broker" | "We produce the technical evidence an underwriter uses" |
| "We can get you coverage" | "We prepare the file; the carrier decides" |
| "This will reduce your premium by X%" | "No published evidence shows certification reduces AI premium yet; the underwriter prices" |
| "This is a certificate of insurance" | "This is a signed technical evidence bundle — it is not a COI" |
| "ISO 42001 compliant" / "EU AI Act compliant" (unless actually assessed) | "Evidence aligned to ISO/IEC 42001 control areas; no certification held" |
| "Actuarially priced" | "Deterministic risk score from recorded evidence; not an actuarial filing" |
| "Insurers are using us" | "We are proposing a pilot to [named] — no insurer has adopted it yet" |

These are not legal caution — they are the reason the product is credible. A broker who catches us overstating
once will never use us again, and the entire value of the file is that it does not overstate.

---

## 7. ENGINE REALITY CHECK — read before shipping anything to an insurer

**Use `keystone/actuary.py`. Do not ship `cain/insurance.py` output to a carrier yet.**

`keystone/actuary.py` is honest: with **zero decisions it returns `score: None`, band `NO_EVIDENCE`**, and it
caps a fleet at 399–599 if a single high-risk action ran ungated. Every adjustment is listed so the number can
be recomputed by hand. That is what an underwriter can accept.

`cain/insurance.py` (770 lines) has a real deterministic scoring model, but it currently **fails open** on
empty evidence. Verified 2026-11-01 against an empty fleet:

```
score 750 | tier PREFERRED_TIER_25PCT_DISCOUNT | discount $25,000 (on a $100k baseline)
iso_42001 True | eu_ai_act True | MPL $50,000
```

Two defects that make it unusable in an insurance context:

1. **Cold start is optimistic.** Zero evidence → score 750, "preferred," 25% discount. That inverts the
   doctrine *"UNKNOWN/ERROR never become ALLOW or TRUSTED."* Tests encode it (`COLD_START_PRIME`, rating A).
2. **Compliance flags are hardcoded, not derived.** `iso_42001_compliant=True` is set unconditionally in both
   paths; `eu_ai_act_compliant` is inferred from a hash-verification rate. Neither is evidence of compliance,
   and putting either in front of an underwriter would be a misrepresentation.

Interestingly, the repo already flags this pattern: `scripts/falsework/benchmark/corpus/insurance_optimistic_default/`
is a named falsework sample. The detector knows; the engine still does it.

**Action:** until that engine is corrected (cold start → `NO_EVIDENCE`, compliance flags → `NOT_ASSESSED`),
all insurance deliverables use ACTUARY KEYSTONE records. If the correction is made, re-run
`tests/test_cain_phase5.py`, `test_trifecta_integration.py`, `test_cain_sandbox_monetization.py` and update the
assertions that currently expect the optimistic default.

---

## 8. SIX-WEEK PATH (only after the first paid brief)

| Week | Goal | Measure |
|---|---|---|
| 1 | 5 Insurability Briefs sold or 3 + 1 claim pack | $7,500–$12,500 |
| 2 | 1 broker white-label agreement | 2 submissions/week |
| 3 | First monthly attestation signed | $500–$1,500 MRR |
| 4 | MGA pilot proposal (Armilla / Harbor / Munich Re aiSure) | one meeting |
| 5 | Per-submission pricing agreed with the broker | unit economics proven |
| 6 | Publish an anonymised, verifiable case study | inbound |

**Gate:** do not build anything new for this vertical until one of weeks 1–3 has actually been paid. The
engines exist. The only missing input is a signed submission file with a customer's name on it.

---

## 9. HONESTY INVARIANTS

- CAIN is **not** an insurer, broker, MGA, coverholder, or licensed intermediary. It sells technical evidence.
- **No insurer, MGA, or broker has agreed to use CAIN.** Every reference above is a target, not a customer.
- **No premium reduction is promised or implied.** No published evidence yet shows certification lowers AI
  premium; the underwriter decides.
- `keystone/actuary.py` outputs a **risk score from recorded evidence** — not an actuarial filing, not a
  premium, not a discount, not a compliance certificate.
- Customer/revenue status remains **founder-attested and small**. No patents filed. No third-party audit. No
  SOC 2. Team of three: Vincent Noriega (founder), Lena Noriega, Monica Diaz.
- Consensus co-signs evidence; it can never make an unauthorized action authorized or bind coverage.

---

## Appendix — sources checked 2026-11-01

- Armilla AI — Lloyd's coverholder/MGA; standalone affirmative AI liability; limits to **$25M aggregate /
  $5M per model**; capacity from **Chaucer, AXIS, Convex**; technical review + ISO 42001-aligned governance
  evidence as underwriting inputs; "bindable in 24 hours"; warranty responds to a missed agreed KPI.
- Armilla, 2026-08-18 — a year of underwriting AI liability; ISO generative-AI exclusion template published,
  agentic template in progress; 54% of $1B+ revenue orgs deploying agents (KPMG Q1 2026).
- Harbor, 2026-10-13 — **$10M seed** to find, measure and insure AI agents; risk framework mapped to NIST AI
  RMF / SR 26-2 / EU AI Act.
- Risklytics, 2026-09-12 — tech E&O median **$3,700/yr**, cyber **$2,900/yr** (survey of 3,000+ startups,
  2026-05-21); AI exclusions tracker.
- AgentInsured, 2026-04-23 — no standardised rate schedule for AI liability; premium drivers = deployment
  scope, autonomy, certification posture, sector.
- Geneva Association, Oct 2025 — >90% interested in dedicated AI cover; two-thirds would pay 10%+ more.
- Munich Re **aiSure** — AI performance insurance.
- Lloyd's / LMA — cyber adequacy "marginal", "rapid weakening"; AI amplifying cyber uncertainty.
