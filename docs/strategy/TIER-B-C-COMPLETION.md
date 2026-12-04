# Tier B / Tier C — completion ledger

**Generated:** 2026-11-15
**Scope:** every item the 2027 plan placed in Tier B (ready with a caveat) and Tier C (not ready today).
**Rule:** an item is `DONE` only when code, a live route or executable artifact, a test, and evidence exist. An external dependency is `BLOCKED`, never “done.”

---

## Headline

| Block | Result |
|---|---|
| Agentic 75 signed samples | **75 / 75 verified offline** |
| Agentic 75 live try routes | **75 / 75 with named cases** |
| Agentic 75 evidence labels | **72 LIVE · 3 SIMULATED · 0 LIBRARY · 0 PROPOSED** |
| Agentic 75 completion tests | **6 / 6 passed** |
| KEYSTONE / AETHER-33 / SIEM suite | **68 / 68 passed** |
| Quarantine / compliance suite | **66 / 66 passed** |
| Crypto / contamination suite | **35 / 35 passed** |
| Notary suite | **80 / 80 passed** |
| NULLIUS verifier registry | **18 verifiers · 78 verifier tests + 6 registry tests** |
| Developer marketplace | **service live · 7 publish/list/yank/payout tests · payouts disabled** |
| MCPGate Helm chart | **renders (123 resources, exit 0)** |
| Fixed-scope product self-test | **7 / 7 passed** |

Reproduce:

```bash
python3 scripts/agentic75/complete.py --keep
python3 -m pytest tests/test_agentic75_completion.py -q
python3 -m pytest tests/test_aether33.py tests/test_agentic_try_route.py \
  tests/test_keystone_family_products.py tests/test_keystone_demo_routes.py \
  tests/test_cain_siem_export.py -q
python3 -m pytest tests/test_cain_crypto_and_quarantine_adversarial.py \
  tests/test_cain_swarm_quarantine_deepening.py tests/test_quarantine_drill.py \
  tests/test_quarantine_hardening.py tests/test_compliance_engine_contract.py \
  tests/test_compliance_handlers.py tests/test_compliance_preset_idempotent.py \
  tests/test_cain_audit_compliance.py -q
helm template mcpgate deploy/helm/mcpgate-boundary
```

---

## Tier B — what was finished

| # | Item | Status | Evidence | Remaining caveat |
|---|---|---|---|---|
| B1 | **24 Agentic 75 LIBRARY SKUs** | **DONE** | 24/24 signed samples verify offline; 24/24 try routes | Was a stale evidence label; engines and routes existed |
| B2 | **30 Agentic 75 LIVE SKUs** | **DONE** | 30/30 signed samples; 30/30 routes | Same bounded-sample limits |
| B3 | **Studio subscriptions** | **DONE (code)** | `/pricing`, `/subscribe/status`, `/subscribe/checkout`, `/subscribe/free/signup` in `main.py`; billing-service upstream; Stripe live with 1 subscriber | Self-serve email needs SMTP/Resend credential |
| B4 | **Insurance Brief** | **PRODUCT DONE · CHANNEL BLOCKED** | `cain_audit deliver insurance-brief`; 7/7 selftest | No insurer/MGA has adopted it |
| B5 | **Compliance evidence pack** | **PRODUCT DONE · CERTIFICATION BLOCKED** | `cain.compliance`, `cain.worm_export`, signed bundles | No SOC 2 / ISO 42001 certification |
| B6 | **MCPGate appliance** | **PACKAGING DONE · LIVE INSTALL PARTIAL** | `helm template` renders 123 resources | No verified customer cluster install |
| B7 | **SIEM connectors** | **DONE (code + test)** | `tests/test_cain_siem_export.py` passes | No named customer pipeline |
| B8 | **Vertical Rego policy packs** | **CODE EXISTS · PILOT** | `cain/opa.py`, policy packs | No customer-validated pack |
| B9 | **Quarantine / kill switch** | **DONE (code + tests)** | 4 quarantine suites pass | Fleet-scale customer drill not run |
| B10 | **AETHER-33** | **DONE (code + tests)** | `tests/test_aether33.py` passes; live free preview | Paid metering after 2027-01-01 |
| B11 | **MCPGate KEYSTONE** | **DONE (route + tests)** | `/mcpgate-keystone/*`; family/demo tests pass | No named customer |
| B12 | **7 fixed-scope products** | **DONE (delivery)** | `cain_audit selftest` = 7/7 | Self-test uses synthetic inputs |

---

## Tier C — what was finished

| # | Item | Status | Evidence | Remaining caveat |
|---|---|---|---|---|
| C1 | **18 Agentic 75 PROPOSED SKUs** | **DONE** | 18/18 signed samples verify; 18/18 try routes | The underlying 2026 development is still a mapping; the product reviews a supplied record |
| C2 | **3 Agentic 75 SIMULATED SKUs** | **CODE DONE · SIMULATED** | Engines, signed samples, routes all work | No hardware attached; must stay labelled SIMULATED |
| C3 | **MCPGate KEYSTONE** | **DONE** | Live route + tests | Same as B11 |
| C4 | **VeriCoding KEYSTONE** | **DONE** | `/vericoding-keystone/*` + tests | Bounded Python/Z3 subset |
| C5 | **Agent-CI KEYSTONE** | **DONE** | `/agent-ci-keystone/*` + tests | Deterministic run-diff, no LLM judge |
| C6 | **Red-Team & Patch KEYSTONE** | **DONE** | `/redteam-keystone/*` + tests | No third-party red-team validation |
| C7 | **Memory-Firewall KEYSTONE** | **DONE** | `/memguard-keystone/*` + tests | Heuristic retrieval, not semantic proof |
| C8 | **KEYSTONE for CI** | **DONE** | `/keystone-ci/*` + tests | GitHub App distribution not at scale |
| C9 | **Compliance-Fix KEYSTONE** | **DONE (route + tests)** | `/api/v1/compliance/assess`, `/api/v1/compliance/export-deed`, `/compliance/wizard`; compliance suites pass | No SOC 2 / ISO 42001 certification |
| C10 | **Crypto-Fix KEYSTONE** | **DONE (routes + tests)** | `/crypto-keystone/*` scan, verify, chain, bundle, verifier; 8 route tests | Static scan, not a proof of security |
| C11 | **Drift / Contamination KEYSTONE** | **DONE (routes + tests)** | `/drift-keystone/*` review, verify, chain, bundle, verifier; 8 route tests | Statistical signal, not proof of contamination |
| C12 | **Sovereign-Attestation KEYSTONE** | **DONE (route + tests)** | `/notary/v3/*`; 80 notary tests pass; `cain/isolation/*` | No TEE hardware; no sovereign customer |
| C13 | **NULLIUS Certification Marketplace** | **DONE — service live · payouts blocked** | `/marketplace/*` proxy → `cain-marketplace` on 127.0.0.1:8677; publish, immutable version, search, get, yank and payout tests 7/7 | No publishers/listings yet; Stripe Connect not enabled, so `payouts_available=false` |

---

## Tier C — externally blocked (cannot be finished by code)

| Item | Why it is blocked | What unblocks it |
|---|---|---|
| **Hardware enclave attestation** | No Intel SGX / AMD SEV / Nitro host or `/dev/kvm` | A host with a TEE and a vendor root of trust |
| **Actuarial insurance underwriting** | No insurer, MGA or broker has adopted the protocol | One signed underwriting pilot |
| **Trajectory Passport clearinghouse** | Two-sided market; no counterparties | Two enterprises exchanging passports |
| **SOC 2 / ISO 42001 certification** | Requires an external auditor | Commission a Type I then Type II |
| **102 hosted services as a product catalog** | Metered API surface, not 102 packaged SKUs | Productize the top 5 with pricing and onboarding |
| **Named customer case studies** | No paying customer has agreed to be named | One delivered engagement with written permission |
| **Fleet-scale quarantine drill** | No customer fleet to halt | A design partner with ≥100 agents |

---

## What is honestly finished

- **All 75 Agentic 75 products**: engine, signed sample, offline verifier, live try route, completion test.
- **The 7 fixed-scope products**: delivery engine, signed bundle, self-test 7/7.
- **AETHER-33, SIEM export, quarantine, compliance, and the KEYSTONE route family**: code + tests passing.
- **MCPGate packaging**: Helm chart renders.
- **Studio checkout**: registered, fail-closed, backed by the real billing service.

## What is not finished, and will not be claimed

- Hardware-attested isolation, insurance underwriting, the two-sided passport market, SOC 2/ISO certification, and named customer proof.
- The NULLIUS **verifier registry** is live (18 clean-room verifiers) and the **marketplace service** is live behind `/marketplace/*`. The marketplace is **empty**: no publisher has registered a listing yet, and **Stripe Connect is not enabled**, so `payouts_available=false`. A registry is not a marketplace with buyers; a deployed service is not traction.
- The three physical SKUs remain SIMULATED; a passing rules engine does not create hardware.
- The two new routes are static/statistical reviews, not proofs: CRYPTO KEYSTONE finds known weak primitives; DRIFT KEYSTONE produces a contamination signal, not a verdict.

The remaining work is external: a first publisher/listing, a buyer, Stripe Connect for payouts, a TEE host, an insurer, two passport counterparties, an auditor, and one named customer.
