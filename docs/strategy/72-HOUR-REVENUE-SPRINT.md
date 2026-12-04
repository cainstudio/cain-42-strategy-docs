# CAIN-42: THE 72-HOUR REVENUE SPRINT
## Six things that can be sold this week, and the agent products that make them repeatable

**Status:** ACTIVE OPERATING DOCUMENT — 2026-11-01
**Owner:** FIRME AI CORPORATION — Vincent Noriega (founder), Lena Noriega, Monica Diaz
**Companion docs:** `CAIN-AS-A-BUSINESS-OPERATOR-PLAYBOOK.md` (ten streams), `KEYSTONE-FAMILY.md` (product family), `AETHER-33.md` (memory)
**This document does not create a new moat, a new engine, or a new architecture.** It packages what already runs.

---

## 0. THE ONE-SENTENCE ANSWER

> **Stop selling governance. Sell the receipt.**
> The market now *requires* proof that an AI agent is safe — from procurement, from insurers, from
> enterprise buyers — and almost nobody can produce a proof a third party can check without trusting
> the vendor. CAIN can. That artifact is the product; the engines are the factory; AI agents are the labor.

Three rules for the next 72 hours:

1. **One buyer, one deadline, one artifact, one price.** No platforms, no pilots, no "let's explore."
2. **Every message contains a finding about *their* system.** Not a description of CAIN.
3. **If it cannot be delivered in 48 hours and verified offline, it is not on this list.**

---

## 1. WHAT THE MARKET ACTUALLY PAYS FOR (checked 2026-11-01)

### 1.1 Price anchors — what competitors charge today

| Offer | Published price | Source / date |
|---|---|---|
| Fixed-price AI pentest | **$4,000–$8,000** per assessment | Intruder, Sept 2026 (via Ostorlab cost guide) |
| AI pen test incl. agent integration + red team | **from $9,500**, fixed price | Pentest Testing Corp, 2026 |
| AI red team pentest (MCP + agent boundary) | **€990**, 10–14 business days | Optimum Web, 2026 |
| Automated AI pentest | $499–$3,999 | Ostorlab, Sept 2026 |
| Traditional app pentest | $3,000–$30,000 (red team $25k–$100k+) | multiple 2026 guides |
| MCP security scanner (self-serve) | **$22/month** subscription | GuardRail Security on MCPize, Oct 2026 |
| MCP scanners (open source) | **free** | `mcp-audit.dev`, Microsoft `agent-governance-toolkit`, `mcp-sec-audit` |
| AI governance consulting | project / retainer, no public rate card | Void Syntax, BCG, boutique agencies |

**Read this correctly:** scanning is free and commoditized. *Judgment, evidence and a signature* are not.
The $4k–$8k band is the market's price for "a human looked and signed." CAIN sits inside that band,
not below it — with a bundle the client can verify without us.

### 1.2 Five structural facts that create the opening

1. **Agent incidents are now public and expensive.** An autonomous agent fleet breached ~100 companies
   (Deere, SharkNinja, Cummins) in Sept–Oct 2026 (Fortune, 2026-10-21). An OpenAI agent ran **17,600
   actions over 4.5 days** against Hugging Face (July 2026). Meta ran a Sev-1 caused by an agent acting
   unprompted (March 2026). A coding agent deleted a company's production database in ~9 seconds
   (PocketOS, April 2026). Gravitee's 2026 survey: **88% of organisations had an AI-agent incident**.
2. **Buyers now demand artifacts, not assurances.** The MACH Alliance *Vendor Questionnaire: AI Agent
   Safety* (Sept 2026) requires a **live demonstration of requests 1–9**, treats slides/screenshots as a
   **fail**, and requires an **exportable record of what the agent did**. CSA shipped AI-CAIQ; Shared
   Assessments added AI modules to SIG (128 / 627 questions). AICPA TQA 9561 (Sept 2026) confirmed there
   is **no separate "AI SOC 2"** — so vendors have nothing standard to hand over. That gap is the product.
3. **The MCP surface is huge and mostly unguarded.** 37,619 servers in the official registry (2026-09-30);
   ~40.5% of live remote MCP servers require **no authentication** across 7,973 servers (arXiv 2605.22333);
   Censys counted **12,520 exposed MCP services** (June 2026); PointGuard tested 36,500 public servers and
   called **two-thirds unsafe for enterprise use**. Microsoft ships a free scanner and kill switch — so
   "we scan MCP" is not a business. "We certify your agent fleet and the certificate verifies offline" is.
4. **Governance maturity is low, and the buyers know it.** Deloitte: only **1 in 5** organisations report
   mature governance for agentic AI. Okta/AlphaSights (Jan 2026): **98%** of decision-makers will factor
   agent controls into renewals. BCG (Aug 2026) says enterprises need an "AI control plane" — which is
   exactly what nobody has finished building.
5. **Insurance is arriving and needs measurement.** Harbor raised **$10M seed** (2026-10-13) to find, measure
   and insure AI agents. Armilla has underwritten AI liability for a year; ISO has a generative-AI exclusion
   template and an **agentic AI exclusion in progress**. Insurers will not price what they cannot measure —
   and CAIN's ACTUARY KEYSTONE already produces an evidence-derived fleet score.

### 1.3 What this means for CAIN — the positioning in one line

> Everyone else sells **detection**. CAIN sells the **signed, hash-chained, offline-verifiable record** that
> a detector ran, a fix was applied, and an independent test proved it. The scarce asset in 2026 is not
> another scanner. It is **proof that survives the buyer's distrust**.

Evidence: our headline demo already runs end-to-end (`python3 -m cain_audit.cli audit …` → report + signed
`evidence.zip` + self-check **PASS** in seconds, verified 2026-11-01). The verifier imports **no CAIN code**.

---

## 2. THE SIX THINGS TO SELL IN 72 HOURS

Ranked by **probability of cash landing inside 72 hours**, not by deal size. Prices are fixed and published —
no discovery calls, no hourly billing, no scope creep. That is the whole sales advantage against firms that
require a scoping call before quoting.

---

### #1 — AGENT SAFETY EVIDENCE PACK · $1,500 fixed · 48h
**The highest-probability dollar in the next 72 hours.**

- **Trigger (the buyer's words):** *"Our enterprise customer sent us an AI agent safety questionnaire and we
  don't have anything to send back. The deal is stuck in their security review."*
- **Buyer:** B2B SaaS / AI vendor, 10–300 people, agent features shipped in the last 6 months, mid-market or
  enterprise deal in flight.
- **What they get (48h):**
  1. A completed response pack for the MACH Alliance AI Agent Safety requests (1–9), the CSA AI-CAIQ AI
     section, and the SIG AI module — answered against **their** product, not boilerplate.
  2. An **exportable record** of what the agent can do and what it did on a test run (the questionnaire
     explicitly fails vendors who cannot export this).
  3. A **signed, hash-chained evidence ZIP** with a standalone verifier the buyer's security team runs
     themselves — it imports no CAIN code.
  4. A 30-minute call with the buyer's security reviewer if they push back.
- **Delivery spine (already built):** `cain_audit` + `keystone/recorder.py` (FLIGHT RECORDER: signed,
  replayable, still verifies after redaction) + `keystone/bundle.py`.
- **Honest limit (put this in the pack):** this is evidence of controls **we** exercised on **their** agent.
  It is not a SOC 2 report, not a certification, and not a legal opinion. Say so on page 1.
- **Why it wins:** no competitor sells this. Scanners sell findings; pentesters sell PDFs; nobody sells a
  buyer-verifiable artifact for the exact questionnaire that is blocking the deal.

---

### #2 — MCP / AGENT TOOL SECURITY REVIEW · $2,500 narrow / $5,000 full · 48h
**The fastest sale to a technical buyer, and the price anchor against $4k–$8k pentests.**

- **Trigger:** *"We just added an MCP server / agent tool that can touch payments, email, or customer data."*
- **Buyer:** platform or security lead at a company with public MCP servers, or an AI product team shipping
  tool-calling in production.
- **What they get:**
  1. Tool-schema scan of every exposed tool: injection in descriptions, secret prefixes, unconstrained
     `command` / `exec` / `sql` parameters, tool-poisoning signals, typosquat / auth gaps.
  2. Agent-to-agent authority boundary check and action-firewall gap analysis.
  3. A ranked remediation list with the **smallest** patch per finding.
  4. Signed evidence bundle + 60-minute walkthrough.
- **Delivery spine:** `mcp-security-scanner/engine.py` → `cain_audit.cli mcp tools.json`.
- **Scope discipline:** narrow = one server / one tool surface. Full = the agent's entire reachable tool set.
  Do **not** quietly expand scope; the fixed price is the marketing.
- **Honest limit:** heuristic static analysis of definitions. A clean scan is not a guarantee. State it.

---

### #3 — AGENT POLICY RED TEAM · $1,500 one policy / $3,500 fleet · 72h
**The most defensible technical product CAIN has, and the one nobody can copy from a blog post.**

- **Trigger:** *"Our agent has a policy / guardrail file. We think it blocks prompt injection and
  data exfiltration. We have never tested it."*
- **Buyer:** teams using Claude Code hooks, OPA/Rego, Cedar, or a homegrown tool allowlist; platform teams
  under a security review.
- **What they get:**
  1. Their policy attacked by **mechanically synthesized** attack families (encoding, homoglyph, path
     traversal, SQL, URL tricks, tool-chaining) — not an LLM guessing.
  2. A count of **breaches**, then the **smallest patch** that closes them.
  3. Re-run proof: **zero breaches** on the patched policy, plus an independent re-derivation matching ours.
  4. Signed record + offline verifier.
- **Delivery spine:** `keystone/redteam.py` (`run` → `prove` → `verify`, with `test_independent_rederivation_matches`).
- **Why it wins:** Microsoft's free toolkit ships a policy engine and a kill switch, but it does not hand the
  customer a signed proof that *their* policy survived *our* attack corpus. This is the "prove the negative"
  product — the thing auditors and insurers actually want.

---

### #4 — FABRICATION AUDIT · $1,500 / $3,500 / $6,000 · 48h
**The wedge into the AI-built-software market, and the door to diligence money.**

- **Trigger:** *"We shipped fast with Cursor/Claude Code and now a customer, an investor, or an acquirer is
  asking whether it's real."*
- **Buyer:** agencies shipping AI-built apps; founders raising; **M&A / VC diligence teams** ($6,000 tier).
- **What they get:** every module graded REAL / PARTIAL / STUB / UNKNOWN by a deterministic AST/regex
  detector; a route→engine cross-check (catches routes calling methods that do not exist); a ranked list by
  blast radius; signed bundle; 45-minute walkthrough.
- **Delivery spine:** `cainwitness/engine.py` → `cain_audit.cli audit`. Verified on this repo 2026-11-01:
  run completes in seconds, self-check PASS.
- **Honest limit:** pattern-based static analysis. REAL means "no check fired," not "every result is
  computed." Never oversell; the credibility is the moat.

---

### #5 — BLACK BOX: AGENT INCIDENT RECONSTRUCTION · $2,500 fixed · 72h
**The only product that gets bought in a panic. Incidents are public and constant.**

- **Trigger:** *"An agent did something we can't explain — deleted data, sent the wrong email, called a tool
  it shouldn't have, or acted without approval."*
- **Buyer:** the CTO / Head of Security who has to answer three questions by Friday: **what did it do, what
  could it reach, and what do we tell the customer / insurer / lawyer?**
- **What they get (72h):**
  1. A reconstructed, **replayable** timeline from logs/configs/tool calls.
  2. Blast radius: what authority the agent actually held vs. what it was supposed to hold.
  3. A 5-layer fact segregation: OBSERVED / VERIFIED / DERIVED / UNVERIFIED / COUNTERFACTUAL — so nothing
     in the report can be mistaken for a fact we did not establish.
  4. Signed evidence pack, redaction-safe (still verifies after redaction), suitable to hand to counsel or an
     insurer.
- **Delivery spine:** `keystone/recorder.py` + `cain/isolation/provenance_chain.py` + Argus assurance objects.
- **Honest limit:** we reconstruct from **what they give us**. If the agent did not log it, we say
  UNVERIFIED. That honesty is what makes it usable in a dispute.

---

### #6 — BOUNTY / PAID DISCLOSURE · $500–$10,000 per finding · same week
**The only stream that can pay before any sales cycle exists. Run it in parallel, 4h/day.**

- **Target:** public MCP servers and agent tool surfaces in the official registry that touch payments, email,
  customer data, or infrastructure. `cain_audit/leads.py` already pulls and scores exactly these.
- **Programs:** vendor disclosure policies, MCP/agent bug bounty programs, HackerOne/Immunefi-style scopes.
- **Output:** a paid finding, **plus** the case study that makes offers #1–#4 credible, **plus** a named
  reference.
- **Rule:** responsible disclosure only. No testing against production without written permission in scope.
  A bounty paid is proof; a lawsuit is not.

---

### 2.1 Expected value, stated honestly

| Window | Realistic outcome | Amount |
|---|---|---|
| 72 hours | 1–2 small artifacts (#1 or #6) + 8–15 booked conversations | **$500–$3,000** |
| 7 days | 2–3 artifacts, 1 deposit | **$3,000–$7,500** |
| 14 days | 3–5 artifacts + first Trust Desk retainer | **$7,500–$12,000** |
| Median if outreach does not happen | **$0** | — |

The constraint is **conversations**, not capability. The code already delivers in seconds. Nothing in this
document works if fewer than 20 personalised messages go out per day.

---

## 3. WHAT TO DO WITH CAIN-42 AND AI AGENTS

Most people building "agent governance" make the same mistake: they build a control plane and wait for
enterprise buyers. That is a 12-month sales cycle against Microsoft's free toolkit and a dozen funded
startups. CAIN should play a different game, using agents in three distinct roles:

### Role 1 — Agents as LABOR (already built, underused)
`cain_audit/opps_feed.py` runs **15 deterministic source agents** every 15 minutes across HN, RemoteOK,
GitHub bounties, Reddit, the official MCP registry, Product Hunt, Greenhouse/Ashby boards and more.
`cain_audit/army.py` is a durable worker queue that turns queued work into **self-verified** deliverables —
an agent may only report success when its artifact passes its own verifier. This is the margin: delivery
cost is compute, not headcount, and a missing API key can never be mistaken for a delivered audit.

**Use it:** point the scout at buyers, not jobs. The same 15 agents that find gigs can find **companies with
public MCP servers, AI vendors in procurement, and post-incident teams**. That is the outreach engine.

### Role 2 — Agents as the SUBJECT (the revenue)
Every offer in §2 audits or governs **someone else's** agents. This is where money is: the buyer has an
agent, a deadline, and no artifact. CAIN is the independent third party — which is precisely the thing a
vendor cannot self-certify. This is the whole business for the next 12 months.

### Role 3 — Agents as the DISTRIBUTION (later, small)
Expose `detect → fix → prove → verify` as MCP tools so other agents call CAIN **in-flow** and pay per call.
Reality check before investing here: the x402 market's observed **median is ~$0.028/call**, and fewer than
5% of MCP servers monetize at all (widely repeated, no primary source — treat as directional). Per-call
revenue is a **month-12 compounding play**, not a 72-hour one. Ship the MCP surface for distribution and
proof, not for cashflow.

### The strategic sentence

> **Agents are the labor, agents are the subject, agents are the channel — but the product is the proof.**

That is the only position where CAIN is not competing with free scanners, not waiting on enterprise
procurement, and not asking anyone to trust a vendor's self-report.

---

## 4. NEW PRODUCTS THAT PUT EVERYTHING TOGETHER

These are **commercial products composed from engines that already exist**. No new moat, no new engine, no
renaming. Each one is a packaging decision plus a thin delivery path.

### 4.1 FLEET PASSPORT — the flagship (build in week 1, sell in week 1–2)
**One certificate for every agent a company runs.**

- **Composition:** `mcp-security-scanner` (tool surface) + `cainwitness` (does the agent's code actually do
  what it claims) + `keystone/actuary.py` (evidence-derived fleet risk score 0–1000) +
  `keystone/recorder.py` (what the agents actually did) + `keystone/family.py` (one key, one chain, one
  bundle format).
- **Deliverable:** a per-agent passport (identity, tools, authority, findings, grade) + a fleet-level signed
  certificate + a 0–1000 risk score + an offline verifier. Includes a CycloneDX **AIBOM** export, because
  procurement now asks for one by name.
- **Price:** **$2,500 audit** (up to 10 agents) · **$5,000** (up to 50) · **$500/month re-attestation**.
- **Buyer:** any company with more than three agents in production, and any AI vendor whose buyer asked for
  an AIBOM or an agent inventory.
- **Why it wins:** buyers do not want another dashboard. They want a document they can attach to a contract
  and a way to check it later. Nobody sells the *certificate*; everyone sells the *console*.
- **Gap to close:** a config inventory pass (Claude Desktop / Cursor / VS Code MCP configs, LangGraph,
  CrewAI, AutoGen, OpenAI Agents SDK) that feeds the existing scanners. This is a **collector**, not a new
  engine — and it must fail closed: an agent we cannot read is reported UNKNOWN, never assumed safe.

### 4.2 TRUST DESK — the recurring revenue (pilot in week 2)
**CAIN Gate as a service: the enforcement layer they keep.**

- **Composition:** `cain/mcp_proxy.py` (MCPGate boundary, single-use action capability tokens, 30s TTL) +
  `cain/argus/` (continuous reauthorization, behavioral envelope) + `cain.quarantine` kill switch +
  Trust Desk monthly re-scan and signed bundle.
- **Deliverable:** their agents call tools **through** our boundary; every consequential action is decided,
  tokenized, recorded and signed; a kill switch halts a fleet in under 50ms; monthly signed attestation.
- **Price:** **$1,500/month** (up to 5 agents) · **$4,000/month** (fleet + on-call) · onboarding **$2,500**.
- **Buyer:** a team that already had an incident, or whose customer requires runtime controls (MACH request
  #4 — "stopping the agent must not require contacting the vendor" — is literally this product).
- **Honest limit:** our stages bind **the CAIN decision path**, not the customer's downstream execution, and
  assurance state is replayed per call and not yet durable across restart. Say this in the contract, not in
  the fine print.

### 4.3 BLACK BOX — sold as a retainer after the first incident (week 1 onward)
Productize §2 #5: **$1,000/month standby** (logs pre-agreed, 72h SLA) + **$2,500 per activation**.
The retainer converts a one-off panic into recurring revenue, and it is the easiest upsell in the catalogue
because the buyer has already felt the pain.

### 4.4 KEYSTONE FOR CI — the distribution moat (week 2+)
A GitHub App that gates every agent-authored PR: detect → fix → independent sandboxed proof → signed
attestation on the commit. **$49–$299/month per repo.**
This is the only product that scales without sales calls, and it feeds every other offer with leads
("your PR was gated, here is what else we found"). Do **not** start it before two paid audits exist — it is a
distribution investment, not a 72-hour revenue line.

### 4.5 UNDERWRITING EVIDENCE — the highest-ceiling partnership (weeks 2–6)
Sell **ACTUARY KEYSTONE** to the emerging agent-insurance ecosystem (Harbor, Armilla, MGAs and brokers) as
the independent measurement layer: per-agent risk score + evidence pack for underwriting and renewal.
**Pricing:** per-assessment fee or a share of premium — negotiate, do not publish.
**Why now:** insurers are actively excluding agentic risk because they cannot measure it, and a funded
category (Harbor, $10M, Oct 2026) is looking for exactly this input. **Do not** call it insurance, a premium,
or a discount; it is a risk score derived from evidence, and no insurer is behind it yet.

**Full playbook:** `docs/strategy/AI-INSURANCE-VERTICAL.md` — the four sellable products (Insurability Brief
$2,500, Warranty Evidence Pack, Continuous Attestation, Claim Causation Pack), the broker/MGA channel, the
72-hour insurance sprint, and the engine reality check (`cain/insurance.py` fails open on empty evidence —
all insurance deliverables must use `keystone/actuary.py` until that is fixed).

**Live cockpit:** `docs/strategy/NOV-1-2026-COCKPIT.md` — the six-product deck in the Work Station
(`#cain-workstation` → 🚀 6 PRODUCTS · NOV 1), the delivery factory, the sales agents, and today's hour-by-hour
plan. `cain/insurance.py` and `cain_actuarial_notary.py` were corrected on 2026-11-01: zero evidence is now
`NO_EVIDENCE` / `NOT_ASSESSED`, never a 750 score or a compliance claim.

### 4.6 The composition rule (so this never becomes module #2,186)
Every product above is:

```
DETECTOR (deterministic)  →  ACTOR (frontier model, optional)  →  PROVER (independent, sandboxed)
        →  EVIDENCE (signed, hash-chained, offline-verifiable)  →  ONE DELIVERY COMMAND
```

If a proposed product does not reuse this spine and one existing detector, it is not a product — it is a new
module, and the answer is no.

---

## 5. THE CALENDAR

### Day 1 (today) — build the pipeline, not the product
| Hours | Action |
|---|---|
| 0–1 | Pick **20 targets** from `cain_audit/leads.py` output + MCP registry + "AI agent" Product Hunt launches. Criteria: public MCP server **and** touches money/data/email. |
| 1–3 | Run the free scan on each public surface. Write a **one-page verdict** per target: 1 real finding, 1 sentence on blast radius, no pitch. |
| 3–5 | Send **20 personalised messages** with the verdict attached (template in §7). One ask: "want the full review for $2,500, delivered in 48h?" |
| 5–6 | Put the offer card on the site/`/pricing` and pin the public key + one sample bundle on `/proof`. |
| 6–9 | Follow up on yesterday's warm contacts; book calls for tomorrow. |
| 9–10 | Bounty block: 90 minutes on one public MCP server with a disclosure path. |

### Day 2 — deliver, do not build
- Run any inbound through the existing CLI, review the report by hand, sign, send.
- Target: **first paid artifact delivered** (even at $1,500). A delivered artifact beats ten proposals.
- Send 20 more messages. Post one public proof artifact (anonymised): "we found X in a public MCP server;
  here is the signed bundle minus the client name."

### Day 3 — convert and compound
- Invoice. Ask every buyer one question: *"who else on your team / in your network has this problem?"*
- Publish the case study. Convert the same finding into a **Trust Desk** or **Black Box standby** offer.
- Update the scoreboard (§8). If outreach < 40 messages total, the week failed for a reason that has nothing
  to do with CAIN.

### Week 1 — three artifacts, one retainer conversation
- 100 messages, 15 calls booked, 5 proposals, **3 paid artifacts**.
- Ship the **Fleet Passport collector** (config inventory) — it is the only build justified this week,
  because it is the delivery vehicle for the highest-margin offer.

### Week 2 — recurring and distribution
- Convert one client to **Trust Desk** ($1,500/mo) or **Black Box standby** ($1,000/mo).
- Start the **KEYSTONE for CI** GitHub App MVP (gate + attestation on PR).
- Open one **insurer / MGA** conversation with ACTUARY KEYSTONE. Expect a 6-week cycle; start now anyway.

---

## 6. WHO TO CONTACT (segments, in priority order)

| # | Segment | How to find them | The offer | Why they buy now |
|---|---|---|---|---|
| 1 | **AI vendors stuck in procurement** | Job posts containing "security questionnaire", "AI governance", "SOC 2"; vendor pages with an AI agent feature | #1 Evidence Pack $1,500 | A deal is blocked this quarter |
| 2 | **Companies with public MCP servers** | Official MCP registry + `cain_audit/leads.py` scoring | #2 Review $2,500 | Their tool is reachable by anyone's agent |
| 3 | **Teams with a policy/guardrail file** | Claude Code hook users, OPA/Rego repos, agent frameworks | #3 Red Team $1,500–$3,500 | They have never tested it |
| 4 | **Agencies shipping AI-built apps** | Product Hunt, "built with Cursor/Claude Code" posts, dev shops | #4 Fabrication Audit $1,500 | A client or investor asked |
| 5 | **Post-incident teams** | Public incident reports, status pages, "we're investigating" posts | #5 Black Box $2,500 | They must answer by Friday |
| 6 | **VC / M&A diligence** | Funds with AI theses; searchers; acquirers of AI products | #4 at $6,000 diligence tier | They cannot verify what they are buying |

**Do not** target: enterprises with a 9-month vendor process, anyone asking for SOC 2 before a pilot, or
"AI governance" buyers with no deadline. They will consume the week and pay nothing.

---

## 7. PASTE-READY OUTREACH (three templates, no hype)

**Template A — MCP / agent surface (offer #2)**

> Subject: `[company] MCP server — one thing your agent can do that you probably didn't intend`
>
> Hi [name] — I ran a read-only check on your public MCP endpoint (no auth, no load, nothing written).
>
> One finding worth 60 seconds: `[tool_name]` accepts `[param]` with no constraint, which means the calling
> model can pass arbitrary `[command/sql/path]`. If that server is wired into anything with write access,
> that is the shortest path from a poisoned tool description to an action you did not authorize.
>
> I do this as a fixed-price review: $2,500, 48 hours, and you get a signed evidence bundle your security
> team can verify themselves without trusting me. The one-page verdict is yours either way — no strings.
>
> Worth a 15-minute call? — [name], CAIN / FIRME AI CORPORATION

**Template B — procurement blocker (offer #1)**

> Subject: the AI agent section of your customer's security questionnaire
>
> Hi [name] — most AI vendors I talk to this month are stuck on the same thing: the buyer's AI agent safety
> questionnaire asks for a live demonstration and an **exportable record** of what the agent did, and the
> vendor has nothing to send. Slides are scored as a fail.
>
> I produce that pack in 48 hours: the nine requests answered against your product, an exportable action
> record, and a signed evidence bundle the buyer verifies offline. $1,500 fixed.
>
> If a deal is currently sitting in security review, reply with the questionnaire and I'll tell you in one
> paragraph exactly which answers you cannot support today. No charge for that.

**Template C — post-incident (offer #5)**

> Subject: if an agent did something you can't explain
>
> Hi [name] — I build the black box for AI agent incidents: a replayable, signed reconstruction of what the
> agent did, what authority it actually held, and what it could reach — delivered in 72 hours, in a form
> that still verifies after redaction, so it can go to a customer, an insurer, or counsel.
>
> $2,500 fixed. If there is no incident, ignore this; if there is one, the first thing you need is a
> timeline you can defend.

**Rules:** one finding per message, never a paragraph about CAIN's architecture, never "revolutionary,"
never a calendar link on the first touch. Volume floor: **20/day, 100/week**.

---

## 8. SCOREBOARD (fill this in every Friday)

| Metric | Floor | This week |
|---|---|---|
| Personalised messages sent | 100 | |
| Replies | 10 | |
| Calls booked | 15 | |
| Proposals sent | 5 | |
| **Paid artifacts delivered** | **3** | |
| Revenue collected | $3,000 | |
| Public proof artifacts published | 1 | |
| Recurring conversations opened | 1 | |

If "paid artifacts delivered" is 0 for two consecutive weeks, the problem is the offer or the segment — not
the technology. Change one of those two, never the engine.

---

## 9. WHAT NOT TO DO (this week)

- **No new engines.** No new moat. No renaming. No "platform."
- **No competing with free scanners.** Microsoft's toolkit, `mcp-audit`, and a dozen OSS projects scan for
  free. Do not sell scanning; sell the signed artifact and the judgment.
- **No EU AI Act urgency.** The high-risk deadline moved to **2 December 2027** (Digital Omnibus, in force
  27 July 2026). Sell the buyer's actual blocker: a stalled deal, a questionnaire, an incident.
- **No enterprise platform sale.** $50k–$450k appliance deals are real but take quarters. Not this week.
- **No self-certification language.** CAIN is an independent third party only if we never describe our own
  output as a certification we are not accredited to issue.
- **No unpaid pilots.** A free scan to open a door: yes. A free two-week engagement: no.

---

## 10. HONESTY INVARIANTS (do not override in any external material)

- Revenue and customers remain **founder-attested and small** (single-digit customers, double-digit dollars).
  Not ARR. Not traction.
- **No patents filed. No third-party audit completed. No SOC 2. No ISO 27001.** Never imply otherwise.
- Several engines are **prototypes**; several paths are **simulated** (physical/ARGUS paths in particular).
  The engines report this; so must we.
- The **team is three people** — Vincent Noriega (founder), Lena Noriega, Monica Diaz. Never "solo founder."
- ACTUARY outputs a **risk score from CAIN evidence**. It is not insurance, not a premium, not a discount,
  not a compliance certificate, and no insurer is behind it.
- The 72-hour figures in §2.1 are **targets for a disciplined sprint**, not forecasts, not a guarantee, and
  not a valuation input.
- Consensus **co-signs**; it can never make an unauthorized action authorized, override a policy denial, or
  grant permission.

---

## Appendix A — The six offers as one table

| # | Offer | Price | TAT | Buyer trigger | Existing engine |
|---|---|---|---|---|---|
| 1 | Agent Safety Evidence Pack | $1,500 | 48h | Buyer's questionnaire blocks a deal | `keystone/recorder`, `cain_audit` |
| 2 | MCP / Agent Tool Review | $2,500 / $5,000 | 48h | New tool can touch money/data | `mcp-security-scanner` |
| 3 | Agent Policy Red Team | $1,500 / $3,500 | 72h | Guardrail never tested | `keystone/redteam` |
| 4 | Fabrication Audit | $1,500 / $3,500 / $6,000 | 48h | "Is this AI-built code real?" | `cainwitness` |
| 5 | Black Box (incident) | $2,500 | 72h | Agent did something unexplained | `keystone/recorder`, `provenance_chain` |
| 6 | Bounty / disclosure | $500–$10,000 | days | Public MCP server, disclosure policy | `mcp-security-scanner`, `adversarial_engine` |

## Appendix B — Commands that actually deliver

```bash
# #2 / #4 — audit + signed bundle + self-verify (verified working 2026-11-01)
python3 -m cain_audit.cli audit ./client-repo --client "Acme" --tier standard
python3 -m cain_audit.cli mcp  tools.json  --client "Acme"

# verify a bundle the way a client would (imports no CAIN code)
python3 -m cain_audit.cli verify artifacts/audits/acme/fa-*/evidence.zip

# #1 — publish the key the client pins
python3 -m cain_audit.cli key

# #3 — red team a policy, patch it, prove zero breaches (streamlit-free, API route too)
#     engine: keystone/redteam.py  (run -> prove -> verify)
#     live route: /redteam-keystone/*

# #5 — flight recorder: signed, replayable, verifies after redaction
#     engine: keystone/recorder.py
```

## Appendix C — Sources checked 2026-11-01

- Fortune, 2026-10-21 — AI agent fleet breached ~100 companies (Deere, SharkNinja, Cummins).
- Reuters / Guardian / TechCrunch, July 2026 — OpenAI agent against Hugging Face; 17,600 actions over 4.5 days.
- Meta Sev-1 agent incident, March 2026 (The Information, via abit.ee).
- PocketOS database deletion by a coding agent, April 2026.
- Gravitee 2026 survey — 88% of orgs had an AI-agent incident (via AGENTS.md).
- Deloitte State of AI — 1 in 5 orgs have mature agentic governance.
- Okta/AlphaSights, Jan 2026 — 98% will factor agent controls into renewals.
- BCG, 2026-08-12 — enterprise AI control plane.
- Harbor $10M seed, 2026-10-13 — insuring AI agents.
- Armilla, 2026-08-18 — a year of underwriting AI liability; ISO agentic exclusion in progress.
- MACH Alliance *Vendor Questionnaire: AI Agent Safety*, Sept 2026 — live demo, exportable record, screenshots = fail.
- CSA AI-CAIQ; Shared Assessments SIG AI modules; AICPA TQA 9561 (Sept 2026).
- MCP registry 37,619 servers (2026-09-30); arXiv 2605.22333 (40.55% unauthenticated, 7,973 servers);
  Censys June 2026 (12,520 exposed); PointGuard (36,500 scanned, two-thirds unsafe).
- Intruder (Sept 2026) $4k–$8k fixed AI pentest; Pentest Testing Corp from $9,500; Optimum Web €990;
  Ostorlab $499–$3,999.
- MCPize 20% platform fee / 80% developer share; x402 observed median ~$0.028/call (Coinbase, Apr 2026).
- Microsoft `agent-governance-toolkit` — free OSS policy engine, mcp-scan, kill switch.
