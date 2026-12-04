# CAIN-42 AS AN OPERATOR PLAYBOOK
## Ten Revenue Streams — Use The Technology Daily, Stop Trying To Sell It

**Status:** ACTIVE OPERATING DOCUMENT (owner directive, 2026-10-31)
**Owner:** FIRME AI CORPORATION — Vincent Noriega (founder), Lena Noriega, Monica Diaz
**Supersedes:** the "sell the platform first" posture.

---

## 0. THE DOCTRINE

> **CAIN-42 is not the product. CAIN-42 is the factory.**
> We sell what comes out of the factory: audits, evidence, fixes, reports, and licensed engines.

Three rules that override everything else in this document:

1. **Revenue requires a paying counterparty.** Running CAIN-42 on nothing generates $0. Using it means pointing it at a customer's problem.
2. **Building is not using.** Writing engine #2,186 and calling it "dogfooding" is the failure mode that produced 2,185 modules and no meaningful revenue. Every week must produce an artifact someone paid for.
3. **Three streams at a time, maximum.** Ten streams run simultaneously produces zero streams. The sequencing in §4 is mandatory.

**Honest starting position (do not inflate in any external material):**
- Customers/revenue: founder-attested, small (single-digit customers, double-digit dollars). Not ARR.
- No patents filed. No third-party audit completed. No SOC 2.
- Several engines are prototypes; several paths are simulated. The engines themselves report this; so do we.
- The team is three people. Never describe this as a one-person effort.

---

## 1. THE TEN STREAMS

| # | Stream | Real engine(s) | Price | First $ | Mechanism |
|---|---|---|---|---|---|
| 1 | **Fabrication Audit** | `cainwitness/engine.py` | $1,500–$6,000 | 1–3 wks | Fixed-fee service |
| 2 | **AI Agent / MCP Security Review** | `mcp-security-scanner`, `a2a-guard`, `action-firewall`, `taloscode-security` | $2,500–$7,500 | 2–4 wks | Fixed-fee service |
| 3 | **Trust Desk retainer** | `caindrift`, `sentinel`, `observability` + signed bundles | $1,500–$4,000/mo | 4–8 wks | Recurring managed |
| 4 | **Signed Evidence / Compliance Pack** | `keystone/bundle.py`, `compliance-engine`, `caingovern` | $2,000–$10,000/pack | 3–6 wks | Productized artifact |
| 5 | **Fix + Prove** | `keystone/` full loop (detect → act → prove → sign) | $500–$2,500/fix | 1–2 wks | Transactional upsell |
| 6 | **Metered API: PII + memory sanitization** | `pii-redactor`, `memory-integrity` | $0.0002–$0.002/call | 6–10 wks | Usage-based API |
| 7 | **Self-serve scanner SaaS** | `mcp-security-scanner` + `cainwitness` + `billing-service` | $49–$299/mo | 8–12 wks | Low-touch product |
| 8 | **White-label / OEM licensing** | Streams 1–5 engines, rebadged | $1k–$5k/mo or rev-share | 8–16 wks | B2B2B |
| 9 | **Bounty hunting + paid disclosure** | `mcp-bounty-service`, `talos-redteam`, `adversarial_engine` | $500–$10k/finding | days | Marketplace |
| 10 | **Benchmark report + certification mark** | `cainbench`, `contamination-scanner`, `guardian-scorecard`, `trajectorygate` | $299–$999/report; $2k–$10k/yr badge | 12–24 wks | Research + certification |

Each stream uses a **different economic mechanism**. They are not ten names for consulting.

---

## 2. OFFER SHEETS (copy these)

### Offer 1 — FABRICATION AUDIT · $1,500 / $3,500 / $6,000
**Who it's for:** anyone who shipped a production system built with an AI coding agent.
**What they get:**
- Every module graded `REAL` / `PARTIAL` / `STUB` / `UNKNOWN` by `cainwitness`.
- A ranked list of fabricated, stubbed, or non-computing code paths, ordered by blast radius.
- Route→engine cross-check (catches routes calling methods that don't exist — the bug class found in 11 products).
- A signed, hash-chained evidence bundle with a standalone verifier that imports no CAIN code.
- 45-minute walkthrough.

**Turnaround:** 48 hours. **Effort:** 4–8 hours.
**Tiers:** $1,500 (<50k LOC) · $3,500 (mid) · $6,000 (diligence-grade, M&A/VC).
**Honest limitation (state it in the proposal):** pattern-based static analysis. `REAL` means no checks fired — not proof that every result is computed. Never oversell this.

### Offer 2 — AI AGENT / MCP SECURITY REVIEW · $2,500 / $5,000 / $7,500
**Who it's for:** teams running MCP servers, agent tool-calls, or autonomous workflows in production.
**What they get:**
- Tool-schema scan: prompt injection in descriptions, secret prefixes, unconstrained `command`/`exec`/`sql` parameters, tool-poisoning signals.
- Agent-to-agent authority boundary check (`a2a-guard`).
- Action-firewall gap analysis (`action-firewall`).
- Signed evidence bundle + prioritized remediation list + 60-minute walkthrough.
**Remediation** sold separately via Stream 5.
**Effort:** 1–3 days.

### Offer 3 — TRUST DESK · $1,500–$4,000/month
Monthly re-scan · drift report · signed bundle · advisory access (email/Slack, 48h response).
Sold **after** 2–3 completed audits. Target: 4 clients = $6k–$16k/mo base load.

### Offer 4 — SIGNED EVIDENCE / COMPLIANCE PACK · $2,000–$10,000
For companies whose **buyers or auditors are asking for AI governance evidence**.
Do **not** sell urgency on the EU AI Act high-risk deadline — it slipped to December 2027.
Sell the real pain: "your customer's security team is asking, and you have nothing to send."

### Offer 5 — FIX + PROVE · $500–$2,500 per fix
Detector finds it → AI fixes it → sandbox proves old code fails and new code passes → Ed25519-signed record.
Attach to **every** audit at close: "found 6, fixed 4, proved 4 — $X."

**The customer writes the acceptance test.** Ask for one test that should fail today and pass when the finding is
closed. That test is the independent author; without it the run is a proposal, not a proof.

```bash
# The customer supplies the test; KEYSTONE supplies the fix.
python3 -m keystone.run customer path/to/module.py \
  --fixed /tmp/fixed.py \
  --acceptance-test /tmp/customer_acceptance_test.py \
  --customer "Acme" --ledger /app/data/keystone/ledger.jsonl
```

The signed record carries `reference_test_author=customer:Acme`, `reference_test_author_lab=customer` and the
verdict. A same-lab author or an unresolved author fails closed. When `CAIN_API_KEY` is configured the verified
record is also co-signed on the CAIN-42 quorum; a failed anchor is reported and the proof still stands.

Honest scope: this proves the specific finding against the customer's specific test. It is not a claim that the
rest of the system is safe, and it is not a third-party audit.

---

## 3. THE 50-HOUR WEEK

**Rule: outreach happens before delivery, every day. Invert this and the week earns $0.**

| Time | Block |
|---|---|
| 07:00–07:20 | **Scoreboard** — messages sent, replies, $ pipeline |
| 07:20–09:20 | **Deep work #1** — highest-value task only |
| 09:20–09:40 | Break |
| 09:40–11:40 | **OUTREACH — protected, never moved** — 20 personalized + 10 follow-ups |
| 11:40–12:40 | Lunch + one real incident report or competitor pricing page |
| 12:40–14:40 | Calls / demos / discovery |
| 14:40–17:40 | **Delivery** — client work only. No new CAIN features. |
| 17:40–18:20 | Invoicing, CRM, follow-ups |
| 18:20–19:00 | **Dogfood** — run our own engines on today's work. One improvement. Hard timebox. |

**Weekly:** Mon pipeline · Tue delivery · Wed delivery + publish one signed proof artifact · Thu delivery + calls · Fri delivery + invoicing + review.

**Phase allocation:**

| Weeks | Selling | Delivering | Building |
|---|---|---|---|
| 1–4 | 60% | 25% | 15% (offer assets only) |
| 5–8 | 40% | 50% | 10% |
| 9–12 | 25% | 65% | 10% |

---

## 4. SEQUENCING GATES (mandatory)

**Months 1–3 — Streams 1, 2, 9.**
- 1 and 2 share one sales motion and ~90% of the work.
- 9 (bounties) is the only stream that can pay this week and it generates proof for 1 and 2.
- Split: 20 selling / 20 delivering / 8 bounty / 2 dogfood.

**Months 4–6 — add 3 and 5.**
Gate to proceed: 3 completed, paid, referenced audits.
Retainers only after references exist. Bounties drop to 4 hrs/week.

**Months 7–12 — add 4, 8, 7.**
Gate: two named case studies before any OEM conversation.
SaaS only if inbound demand proves itself organically.

**Month 12+ — 6 and 10.**
Both are distribution plays. They fail without the audience streams 1–5 build.

---

## 5. OUTREACH

**Volume target:** 100 messages/week. 400/month.
**Signal-based outreach replies at 5–18%. Generic replies at 1–2%.**

Template:

> Subject: found 3 fabricated code paths in [product]
>
> Hi [name] — I ran a static fabrication check on [specific thing they shipped]. [One specific, concrete finding.]
>
> We do signed, independently re-verifiable code audits for AI-built systems — you get a ZIP whose verifier runs offline, so you don't have to take our word for it.
>
> Want the full list for [product]? $1,500, 48 hours. Happy to show you the verifier first.

**Target lists (build 50, refresh weekly):** AI SaaS founders · agencies shipping AI apps · MCP server authors · M&A/VC technical-diligence firms · security leads at agent-deploying companies.

**Highest-leverage channel:** agencies. One agency relationship = many end clients, and they resell.

---

## 6. SCOREBOARD (reviewed every Friday)

| Metric | Weekly floor |
|---|---|
| Personalized messages sent | 100 |
| Replies | 5 |
| Calls booked | 2 |
| Proposals sent | 2 |
| Paid artifacts delivered | 1 |
| Public proof artifacts published | 1 |

**If "paid artifacts delivered" is 0 for two consecutive weeks, the plan is broken — change the offer, not the effort.**

---

## 7. KILL LIST

1. **No new CAIN modules.** The marginal engine is worth $0 until a customer asks for it.
2. **No enterprise platform sales.** An unknown vendor does not win a trust-fabric procurement.
3. **No compliance-led urgency.** The high-risk deadline moved to Dec 2027.
4. **No concealment of heuristics.** Our engines say a clean scan isn't a formal guarantee; say so too. It is the credibility.
5. **No inflated claims** about customers, revenue, patents, audits, or certifications. One check ends the business.
6. **No "we're building the future" posts.** Ship proof, not vision.

---

## 8. YEAR-ONE EXPECTATION (honest)

| Group | Contribution |
|---|---|
| 1, 2, 5 (services) | $120k–$220k |
| 3 (retainers) | $30k–$80k |
| 9 (bounties) | $5k–$40k |
| 4, 8 | $0–$60k |
| 6, 7, 10 | $0–$15k year one |

Solo-practice ceiling is roughly $15k–$25k/month on labour alone. Exceeding that requires Streams 3, 8, and 10 — i.e. other people's distribution. That is the bridge from "high-earning job" to "business," and it is earned, not declared.

---

## 9. WEEKLY RITUAL

Every Friday, append one line to the log below:

```
YYYY-MM-DD | msgs: N | replies: N | calls: N | proposals: N | paid artifacts: N | $ invoiced: N | $ collected: N
```

No line, no credit for the week.
