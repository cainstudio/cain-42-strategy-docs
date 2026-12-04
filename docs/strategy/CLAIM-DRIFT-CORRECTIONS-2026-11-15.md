# Claim-drift corrections — 2026-11-15

**Purpose:** remove current public claims that the repository's own evidence contradicts, while preserving signed evidence, dated audit reports, and changelog history.

**Rule:** a historical record is kept as it was signed. A **current** page, claim, or canonical instruction is corrected. No signed bundle is rewritten.

---

## Corrected claims

| # | Claim before | Corrected wording | Evidence | Files changed |
|---|---|---|---|---|
| 1 | **“72-Hour Multi-Region Soak: PASSED & VERIFIED”** | **“NOT ESTABLISHED — earlier claim withdrawn”**; soak_72h = False | `docs/audits/independent-proof-2026-11-07/CAIN42_CLAIM_VERIFICATION_MATRIX.csv` (C05: FAILED/unsupported; longest 55.1 h) | `AGENTS.md` |
| 2 | “All 75 capabilities … **independently verified**” | “All 75 engine-backed samples verified by the standalone verifier; 72 live, 3 simulated; **not an independent audit**” | `artifacts/agentic75/completion.json` (75/75 signed samples; no third party) | `platform-gateway/frontend/index.html`, `clawx-site/index.html` |
| 3 | “3,578 / 410 **independently verified** tasks” | “tasks **verified by a second agent**” | E77/E78 verification is a second agent under the same operator, not an external company | `platform-gateway/frontend/evolution-history.html`, `clawx-site/evolution-history.html` |
| 4 | “**no incorporation record**” in the current-value paragraph | “**incorporated in California on 2026-10-16 (founder-attested)**” | Owner directive 2026-10-16; `docs/legal/FIRME_AI_CORPORATION_MEMORY.json` | `platform-gateway/frontend/verification-center/index.html` |
| 5 | Talos catalog descriptions “**production-ready** AI service” | “AI service (status per product)” | No independent production validation; the listing's own status field carries the state | `platform-gateway/frontend/suite/catalog.json`, `workstation-arsenal.json`; generators guarded |
| 6 | “rag-verifier **independently verified** deterministic” | “deterministic, no hidden random” | Same-project test, not an external reproduction | `platform-gateway/frontend/suite/catalog.json`; generator guarded |
| 7 | “Honest grade: **A++ (9.46/10)**” | “Internal self-grade: **C+ (6.58/10)**; not an external audit” | E77 phase-12 artifact (C+ / 6.58); self-grades are not external | `platform-gateway/frontend/changelog.html` |
| 8 | Changelog entries shown without current context | Dated **Claim corrections** banner at the top | Same evidence as rows 1–3 | `platform-gateway/frontend/changelog.html` |
| 9 | Founder page “with co-founder and co-founder” | “with **Lena Noriega and Monica Diaz**” | Owner directive: three-person team | `platform-gateway/frontend/founder.html` |
| 10 | Wording tool replacements | co-sign → co-sign; tamper-evident → tamper-evident; specific independent-verification phrases | `docs/strategy/…` / wording policy 2026-11-11 | 7 files via `scripts/site/fix_overclaim_wording.py --apply` |

---

## Preserved as history (not rewritten)

- `platform-gateway/frontend/proof/bundle/**` — signed evidence bundles. Rewriting them would destroy the hashes that make them verifiable.
- `platform-gateway/frontend/mcpgate-proof/cain_14_agentic_trust_evidence.json` — the withdrawn 200/200 record, kept with its withdrawal note.
- `docs/audits/**` — dated audit reports, including the reports that contradict the old soak claim.
- `CHANGELOG` entries — kept as written; the correction banner gives the current status.
- `artifacts/evolution6/**` — the historical E6 report; the canonical memory now says the soak is not established.

---

## Guard against regression

`tests/test_claim_drift.py` fails if:

- the homepage or ClawX mirror claims “independently verified” for the 75 samples,
- the evolution history claims “independently verified tasks,”
- the verification center says “no incorporation record” in the current-value paragraph,
- `AGENTS.md` restores the 72-hour soak “PASSED” claim,
- either catalog says “production-ready,”
- the changelog loses its correction banner or restores the A++ grade.

Generator guards: `scripts/workstation/build_arsenal.py` and `scripts/sjc_import/build_suite_catalog.py` strip “production-ready” and “independently verified deterministic” when they rebuild the catalogs.

---

## Still open (not wording)

These are evidence gaps, not text fixes:

- no independent reproduction letter,
- no external witness cosignature,
- no validator outside the company's admin domain,
- no paying customer reference,
- no third-party audit.

The correction makes the pages honest. It does not create the missing evidence.
