# CAIN-42 Revenue Paths (canonical)

*Created 2026-10-07. Internal analysis, not a guarantee. Status labels are honest: several AGENTS.md
"channels" are prototypes or plans, and the 2026-10-07 prior-art search found the strongest IP claims
heavily anticipated (`docs/ip/PRIOR_ART_SEARCH_2026-10-07.md`). Ranked by how fast each can pay a solo,
pre-revenue, pre-incorporation founder.*

> **See also:** `docs/strategy/CAIN42-REVENUE-ATLAS.md` — the full 475-way opportunity catalog
> (dollars/day → millions/day), grouped by speed tier, including a non-security AI-agent expansion section,
> the 2026 market price library, channel/payment mechanics, and the honesty invariants.

## Tier 1 — Cash in weeks (services; highest probability)

| # | Way | What is sold | Price | Status |
|---|---|---|---|---|
| 1 | AI agent / MCP security audits | Fixed-price review of a customer's agent/MCP deployment | $5k–$25k | `mcp-security-scanner`, `cain/mcp_proxy.py`, adversarial engine exist; needs productizing into a report |
| 2 | Agent red-teaming engagements | Adversarial testing of an agent stack | $10k–$50k | `cain_adversarial_suite.py`, 120-vector red-team library |
| 3 | Fractional AI-security architect | Retainer | $3k–$10k/mo | Track record + codebase as proof |
| 4 | Contract engineering | Build guardrails/governance for a client | $100–$200/hr | Immediate; trades time for money |
| 5 | Sovereign / air-gapped AI advisory | Architecture + implementation SOW | $10k–$100k | Air-gap / local-KMS / PQC story |

**Lead with these.** They convert existing code into revenue with no billing, SMTP, or patent dependency.

## Tier 2 — Productized software (SaaS; needs plumbing)

| # | Way | Price | Status |
|---|---|---|---|
| 6 | CAIN Studio cloud (`@cain.guard`, `/sandbox`) | $19.75–$49.75/mo | Real; blocked on SMTP + PyPI + billing |
| 7 | Guarded-action metering | $0.0005–$0.002/action | Real plumbing; needs one integrating customer |
| 8 | Governed memory / vector sanitization API | $0.0002/inspection | Real (`platform-gateway/cain_memory_api.py`) |
| 9 | Compliance / WORM evidence export | Per pack | Real (`cain/compliance.py`, `cain/worm_export.py`) |
| 10 | SIEM connectors (CEF/LEEF/Sentinel) | $12k–$25k/yr | Real formatting (`cain/telemetry.py`); needs push integrations |
| 11 | Vertical Rego policy packs (FIN/HEALTH/FED) | $10k–$30k/yr | Real (`cain/opa.py`) |
| 12 | Swarm quarantine / kill-switch API | $15k–$75k/yr | Real, tested, wired (SQLite WAL) — strongest productized asset |

## Tier 3 — Enterprise / appliance (large ACV; needs a pilot)

| # | Way | Price | Status |
|---|---|---|---|
| 13 | MCPGate Sovereign K8s appliance | $50k–$450k/yr | Real proxy + `deploy/helm/mcpgate-boundary`; no verified install |
| 14 | On-prem / air-gapped license | $100k+ | Needs a pilot customer |
| 15 | Trajectory Passport clearinghouse (B2B settlement) | $0.005–$0.02/tx | Library only; two-sided market |

## Tier 4 — IP / licensing

| # | Way | Status |
|---|---|---|
| 16 | Patent licensing | **Weak** — heavy prior art (APS, ChainCaps, CQA); low probability |
| 17 | Source / trade-secret license | Possible: license the private codebase + support |
| 18 | Defensive publication / standards | No direct money; reputation |
| 19 | Sell the codebase outright | ~$200k–$260k to the right buyer (E42 "Valuation A") |

## Tier 5 — Non-dilutive funding (no equity; best six-figure shot)

| # | Way | Amount | Fit |
|---|---|---|---|
| 20 | NSF SBIR/STTR Phase I | ~$50k–$275k | AI safety/security; solo-founder friendly |
| 21 | DoD / DARPA / AFWERX SBIR | ~$50k–$1.7M | Sovereign defense, air-gapped, PQC angle |
| 22 | AI safety/security grants & fellowships | $10k–$100k | Several target this topic |
| 23 | Competitions / prizes | Varies | Hackathons, security challenges |

## Tier 6 — Ecosystem / indirect (slow, compounding)

| # | Way | Notes |
|---|---|---|
| 24 | Open-core: open-source the commodity layer, sell hosted control plane + support | HashiCorp/Vault model |
| 25 | Marketplace revenue share (policy packs, threat intel) | Needs installed base |
| 26 | Run a bug-bounty platform (`mcp-bounty-service`) | Sell to MCP server vendors |
| 27 | Training / certification / courses in agent security | Sellable now |
| 28 | Content / newsletter / community (sponsorships) | Builds funnel |
| 29 | Affiliate / referral for adjacent tools | Small |
| 30 | Consulting-to-product pipeline | Use Tier-1 clients to find what to build |

## Tier 7 — Company-level (not cash now; needs traction)

| # | Way | Needs |
|---|---|---|
| 31 | Pre-seed / seed investment | 3+ paying pilots |
| 32 | Acquisition by a security vendor | Customers or a compelling asset |
| 33 | Revenue-based financing | Revenue |
| 34 | Strategic partnership (MCP vendors, LangGraph, etc.) | Integration + a pilot |

## Recommended order

1. **Tier 1 + Tier 5** — sell one audit ($5k–$25k) and file one SBIR application. No patent, customer
   base, or incorporation required.
2. **Productize one Tier-2 item** a consulting client asks for (guardrail proxy or quarantine kill-switch).
3. **File PP-03** (cheap optionality) but do not treat patents as the revenue strategy.
4. **Only then** incorporate and pursue the Tier-3 enterprise appliance.

## Honesty invariants (do not override)

- No customers, no revenue, no patents today; internal estimates only.
- Several channels are prototypes/plans or simulations (see `CAIN42_PUBLIC_CLAIM_MATRIX.md`).
- Do not publish a revenue figure or a valuation that the evidence does not support.
