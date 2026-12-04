# CAIN-42 — 90-Day Action Checklist (dated)

*Companion to `docs/strategy/CAIN42-REVENUE-ATLAS.md` (Part L). Today = Wed 2026-10-07.
Owner: founder/operator. This is a plan, not a promise; check a box only when the evidence exists.*

**Rule for every task:** the "Evidence" column must point to an artifact (a file, a commit, a Stripe
record, a signed SOW, a sent email). A task with no artifact is not done.

---

## WEEK 0 — Setup (Wed 2026-10-07 → Sun 2026-10-11)

| Done | Task | Deliverable | Evidence |
|---|---|---|---|
| [ ] | Create the working folder for revenue ops | `docs/revenue/` | folder exists |
| [ ] | Stand up a payment path that works today | Stripe payment link for $2,500 Snapshot | live link URL |
| [ ] | Reserve a booking link for the 30-min walkthrough | Cal.com / Calendly link | live link |
| [ ] | Write the one-page Snapshot offer (use `OFFER_MCP_SECURITY_SNAPSHOT.md`) | PDF + web page | file + URL |
| [ ] | Draft the **50-lead warm list** (AI startups, MCP vendors, agent builders) | `docs/revenue/leads.csv` | file with 50 rows |
| [ ] | Draft the outreach email (3 sentences + offer + link) | `docs/revenue/outreach.md` | file |
| [ ] | Create a simple "revenue" tracker | `docs/revenue/pipeline.csv` | file |

---

## DAYS 1–14 (Mon 2026-10-12 → Sun 2026-10-25) — R0 + R1

**Goal: first paid Snapshot + distribution unlocked.**

| Done | Date | Task | Deliverable | Evidence |
|---|---|---|---|---|
| [ ] | Mon 10-12 | **Fix `pip install cain-trust` 404** and publish to PyPI | wheel live on PyPI | `pip install cain-trust` succeeds |
| [ ] | Mon 10-12 | Publish 3 free MCP servers / tools to a marketplace | listings live | listing URLs |
| [ ] | Mon 10-12 | Add x402 per-call pricing to 1 MCP server | paid endpoint | test call paid |
| [ ] | Tue 10-13 | Send outreach to all 50 warm leads | 50 emails sent | sent folder / CSV status |
| [ ] | Tue 10-13 | Post build-in-public #1 (what CAIN is, honestly) | post live | URL |
| [ ] | Wed 10-14 | Publish the $99 / $149 self-serve offers | checkout live | payment link |
| [ ] | Thu 10-15 | Follow up with every non-responder | 50 follow-ups | CSV status |
| [ ] | Fri 10-16 | **Book ≥3 discovery calls** | 3 calendar events | calendar |
| [ ] | Mon 10-19 | **File NSF SBIR Phase I project pitch** | submitted pitch | confirmation ID |
| [ ] | Tue 10-20 | Deliver first Snapshot (if sold) | report PDF | delivered artifact |
| [ ] | Wed 10-21 | Outreach wave #2 (another 50 leads) | 50 emails | CSV |
| [ ] | Thu 10-22 | Post build-in-public #2 (a real finding, anonymized) | post live | URL |
| [ ] | Fri 10-23 | Review pipeline; kill what didn't work | updated `pipeline.csv` | file |

**Exit criteria for Days 1–14:** ≥1 paid Snapshot ($1,500–$3,500) **or** ≥3 booked calls; PyPI live;
SBIR pitch filed.

---

## DAYS 15–60 (Mon 2026-10-26 → Fri 2026-12-04) — R1 → R2

**Goal: convert Snapshot → Sprint/retainer, and turn on recurring billing.**

### Block A — Software & billing (Oct 26 → Nov 8)

| Done | Date | Task | Deliverable | Evidence |
|---|---|---|---|---|
| [ ] | Mon 10-26 | **Fix pricing truth** (`PRICING_INTEGRITY` FAILED) | one source of truth | test asserting live == repo |
| [ ] | Tue 10-27 | Turn on Studio subscriptions end-to-end | live checkout | successful test charge |
| [ ] | Wed 10-28 | Turn on guarded-action metering end-to-end | live metering | one metered call billed |
| [ ] | Thu 10-29 | Productize **quarantine / kill-switch** as standalone | landing page + demo | page URL |
| [ ] | Fri 10-30 | Write quarantine quickstart + test | doc + passing test | test output |
| [ ] | Mon 11-02 | Stand up a CI security GitHub Action | action published | marketplace/GitHub URL |
| [ ] | Wed 11-04 | Ship one $49 / $99 self-serve conversion | first self-serve sale | Stripe record |
| [ ] | Fri 11-06 | Publish an MCP-security VS Code extension (freemium) | listing live | URL |

### Block B — First real revenue (Nov 9 → Nov 22)

| Done | Date | Task | Deliverable | Evidence |
|---|---|---|---|---|
| [ ] | Mon 11-09 | **Close 1 Guardrail Sprint ($10k–$25k)** | signed SOW | SOW + deposit |
| [ ] | Tue 11-10 | Draft the SIEM connector pilot offer ($5k) | offer doc | file |
| [ ] | Wed 11-11 | Sign **1 SIEM pilot** | signed pilot | payment/PO |
| [ ] | Thu 11-12 | Draft the memory-sanitization pilot | offer doc | file |
| [ ] | Mon 11-16 | Sign **1 memory-sanitization pilot** | signed pilot | payment |
| [ ] | Tue 11-17 | Launch **2 done-for-you AI agents** (Part H) | 2 live agents | customer + payment |
| [ ] | Wed 11-18 | First monthly retainer signed ($3k–$10k/mo) | contract | payment |
| [ ] | Thu 11-19 | Apply to **AFWERX SBIR** | submitted | confirmation ID |
| [ ] | Fri 11-20 | Apply to **1 AI-safety grant** | submitted | confirmation ID |

### Block C — Proof & product (Nov 23 → Dec 4)

| Done | Date | Task | Deliverable | Evidence |
|---|---|---|---|---|
| [ ] | Mon 11-23 | Get **1 verified external MCPGate install** | install report | customer sign-off |
| [ ] | Tue 11-24 | Publish a public evidence bundle | bundle on site | URL |
| [ ] | Wed 11-25 | Run a clean multi-region soak; publish result | soak report | report (pass **or** fail, honestly) |
| [ ] | Thu 11-26 | Package **MCPGate K8s appliance** Helm release | tagged release | Helm chart |
| [ ] | Mon 11-30 | Draft enterprise pilot offer ($50k) | SOW template | file |
| [ ] | Wed 12-02 | Publish 3 case studies (even small ones) | case-study pages | URLs |
| [ ] | Fri 12-04 | Review 60-day revenue; double down on what paid | updated plan | file |

**Exit criteria for Days 15–60:** recurring billing live; **≥$8k collected**; ≥1 enterprise conversation
started; SBIR + grant filed; PyPI + 1 external install evidenced.

---

## DAYS 61–90 (Mon 2026-12-07 → Sun 2027-01-04) — R2 → R3

**Goal: first enterprise pilot and a repeatable pipeline.**

| Done | Date | Task | Deliverable | Evidence |
|---|---|---|---|---|
| [ ] | Mon 12-07 | **Close 1 $50k enterprise pilot** (use cluster + evidence as proof) | signed pilot | payment |
| [ ] | Wed 12-09 | Stand up certification/verifier as a trust wedge | cert page | URL |
| [ ] | Mon 12-14 | Publish an independently reproducible verification guide | guide | URL + reproduction |
| [ ] | Wed 12-16 | Ship the MCPGate appliance to the pilot customer | deployed appliance | customer confirmation |
| [ ] | Fri 12-18 | Start a third-party security audit (scoping) | audit SOW | signed |
| [ ] | Mon 12-21 | Launch a paid certification/training module | course live | first sale |
| [ ] | Wed 12-23 | Apply to a second grant / cloud-credit program | submitted | confirmation |
| [ ] | Mon 12-28 | Build a 10-logo target list for Q1 2027 | `targets_q1.csv` | file |
| [ ] | Wed 12-30 | Publish Year-in-review (honest: what shipped, what didn't) | post | URL |
| [ ] | Mon 01-04 | Formalize Q1 2027 plan; set a revenue floor | plan | file |

**Exit criteria for Days 61–90:** ≥1 enterprise pilot signed; ≥3 recurring logos; ≥$25k cumulative
collected; a documented pipeline that doesn't depend on a single lead.

---

## Dated milestone summary

| Date | Milestone | Revenue target |
|---|---|---|
| 2026-10-25 | First Snapshot sold; PyPI live; SBIR filed | first $1.5k–$3.5k |
| 2026-11-08 | Billing + metering live; quarantine productized | recurring switched on |
| 2026-11-22 | Sprint + SIEM + memory pilot + retainer | +$15k–$40k |
| 2026-12-04 | MCPGate appliance + external install + grants filed | +$10k–$30k |
| 2027-01-04 | Enterprise pilot signed; 3 recurring logos | +$50k |

**Honest note:** if a milestone slips, update this file — do not backfill evidence. The value of this
document is that every box maps to a real artifact.

---

## Daily / weekly rhythm (run every week)

- **Mon:** send 10 new outreach emails; review `pipeline.csv`.
- **Tue–Thu:** deliver client work; ship one product improvement.
- **Fri:** publish build-in-public; update evidence; invoice anything outstanding.
- **Every day:** one outbound action toward the next rung on the money ladder.
