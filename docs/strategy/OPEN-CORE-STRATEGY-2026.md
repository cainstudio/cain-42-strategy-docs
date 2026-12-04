# FIRME AI CORPORATION — Open-Core Strategy for CAIN-42 (draft, 2026-11-10)

**Status: proposal. Nothing has been published.** Publishing is irreversible, and it reverses the owner directive of 2026-09-21 ("our code must be kept secret"). The owner must confirm in writing which parts are opened, and the legal steps in section 4 must be done first.

CAIN-42 is a Byzantine trust fabric. The open-core idea in one line: **give away the parts that let anyone check our proofs and find bugs on their own machine; charge for the parts that make a proof official, fix the bug, and run it at company scale.**

---

## 1. Is open-sourcing everything the best move? No. Open-sourcing the right 5–10% is.

| Option | Verdict | Why |
|---|---|---|
| Open-source all of CAIN-42 (about 2M lines, 43 services) | **No** | It gives away the paid layer. Strangers would judge 2M lines of mixed-maturity code in public. Every module becomes a support burden. Patents are lost. |
| Keep everything closed (today) | **No** | Nobody can check the engine. "Trust me, verify my signed records" asks too much of a company with no references. |
| **Open core: small, clean, tested packages for checking and finding; paid notary, fixing and scale** | **Yes** | This is how Semgrep, Snyk, Trivy, Promptfoo and Grafana grew: free local tool for developers, paid team and enterprise layer. |

## 2. What to open (free forever, Apache-2.0)

| # | Package | What it is (from the codebase) | Why it validates FIRME AI CORPORATION |
|---|---|---|---|
| O1 | **proofloop-verify** | the offline verifiers (`verify_proofloop*.py`, the 18 `cain-*-verify` clean-room verifiers, `keystone/family_verify.py` logic) | Anyone can check every PROOFLOOP record without trusting us. Zero competitive risk: verifiers re-check, they do not find or fix. |
| O2 | **PROOFLOOP Proof Standard** (spec) | the `cain42.keystone.proof-standard.v2` rules, the in-toto/DSSE predicate `proofloop/pr-check/v1`, the record and receipt formats | An open spec others can implement is how a format becomes a standard. FIRME AI CORPORATION authors it. |
| O3 | **falsework** (the "AI slop" detector) | `cainwitness/engine.py` + JS checks: fake results, checks that cannot fail, stubs shipped as real, hard-coded success | The most shareable tool in the codebase: "scan your AI-written repo for slop in 10 seconds." Runs locally, deterministic, no account. |
| O4 | **proofloop CLI, community edition** | `keystone/sweep.py` + `vuln_static.py` + single-file `reach.py` + the **Python** exploit witness (`keystone/exploit.py`) for the 5 original classes, with the jail sandbox | Proof that the engine is real: anyone can watch a CONFIRMED exploit happen on their own laptop. This is what makes the claims believable. |
| O5 | **proofloop GitHub Action** | the CLI above, running on the customer's own CI runner | Solves cost: free users run on their hardware, not ours. Free for every public repo. |
| O6 | **mcp-scan rules** | `mcp-security-scanner/engine.py` basic rules | Top of the funnel for the $500 MCP assessment. |

## 3. What stays paid (closed)

| # | Paid layer | Why people pay |
|---|---|---|
| P1 | **CAIN-42 quorum co-signing + "PROOFLOOP Verified" badge** | Anyone can run the open CLI; only the CAIN-42 Byzantine quorum (cain-mr-02, 3-of-4) can co-sign a result. A badge buyers trust is a service, not code. **This is the central paid layer: the engine is free; the official proof is not.** |
| P2 | **Fix + Prove (KEYSTONE)** | An AI writes the fix, an independent test and a re-attack prove it, and a signed record is issued. $500 per fix, or included in TEAM. |
| P3 | **Advanced witnesses** | JavaScript/TypeScript, Go, Java, Rust, C/C++ (ASan + fuzz), variant hardening, cross-file reachability, async/argv shells, template injection, AI fuzz harnesses. |
| P4 | **Hosted GitHub App** (PRO $99, TEAM $299) | No setup, PR comments, quotas, history, team dashboard. |
| P5 | **Enterprise** | MCPGate runtime enforcement in their cluster, SSO, audit exports, Trust Desk retainer, SLA, the economic guard / kill switch. |
| P6 | **Services** | MCP reviews, fabrication audits, evidence packs. |

**Never published:** signing keys, `.env`, billing and customer data, the operator tooling, the 7-moat runtime internals (`trust_state.py`, `security_context.py`, `trust_graph.py`, `cain_sentinel.py`), valuation and legal files.

## 4. Do these first (order matters)

1. **Sign the Technology Assignment Agreement.** Only the owner of the code can license it. Today the IP still sits with the founder personally, not the corporation.
2. **File the provisional patent (PP-03) before anything is published.** Publishing starts a 1-year US grace period and ends patent rights in most other countries. Attorney cost: about $2k–$5k.
3. **Search and file the trademarks "PROOFLOOP" and "CAIN-42."** Code can be free while the name stays protected. A trademark policy stops forks from calling themselves PROOFLOOP.
4. **Never open the existing repository.** Its history has held private keys and internal documents. Create **new, clean repositories** containing only the selected files, with fresh history, scanned by a secret scanner before the first push.
5. **Licence: Apache-2.0** for O1–O6. It includes a patent grant, and large companies' legal teams accept it.
6. **Contribution rule:** Developer Certificate of Origin (DCO) sign-off on every pull request, so the corporation can keep selling the paid edition.
7. **Publish honest numbers in the README:** precision on fresh code (about 53% for Python today), what the witness cannot do, no audit yet. Open-source readers punish overclaims instantly.

## 5. Launch plan

| When | What |
|---|---|
| Nov–Dec 2026 | Steps 1–4 above. Build O1 + O2 + O3 as clean packages with tests and documentation. |
| Dec 2026 | Release O1 (verifiers) + O2 (spec): low risk, immediate credibility. |
| Jan 2027 | Release O3 (falsework) with a launch post: "We scanned 30 popular AI repos for slop; here is what we found" (real data only). Show HN, r/Python, LinkedIn. |
| Feb 2027 | Release O4 + O5 (CLI + GitHub Action) with 3–5 responsibly disclosed, already-fixed real bugs as the demo. |
| 2027 | Every open-source result links to "get it co-signed / fixed / run on every PR" → P1–P4. |

## 6. Benefits and risks

**Benefits**
- **Legitimacy without begging:** anyone can verify the proofs and run the engine; stars, forks and outside issues become public evidence.
- **Distribution:** developers find tools on GitHub, not on LinkedIn.
- **Cost:** free usage runs on users' machines.
- **Hiring and grants:** an active open-source project strengthens SBIR applications and attracts contributors.
- **Standard-setting:** if the proof format is adopted, FIRME AI CORPORATION is its author and its notary.

**Risks and mitigations**
- **Copycats:** a large company could copy the open CLI. The notary network, fix-and-prove and advanced witnesses stay closed, and speed matters more than secrecy.
- **Public scrutiny of accuracy:** at 53% precision, noisy findings will be called out. Release O3 and O4 with conservative defaults, showing only CONFIRMED by default.
- **Support load:** issues and pull requests take time. Budget about 5 hours a week, and say so in CONTRIBUTING.
- **It is not automatic adoption:** most open-source projects get no users. Launch posts with real findings are what drive stars.

## 7. How to measure it (2027)

GitHub stars and weekly downloads of the CLI and Action; public repos running the Action; "PROOFLOOP Verified" badges issued; free → paid conversion (target 2–5% of active organizations); outside contributors.
