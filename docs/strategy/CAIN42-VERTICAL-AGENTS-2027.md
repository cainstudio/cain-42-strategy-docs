# CAIN-42 Vertical Agents: Competitive Research and 2027 Strategy

Prepared 2026-11-19 for FIRME AI CORPORATION. This is internal strategy built from public sources. All prices are proposals, not tested rates. Nothing here claims customers, revenue, partners or certifications.

## 0. Wording rule

The canonical line still applies: **"CAIN-42 is governed AGI infrastructure. It is not yet AGI; its intelligence results are early and bounded."** CAIN-42 is a VAGI *research platform*. It is not a shipped VAGI product. The products below are sold as **governed vertical agents**, and the label "Vertical AGI" is never used on them. That matters in a sales call, because the honest framing is exactly what separates us from the competition (section 2).

"Copy what other VAGI companies are doing" means: **compete on the same customer jobs and the same buyers.** It does not mean copying their names, page copy, UI, prompts, or anything that is not public. Every capability below is a commodity pattern (call answering, quoting intake, call scoring) offered by 15+ vendors.

## 1. Who actually calls itself "Vertical AGI"

After a deep search (extended web search across trade press, funding trackers and vendor pages):

| Company | Claim | Reality |
|---|---|---|
| **SUPERAGENT AI, Inc.** (San Francisco, founded 2025) | 3.0 (Aug 11 2026) is "a glimpse of what Vertical AGI for insurance could be" | The only company found using the phrase. A chat-driven agency operator. $200K pre-seed from Antler (Dec 2025). Says it has 500+ agencies (vendor figure). From $299/mo per agency. |
| TechMonk | Profile says "domain-specific vertical AGI" for customer engagement | Positioning only; no product evidence found |
| Poolside | "AGI for enterprise, starting with software" | A frontier coding lab, not a vertical |
| Harvey, Abridge, Basis, EliseAI, Avoca, EvenUp | No AGI claim found | These are the real vertical-AI leaders. They compete on the same jobs without the label |

**Conclusion:** SUPERAGENT is the only "VAGI" competitor by name. The real competition in every vertical is the vertical-AI leaders, who never claim AGI. They are better funded by two to four orders of magnitude. Harvey alone is reported at about $11B+.

## 2. SUPERAGENT teardown (from public pages)

**What it does** (getsuperagent.com/3-0, press releases):
- Six agents: Inbound (24/7 answering, lead capture, routing), Live Call (captures data from each call), Outbound (multi-channel campaigns), Retention, Training (scores calls 0-100 on 8 dimensions and turns objections into roleplay personas), and Quoting (cuts manual quoting steps).
- An owner chat that can "run the agency": ask about calls and campaigns, build a win-back campaign from one sentence, flag expiring policies, rank call lists.
- Custom skills, memory of preferences and playbooks, self sign-up, an instant forwarding number.
- **Governance: an approval card before any change to the book; campaigns wait for approval; "reading never needs approval."**
- Integrations it states: AgencyZoom, HawkSoft, RingCentral. No AMS360, Applied Epic or EZLynx found.
- No security or compliance claims on the page, and no SOC 2.
- Pricing: Starter $299/mo per agency, credit-metered usage, 14-day trial.

**Likely technology** (inferred, not confirmed): a frontier LLM with tool calling, a telephony voice stack (STT/TTS on RingCentral or Twilio), CRM/AMS connectors, and a human-in-the-loop approval queue.

**Weaknesses we can attack:**
1. **The approval card is the whole governance story.** A click is not proof. There is no signed record of who approved what, under which authority, or what actually changed, and no record that can be checked offline.
2. **No compliance evidence** for the NAIC AI Model Bulletin (adopted by about 24-25 states and DC; expects a written AI program, testing, documentation and third-party oversight) or for state call-recording, TCPA and do-not-call rules on outbound campaigns.
3. **E&O exposure.** An AI that quotes or tells a caller "you're covered" creates errors-and-omissions risk for the agency. Nobody gives the agency a defensible record.
4. **Thin integrations** (no Applied Epic, AMS360 or EZLynx), and very young (founded 2025, $200K raised).
5. The "Vertical AGI" claim is unproven and invites skepticism from buyers and regulators.

**Their strengths:** they already ship voice agents, onboarding is instant, the price is low, and they claim 500+ agencies. We have no voice stack, no AMS connectors and no agencies. Beating them on their own feature list is the wrong fight.

## 3. The wider insurance field

- **Agency voice/AI (15+ vendors):** Sonant, Smith.ai, Strada, CloudTalk, NextPhone, CallSphere, Ringg, Thoughtly, 11x, and others. Crowded and cheap.
- **AI brokerages and carriers:** Harper ($47M, AI-native commercial brokerage), Corgi (AI-native carrier, reported $1.3B-$5B valuation, figures conflict).
- **Carrier operations:** Sixfold ($30M, underwriting, Guidewire-backed), Federato ($100M Series D), Liberate (~$72M, agents for insurance operations).
- **Insuring AI agents themselves:** AIUC (AIUC-1 standard: 51 requirements, ~130 controls; control E015 asks for logs of tool calls, delegations and approvals; first policyholder ElevenLabs; $40M Series A), Klaimee ($5.5M seed, July 2026).

**The opening:** every one of these vendors now has to *prove* what its agents did, to carriers, regulators (NAIC), and insurers of AI (AIUC-1 E015). A signed, hash-chained, offline-verifiable action record is CAIN-42's real asset (KEYSTONE spine, MCPGate, `cain.worm_export`, `keystone/actuary.py`). Competing *with* SUPERAGENT is one move. Supplying proof to SUPERAGENT's 15 competitors and to the carriers behind them is a bigger one.

## 4. Recommended insurance plan

### Product: CAIN-42 Governed Agency Agent (working name)
"The insurance agent assistant that proves every action it took."

| Layer | What it does | Built from |
|---|---|---|
| Owner chat + skills | Same jobs as SUPERAGENT: book questions, renewals, win-back lists | E74 mission runtime + Agentic 75 engines |
| Authority | Each write action needs a scoped, single-use, signed ticket. Licensed-producer actions (bind, coverage advice) are reserved for humans | E68 grants/tickets, MCPGate |
| Proof | Every call, quote and approval becomes a signed, hash-chained record with an offline verifier | KEYSTONE spine, `wormevidence` |
| Compliance pack | NAIC AI-program evidence, AIUC-1 E015 log mapping, TCPA/DNC check on outbound lists | `cain.compliance`, `insurance-brief` |
| E&O file | Per-interaction exportable record for a claim defense | `black-box` product |

**Proposed pricing:** $349/mo per agency with proof included, $99/mo add-on for the compliance pack, $1,500 one-time NAIC AI-program evidence setup. The pitch is not "cheaper than SUPERAGENT." It is "SUPERAGENT asks for your click; we hand your E&O carrier a record."

### Three paths, ranked
1. **Fastest (weeks, no new code):** sell the evidence layer to the companies already selling agency AI and to MGAs/carriers. Offers: `insurance-brief`, `black-box`, `mcp-review`, and an "AIUC-1 E015 / NAIC evidence readiness" audit at $2,500-$5,000. This fits operator-playbook streams 1, 2 and 4.
2. **Medium (1-3 months):** a non-voice Governed Agency Agent over one AMS (HawkSoft or AgencyZoom first, because they have APIs and are where SUPERAGENT plays), with 3 design-partner agencies.
3. **Slowest:** full voice parity (inbound, outbound, training). Rent the voice stack (Twilio/Retell/Vapi-class) and add governance on top. Do not build telephony.

**Conflict to flag to the owner:** the operator pivot's kill list says "no new CAIN modules" and "never more than three streams." Path 1 respects it. Paths 2 and 3 need an explicit owner override.

## 5. Twelve vertical fields for governed agents (2027)

Scoring: **Fit** = how much the buyer needs signed proof of agent actions (CAIN's real asset); **Reg** = regulatory pressure; **Crowd** = incumbent strength.

| # | Field / niche | Agent job | Why proof sells | Incumbents | Fit | Reg | Crowd |
|---|---|---|---|---|---|---|---|
| 1 | **P&C insurance agencies** | Intake, renewals, quoting prep, call QA | E&O defense, NAIC bulletin, TCPA | SUPERAGENT, Sonant, Strada + 12 | High | High | High |
| 2 | **Carriers & MGAs: underwriting + claims** | Submission triage, claims FNOL, fraud flags | NAIC AI program, exams, third-party AI oversight | Sixfold, Federato, Liberate | Very high | Very high | Med |
| 3 | **AI-agent insurability evidence** | Produce the logs insurers of AI ask for | AIUC-1 E015, Klaimee underwriting | AIUC (sets the standard) | Very high | Med | Low |
| 4 | **Personal-injury & mass-tort law** | Intake, records review, demand drafts | Privilege, audit trails, sanction risk from bad citations | EvenUp (~$2B), Harvey | High | Med | High |
| 5 | **Healthcare revenue cycle / prior auth** | Prior-auth packets, denial appeals | CMS prior-auth rules, HIPAA access logs, payer audits | Abridge (adjacent), many RCM AIs | High | Very high | High |
| 6 | **Accounting close & audit prep** | Reconciliations, journal entries | SOX evidence, auditor sampling of agent work | Basis (~$1.15B) | Very high | High | Med |
| 7 | **RIAs & wealth compliance** | Client comms review, marketing-rule checks | SEC 17a-4 WORM records, Marketing Rule | Smaller regtech vendors | Very high | Very high | Low-Med |
| 8 | **Mortgage origination** | Document collection, condition clearing | TRID, ECOA/fair-lending, CFPB exams | LOS vendors adding AI | High | Very high | Med |
| 9 | **Collections & credit-union servicing** | Outbound contact, payment plans | FDCPA/Reg F contact limits; every call must be provable | Voice-AI vendors | High | Very high | Med |
| 10 | **Property management leasing** | Leasing inquiries, tours, renewals | Fair Housing Act consistency evidence | EliseAI (~$2-4B) | Med | High | High |
| 11 | **Freight brokerage** | Carrier vetting, load booking, payments | Double-brokering fraud, payment authorization | Many logistics-AI startups | Med-High | Low | Med |
| 12 | **Public-sector benefits & permits** | Case intake, eligibility pre-checks | Due process, appeal records, procurement audits | Big SIs | High | High | Low (slow sales) |

Field considered and rejected: **HVAC/home services** (Avoca, ~$1B). The money is real, but buyers do not pay for proof, so CAIN-42 has no edge there.

**Top 3 for 2027 by advantage-per-dollar:** #3 AI-agent insurability evidence, #2 carriers/MGAs, #7 RIA compliance. In all three the buyer is *required* to keep records, and nobody owns "signed, offline-verifiable agent records." #1 (agencies) is the most visible fight but the most crowded.

## 6. 2027 market context (sourced, with caveats)

- Vertical AI spend was about **$10.1B in 2026, up 2.9x** from $3.5B (Menlo Ventures, *2026 State of Enterprise AI*). Healthcare and legal lead.
- Bessemer (secondary sources): LLM-native vertical companies are growing ~400% YoY at ~65% gross margin.
- AI-agent market estimates for 2026 run $10.9B-$12.1B, with about $50B forecast for 2030 (estimates vary widely).
- An investor quoted by GeekWire expects vertical AI to mint 300+ unicorns this decade.
- Regulation is the tailwind. About 24-25 states have adopted the NAIC AI bulletin, and Colorado's AI Act was delayed to June 30 2026 and is in litigation. Federal preemption pressure is rising, so do not sell on regulatory urgency alone (operator-playbook rule). Sell "your buyer or carrier is asking for evidence."

## 7. 90-day sequence (respecting the three-stream limit)

1. **Weeks 1-4:** package the "Agent Evidence Readiness" audit (NAIC + AIUC-1 E015 mapping) from existing `insurance-brief` / `black-box` / `mcp-review`. Run 50 outreach messages a week to agency-AI vendors, MGAs and AI startups that are seeking AIUC-1.
2. **Weeks 4-8:** recruit 3 design-partner agencies for the Governed Agency Agent over HawkSoft/AgencyZoom. Build only after a signed LOI (requires owner override of the kill list).
3. **Weeks 8-12:** take the strongest of fields 2, 3 and 7 to a second paid pilot. Publish one public proof artifact per delivery.

## 8. Honesty invariants

- No "Vertical AGI" or "VAGI" claims on product pages. CAIN-42 is not yet AGI.
- Revenue and customers stay founder-attested and small. No insurer, MGA, AIUC or SUPERAGENT relationship exists.
- No SOC 2, third-party audit or AIUC-1 certification. Say "maps to," never "certified."
- Market figures are secondary sources and several conflict. Verify before quoting externally.
- FIRME AI CORPORATION is a three-person team.

## Sources

- SUPERAGENT 3.0 page: https://getsuperagent.com/3-0
- Business Wire launch (Aug 11 2026): https://www.businesswire.com/news/home/20260811522053/en/
- PR Newswire 3.0: https://www.prnewswire.com/news-releases/the-software-era-is-over-for-insurance-agencies-superagent-ai-launches-3-0--an-ai-business-partner-that-does-the-work-itself-302847735.html
- Beinsure: https://beinsure.com/news/superagent-3-0-brings-vertical-ai-to-insurance-agencies/
- Preqin profile: https://www.preqin.com/data/profile/asset/superagent-ai/791849
- Capterra listing: https://www.capterra.co.uk/software/1214138/SUPERAGENT
- Fintech Global (2.0/autonomous): https://fintech.global/2026/01/28/superagent-ai-unveils-fully-autonomous-insurance-solution/
- Agency voice-AI roundups: https://ainora.lt/blog/ai-voice-agent-insurance-agencies-2026 , https://www.11x.ai/guides/ai-voice-agents-insurance-agencies
- InsurTech funding: https://fintech.global/2026/01/30/insurtech-funding-reaches-420m-in-january-as-us-firms-secure-mega-deals/ , https://newmarketpitch.com/blogs/news/ai-in-insurance-list-deals
- AIUC-1: https://drata.com/blog/introducing-aiuc-1 , https://mindgard.ai/blog/aiuc-1-explained
- Klaimee: https://fintech.global/2026/07/22/klaimee-lands-5-5m-to-insure-autonomous-ai-agents/
- NAIC bulletin: https://www.quarles.com/newsroom/publications/nearly-half-of-states-have-now-adopted-naic-model-bulletin-on-insurers-use-of-ai , https://content.naic.org/insurance-topics/artificial-intelligence
- Menlo Ventures: https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/
- Vertical AI valuations: https://newmarketpitch.com/blogs/news/vertical-ai-top-startups-valuation , https://www.prezenceai.com/en/business/vertical-ai-is-eating-horizontal-saas-harvey-abridge-avoca-and-the-model-that-is-winning.html
- GeekWire vertical agents: https://www.geekwire.com/2026/the-rise-of-vertical-ai-agents-and-the-startups-racing-to-build-them/
