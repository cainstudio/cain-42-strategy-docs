# KEYSTONE-FAMILY — The Proof-Moat Products

**Status:** Strategic plan + product roster. Not a valuation, not a forecast, not a revenue claim.
**Written:** 2026-10-15. **Source:** forensic study of `/root/cain-studio-platform`.
**Honesty invariants (never override):** no customers beyond the founder-attested 2 ($97); no patents; no
legal entity; several engines are prototypes or have simulated paths — check the signed claims registry and the
homepage production gates for what is evidenced. Never publish a figure or a claim the evidence does not support.
**Architecture rule:** these are **product-level moats (proof moats)**, not new CAIN architecture moats. Every
one of them rides on the existing 7-moat runtime. Do NOT rename, reorder, remove, or invent CAIN moats.

---

## 1. What KEYSTONE is

KEYSTONE is the newest product on CAIN Studio and the reference implementation of the family. It is a 5-stage
loop where every stage is a real, tested component:

| Stage | Component | File |
|---|---|---|
| DETECT | FALSEWORK (CAINWitness): deterministic AST/regex fabrication + route→engine cross-check, grades `REAL / PARTIAL / STUB / UNKNOWN` | `cainwitness/engine.py`, `checks_extra.py` |
| ACT | Claude Opus 5.5, structured JSON output, code passed as *data not instructions* | `keystone/engine.py` |
| PROVE | `bubblewrap` sandbox: no network, read-only system, 256 MB, 20 s; runs Claude's test **and** an independent reference test on the original **and** the fixed file | `keystone/sandbox.py` |
| SIGN | canonical JSON → SHA-256 → Ed25519; chained to the previous record; `VERIFIED_FIX` only when every check holds, else `NOT_VERIFIED` | `keystone/engine.py` |
| EXPORT | auditor ZIP: signed record + predecessor + pinned key + standalone verifier (imports no CAIN code) | `keystone/bundle.py` |

Live surface: homepage section `#keystone` (`platform-gateway/frontend/index.html`) + `keystone-demo.js` +
`platform-gateway/routers/keystone_demo.py` (routes under `/keystone/*`).

## 2. Why the moat is real (the insight)

**The AI is a commodity; the closing loop is the moat.** Every competitor (Copilot, Cursor, Devin, Codex,
Gemini) hands you a diff and says "trust me." KEYSTONE hands you a mechanically re-checkable artifact that
proves (a) a deterministic detector that is *not the model* says the defect existed, (b) an independent test the
model did not write fails on the old code and passes on the new code, and (c) the whole record is hash-chained
and Ed25519-signed against a pinned key the customer re-verifies offline. The scarce asset in 2026 is proof.

## 3. The reusable formula

```
DETECTOR (deterministic verdict) → ACTOR (frontier AI) → PROVER (independent, sandboxed)
    → EVIDENCE (signed, hash-chained, offline-verifiable)
```

Two flavors:
- **"Fix" moat** (like KEYSTONE): detect a defect → AI fixes it → prove the fix.
- **"Grade/Certify" moat**: deterministic engine grades an artifact → AI remediates → independent verifier
  re-grades → signed certificate.

Any deterministic verdict engine in the repo becomes a new KEYSTONE-class product when you bolt on a frontier
actor + an independent prover + the signed evidence spine.

## 4. Moat-grade assets already in the codebase (raw material)

- **Formal / verification engines (strongest):** `vericoding-gate/` (Z3 equivalence + pre⇒post),
  `cain/cain_z3_verifygate.py` (UNSAT=proof), `derivation-copilot/` (SymPy re-derivation),
  `cain/cain_proof_carrying_code.py`, `actionproof/` (Z3 plan gate, fail-closed), `talos-verify/` (bitvector
  equivalence + symbolic exec), the **18 `cain-*-verify` clean-room verifiers** (zero CAIN imports, exit-0 only
  on true), `cain/substrate/*` (trust state, trust graph / blast radius, predictive trust, adversarial engine,
  sentinel, health score, impact).
- **Detector / grader engines:** `cainwitness/`, `mcp-security-scanner/`, `taloscrypt-audit/` (CWE crypto
  misuse), `taloscode-security/`, `pii-redactor/`, `content-provenance/`, `bias-detector/`,
  `hallucination-firewall/`, `context-health/`, `memory-integrity/`, `guardian-scorecard/`,
  `talosdata-quality/`, `talosdev-archdiff/`.
- **Eval / testops (SCENIC):** `cainbench/`, `trajectorygate/`, `multi-agent-failure-tracer/`,
  `contamination-scanner/`.
- **Runtime / enforcement (SALLYPORT):** `cain/talos/` 18-step verify kernel, `cain/mcp_proxy.py`,
  `cain/jit_capability.py`, `platform-gateway/cain_pbft_engine_33.py`, `cain/argus/`, `cain/isolation/`.

## 5. Integrations to wire in (beyond Claude Code)

- **Frontier models as interchangeable actors AND cross-lab reviewers.** The strongest configuration is
  implementer and reviewer on models from *different* labs, because a model reviewing its own output repeats
  its own blind spots. Candidates (2026): Claude Opus 5.5 / Fable 5.1, OpenAI GPT-6 Astra / Sol (Codex),
  Gemini 3 Pro (Antigravity), Grok 4.6, Cursor Composer, Cognition SWE-2, opencode (MIT, model-agnostic),
  DeepSeek V4.1 Flash, Kimi K3, GLM-5.3; local via Ollama/vLLM (the `talos-*` services already use Ollama).
  Disagreement between actor and reviewer → `NOT_VERIFIED` (fail-closed).
- **Agent runtimes/protocols to govern (targets, not actors):** LangGraph, AutoGen, CrewAI, **MCP**, **A2A**,
  OpenAI Agents SDK, Claude Agent SDK.
- **MCP ecosystem:** every MCP server (Pinecone/Weaviate/Qdrant/pgvector, Slack, GitHub, Snowflake,
  Salesforce, Stripe) is a "consequential action" CAIN exists to govern.
- **Evidence/supply-chain standards to interoperate with:** Sigstore/cosign, in-toto/SLSA, Rekor, TUF,
  SPIFFE/SPIRE, OPA, Vault/KMS/HSM.
- **Systems of record (high-ACV governed actions):** GitHub/GitLab, Jira/Linear, Slack/Teams, Salesforce,
  Workday, SAP, Stripe, Snowflake/Databricks/BigQuery (incl. Cortex AI Gateway), Splunk/Sentinel/QRadar.

## 6. The product roster (ranked by moat × reuse × speed-to-cash)

| # | Product | DETECT (existing) | PROOF (the moat) | Buyer |
|---|---|---|---|---|
| 1 | **MCPGate KEYSTONE** | `mcp-security-scanner` | clean re-scan of the hardened MCP tool definition + signed record | MCP server vendors |
| 2 | **VeriCoding KEYSTONE** | `vericoding-gate` / Z3 | **Z3 UNSAT = proof for all inputs**, not "tests pass" | finance/crypto/defense |
| 3 | **Agent-CI KEYSTONE (SCENIC)** | `cainbench` + `trajectorygate` | deterministic before/after run-diff, no LLM judge | agent teams |
| 4 | **Red-Team & Patch KEYSTONE** | `adversarial_engine` / `cain_injection_detector` | attack replayed to prove closure + regression check | security teams |
| 5 | **Memory-Firewall KEYSTONE** | `memory-integrity` / `cain_memvault` | membership-inference + backdoor probe prove poison removed | RAG/memory vendors |
| 6 | **Compliance-Fix KEYSTONE** | `cain.compliance` / `legal-auditor` / `cain_iso42001_notary` | independent re-grade → WORM-signed pack | regulated enterprise |
| 7 | **Crypto-Fix KEYSTONE** | `taloscrypt-audit` | clean re-scan + known-answer vectors in sandbox | anyone shipping crypto |
| 8 | **Drift/Contamination KEYSTONE** | `contamination-scanner` | re-run control sets prove contamination removed | eval/MLOps |
| 9 | **Sovereign-Attestation KEYSTONE** | `cain/isolation/*` | remote attestation verified vs pinned vendor roots | defense/sovereign |
| 10 | **KEYSTONE for CI** (distribution moat) | any detector | signed PR evidence — GitHub App + MCP server | developers |
| 11 | **NULLIUS Certification Marketplace** | the 18 verifiers + `cain-marketplace` | the free standard that makes signed proofs credible | licensing |

**Structural multipliers:** (a) **KEYSTONE Runtime** — one detector registry + actor registry + prover +
single shared evidence spine; every product above is a configuration, not a new codebase. (b) **Keystone over
MCP** — expose detect/fix/prove/verify over MCP so any agent can call CAIN in-flow (the viral channel).

## 7. Market signal (why demand exists)

- 83% of businesses plan agentic AI; only 24% have safety controls (Cisco AI Readiness Index).
- 88% of orgs reported a confirmed/suspected AI-agent incident in the past year (Gravitee 2026); 92.7% in
  healthcare.
- Public MCP servers with no auth/encryption: 492 → 1,467 (Trend Micro).
- AI-security market tracking ~$7.44B by 2030.
- Competitor eval/agent tooling ships non-deterministic LLM judges; SCENIC's "no LLM judge" is differentiated.

## 8. Honest sequencing (the failure mode to avoid)

The repo's own `4charms/execution-playbook.md` names the failure mode: **breadth before revenue (2,185
modules, 30 products, $97 revenue).** Rules:

1. **Ship 1–2 at a time**, each with a live homepage demo wired to a real engine route, then a paying customer.
2. Extend the existing 7 moats; never invent an architecture moat.
3. Every public claim is signed, versioned, and independently verifiable. Never ship a UI-only representation.
4. Distribution (MCP server + GitHub App, #10) is worth more than three more microservices nobody can reach.

## 9. Build log (homepage demos, one at a time)

Each entry: product, detector engine, route, homepage section id, status. Multiple sessions build this family at
once — claims live in `KEYSTONE_FAMILY_COORDINATION.md`.

- **2026-10-15 — #1 MCPGate KEYSTONE.** Detector: `mcp-security-scanner/engine.py`. Engine module:
  `keystone/mcp.py` (+ CLI `keystone/mcp_run.py`). Route: `platform-gateway/routers/mcpgate_keystone_demo.py`
  (`/mcpgate-keystone/*`). Homepage: section `#mcpgate-keystone` + `mcpgate-keystone-demo.js`. Scan is live and
  free (deterministic); Claude hardening is behind the shared KEYSTONE live flag and a daily cap, fail-closed.
- **2026-10-15 — #2 VeriCoding KEYSTONE.** Detector + prover: `vericoding-gate/expr_compiler.py` (real Z3 SMT).
  Engine module: `keystone/vericoding.py` (+ CLI `keystone/vericoding_run.py`, which runs in KEYSTONE's venv and
  does NOT import z3; the gateway process has z3 and runs the detection and the proof). Route:
  `platform-gateway/routers/vericoding_keystone_demo.py` (`/vericoding-keystone/*`). Homepage: section
  `#vericoding-keystone` + `vericoding-keystone-demo.js`. Z3 check is live and free; Claude rewrite is behind the
  shared live flag and a daily cap. Verdict `VERIFIED_PROOF` only when Z3 proves the contract holds for the
  rewrite (UNSAT) and the signature is unchanged.
- **2026-10-15 — sibling, built by the MCP-Attestor session:** **MCP-Attestor** (`mcp-attestor/`, section
  `#mcp-attestor`). Detector: the same `mcp-security-scanner/engine.py`; prover: a bubblewrap handler probe that
  reuses `keystone/sandbox.py`. It keeps an independent signing identity (`/root/.mcp-attestor/...`). Pipeline:
  scan → MCPGate KEYSTONE hardens the descriptor → MCP-Attestor probes the handler → attest + sign.
- **Shared spine:** `keystone/family.py` (append/verify/bundle) — the same Ed25519 key and record convention for
  the products that adopt it (KEYSTONE, MCPGate KEYSTONE, VeriCoding KEYSTONE). One key covers a chain; every
  product still publishes its own ledger, genesis and bundle.
- **Shared verifier:** `keystone/family_verify.py` — one standalone, zero-CAIN tool that re-checks a record from
  **any** product in the family (it knows each schema's artifact field), so a single downloaded verifier covers a
  bundle from KEYSTONE, MCPGate KEYSTONE, VeriCoding KEYSTONE or MCP-Attestor. Every family bundle embeds it.
- **2026-10-15 — completion pass (this session).**
  - **MCPGate KEYSTONE / VeriCoding KEYSTONE** brought to family parity: each homepage section now has an
    **Auditor's desk** (paste a signed record → `POST /…/verify`) and a **live signed-ledger console** (ledger
    stats, findings/functions taxonomy, a `→recorded` self-refresh feed, and **Verify the entire ledger** →
    `GET /…/ledger/verify`), plus per-run and all-record ZIP evidence downloads. Both routes already existed; the
    demo now surfaces them. `VERIFIED_HARDENING` / `VERIFIED_PROOF` runs dispatch a `…:recorded` event so the
    console refreshes immediately. Tests: 34 passed, 1 skipped.
  - **MCP-Attestor was fixed (it was 100% dead on the homepage):** the package directory was `mcp-attestor`
    (a hyphen is not importable as a Python module), so `from mcp_attestor import …` raised and the router failed
    to register → every `/mcp-attestor/*` route 404'd. Renamed to `mcp_attestor/`. The reference probe does
    `from handler import …` but the harness wrote the handler under its display path, so every probe errored;
    it now always writes `handler.py`. Only genuinely-new scanner findings are reported. The demo's JavaScript
    selected `.ks-tool`/`.ks-toolpane`/`.ks-tabs`/`.ks-scan` while the markup used `.ma-*`, so sample tabs never
    rendered and the panes never switched; the markup and a scoped stylesheet were reconciled. Runtime set up
    (`/root/mcp-attestor-venv`, `/root/.mcp-attestor/LIVE`).
  - **Deployment:** both gateway instances (blue 8088, green 8098) now serve `/keystone`, `/mcpgate-keystone`,
    `/vericoding-keystone` and `/mcp-attestor` (previously the green instance predated all four and the blue
    instance predated MCP-Attestor, so public `/mcpgate-keystone`, `/vericoding-keystone` failed ~50% and
    `/mcp-attestor` failed 100%). Rolling deploy completed; the public site is 20/20 on all four.
  - **clawx.click homepage:** 20 inline `style=""` attributes were blocked by the site's strict CSP
    (`style-src 'self'`), logging a violation per attribute, partly unstyling the IHVRK card, and failing the
    repo's own `tests/test_clawx_site.py::test_clawx_pages_have_nothing_a_strict_csp_blocks`. Fixed with the
    repo tool `scripts/ops/externalize_inline.py` (styles → `/index.inline.css`, already published). clawx
    suite 40 passed; homepage now loads with 0 console errors.
  - **Verification:** live browser runs confirmed KEYSTONE, MCPGate (scan + console + auditor), VeriCoding
    (check + console + auditor), MCP-Attestor (tabs + scan + console), the Premier FALSEWORK demo and the
    `#try` pipeline render and work on cainstudio.online; mcpgate.online and clawx.click demos load with no
    errors. Live actions through the public domain returned `VERIFIED_HARDENING` (MCPGate),
    `VERIFIED_PROOF` (VeriCoding) and `VERIFIED_ATTESTATION` (MCP-Attestor). All carve-out guard drills
    (autonomy, A2A, browser firewall, payment mandate, guard stack, supply chain, trifecta, MCP tool guard,
    kill-switch, skill isolation, memory firewall, swarm collusion, @cain.guard) answer 200 with real verdicts.

- **2026-11-04 — the loop closes (proof-standard v2).** A forensic audit found the real-repo campaign could never
  reach `VERIFIED_FIX` (it passed no reference test) and nothing enforced fix safety. This pass merged real-project
  support (packages, classes/methods, async, remote objects) and added: `keystone/guard.py` (public API, dependencies,
  network/process/eval/file-write/exits), `keystone/repo.py` (repo scan; project-test proof in a throwaway git
  worktree; SARIF; atomic apply), `keystone/oracles.py` (detector-authored witness tests for the deterministic defect
  classes), `keystone/notary.py` (CAIN-42 quorum receipt), `keystone/audit.py` (ledger truth audit), a retry that
  feeds the exact failure back to the model, a human/CI actor path with explicit test independence, and
  `.github/workflows/keystone-loop.yml` (SARIF on every PR; a manual one-fix job with project proof). The
  `/keystone/scan-source` route now scans JS/TS as JS/TS; `/fix-source` stays Python. Full audit and roadmap:
  `docs/strategy/KEYSTONE-LOOP-EVOLUTION-2026-11-04.md`. Campaign evidence remains historical: 5 legacy
  `VERIFIED_FIX` records, 0 meeting the current standard.
