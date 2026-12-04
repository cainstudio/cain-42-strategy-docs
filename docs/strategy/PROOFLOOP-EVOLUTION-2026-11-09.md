# PROOFLOOP Evolution — 2026-11-09: cross-file reach, variant + behavior witnesses, and the AI layer

**Status:** built and tested in this repo (`tests/test_proofloop_evolution_1109.py`, 24 tests). Not deployed. Not
customer-proven. No third-party audit. This extends KEYSTONE/PROOFLOOP inside the existing 7 moats; it is not a new
moat.

## 1. What the research says (Nov 2026)

| Signal | Source | What it means for PROOFLOOP |
|---|---|---|
| Repo-level taint with model-inferred source/sink specs beats per-file rules | IRIS (ICLR 2025, arXiv 2405.17238); SemTaint (arXiv 2601.10865); AdaTaint (2511.04023) | Per-file reach missed the most common real shape: route in one file, sink in a helper. |
| A patch "works" only if the exploit stops **and** normal behavior is kept | VulnRepairEval (2509.03331); Vul4Py and PVBench (2026, reported by eWEEK); SEC-bench Pro (2605.26548) | We had the exploit half. The functional half was missing. |
| AI patches often block only the one payload they were shown ("tunnel vision") | 1Password Off-by-1 Labs study (2026, secondary report) | A fix has to be held to a whole class of payloads, not to the one in the report. |
| Plausible patches are often wrong; differential testing exposes them | PatchDiff (ICSE 2026, arXiv 2503.15223); CodeMender (differential testing + fuzzing + SMT) | Run the original and the fixed code side by side on benign input. |
| LLM agents cut SAST false positives sharply, but also suppress true positives | ZeroFalse (2510.02534); "Sifting the Noise" (2601.22952); Tencent (2601.18844) | AI triage is worth having only under rules that stop it hiding real bugs. |
| Agentic PoC generation is now real but low-yield (SEC-bench: ≤18% PoC success) | CVE-GENIE (2509.01835), PoC-Gym (2602.04165), Cve2PoC (2602.05721), DrillAgent (2602.13574) | Let the model write payloads, and let a sandbox decide which ones count. |
| Market: Codex Security (threat model first, then sandbox validation), Copilot Autofix (CodeQL + PR), Snyk Agent Fix, Semgrep Autofix (credits per finding), CodeMender (human-reviewed patches), XBOW (human-reviewed reports) | vendor pages and coverage, see §6 | Every competitor puts a person or an LLM judge at the end of the loop. None ships an offline-verifiable signed proof. **That is still PROOFLOOP's wedge.** |

## 2. What was built today

| # | Capability | Module | Rule that keeps it honest |
|---|---|---|---|
| 1 | **Cross-file reachability.** Resolves the repo's own imports (`from x import f`, `from . import m`, `import a.b as c`) and pushes taint from a route or MCP tool into a helper in another file, to a fixed point. Every hop is named with the calling `file:line`. | `keystone/xreach.py`; on by default in `keystone.sweep` (`--no-cross-file` turns it off) | Only module-level functions of the repo's own files are followed. Anything not followed is reported as "not shown", never as reachable. |
| 2 | **Exploit witnesses for 3 more classes:** SQL injection (payload built into the SQL text, for sqlite3 and any stubbed driver/SQLAlchemy `text()`), path traversal (the opened path escapes the base directory), and unsafe deserialization (pickle/marshal/yaml without SafeLoader). | `keystone/exploit.py` | Same sandbox as before: no network, read-only, every sink replaced by a recorder. CONFIRMED only when the recorder sees the payload. `shlex.quote` is now recognized as safe. |
| 3 | **Variant witnesses.** 4–6 payloads per class, e.g. `$(…)`, backticks, `&&`, `\|`, newline; `....//`, `%2e%2e%2f`, absolute paths; double-quote and UNION SQL. | `exploit.confirm_variants` | A fix holds only when every variant is blocked and at least one variant actually called the function. |
| 4 | **Behavior-preservation witness.** Original vs fixed on benign inputs; compares return value, exception, argv (shell string = list form), SQL skeleton + bound values (parameterizing a query = same behavior), normalized file paths. | `keystone/diffwitness.py`, `python -m keystone.run behavior-check` | Supporting evidence only. It never changes the proof standard and never upgrades a verdict. |
| 5 | **SARIF 2.1.0 for the sweep**, with CWE tags (`external/cwe/cwe-78`), impact levels (BIG = error), and the traced path as a `codeFlow`. Ready for GitHub code-scanning upload. | `sweep.to_sarif`, `python -m keystone.sweep <repo> --sarif out.sarif` | — |
| 6 | **Attack-surface map.** Every HTTP route and MCP/agent tool, its tainted parameters, and the BIG findings its input reaches. | `sweep.attack_surface`, `res["attack_surface"]` | Built from the same trace; no extra claims. |
| 7 | **AI layer: models propose, witnesses decide.** (a) IRIS-style taint-spec inference (custom entries and in-house sink wrappers); (b) cross-lab adjudicated triage; (c) model-written attack payloads; (d) pluggable backends: Claude (structured JSON) and any OpenAI-compatible endpoint (vLLM/Ollama/another lab), with each lab recorded. | `keystone/ai_loop.py`, `python -m keystone.sweep <repo> --ai` | A model's output can never by itself make a finding real, make one disappear, or verify a fix. A model-proposed finding is BIG only if its exploit witness is CONFIRMED. Demotion needs every adjudicator to say `false_positive` and cite a real line, never applies to a CONFIRMED exploit, and moves the finding to REVIEW with `demoted_by: model`; nothing is deleted. A payload without the marker is discarded. No key, an error, or an exhausted budget gives NOT_RUN, and the deterministic result stands. |

| 8 | **Witness gate for the repair loop.** One call holds a proposed fix to the variant and behavior witnesses and returns plain-language feedback (which payloads still get through, what benign behavior changed) for the fixing actor's next attempt. | `ai_loop.witness_gate` | `holds` only when every variant ran and was blocked **and** behavior is PRESERVED. It is supporting evidence and does not replace the reference test. Wiring it into `engine.fix_one`'s retry loop is next. |

### Measured (this host, 2026-11-09)

- New tests: **24/24 pass** (`tests/test_proofloop_evolution_1109.py`). All 7 related PROOFLOOP/KEYSTONE suites: **98/98
  pass**.
- 4-file sample repo (route → helper in another file): per-file sweep **0 BIG**, cross-file sweep **2 BIG**, both
  exploit witnesses **CONFIRMED**.
- Tunnel-vision fixes: stripping `;` is still bypassed by **6/6** command variants, and `replace('../','')` is
  bypassed by `....//` and by an absolute path. Correct fixes (argv list, `shlex.quote`) block **6/6**.
- Over-fixes (raise on every input, drop the call) come back **BEHAVIOR_CHANGED**. Correct fixes, including a
  parameterized query, come back **PRESERVED**.
- AI layer: unit-tested with fake models (both labs). One **live smoke run** with claude-opus-5-5 on the 4-file
  sample repo (6-call cap): Claude proposed 2 sinks, both of which the sweep had already found, so after the
  dedup fix they added 0 duplicates; it reviewed 2 BIG findings and demoted 0; its payloads produced no new
  bypass. That shows the plumbing works. It is **not** a precision measurement.
- Real-repo precision of cross-file reach (HELDOUT split): see §4.

## 3. What this changes for a buyer

Before: "a deterministic detector found it, an independent test shows the fix works, the record is signed."
Now, added on top:
- the bug is found even when the route and the sink live in different files (most real services);
- the exploit is demonstrated for 5 classes instead of 2;
- the fix is shown to stop the **whole class** of payloads, not just the one in the report;
- the fix is shown to **keep normal behavior**, which is the over-fix check other tools leave to a reviewer;
- AI does the triage and spec work, but cannot override the evidence.

## 4. Real-repo precision check for cross-file reach

Run: `scripts/` corpus HELDOUT split (`artifacts/falsework-realworld/repos/HELDOUT`), per-file vs cross-file, same
fixture-path exclusions as `sweep_corpus.py`. Results are appended below when the run finishes. **Any new BIG findings
need the same hand review the 11-08 sweep got before any are quoted.** The 11-08 held-out review found 0/52 BIG
findings were real, so new-path BIGs are presumed noise until reviewed.

<!-- RESULTS -->
**Partial (2026-11-09 ~01:00Z, host load ≈15):** 3 of 40 repos done, 211 files, 7 cross-file hops traced, BIG
per-file 0 → cross-file 0. That is **no new noise so far, and no new real finding either**. The run continues in
the background (`xcmp2.py`, results in the session scratchpad). Re-run it on a quiet host before quoting anything.

## 4b. PROOFLOOP GitHub App (built 2026-11-09, roadmap item 1)

Hosted App, not an Action, so the engine never ships into a client's repo (code-stays-secret directive).

- **Webhook** `POST /github/proofloop/webhook` (`platform-gateway/routers/proofloop_github_app.py`): HMAC
  `X-Hub-Signature-256` required, dedup by delivery id, bounded queue, one background worker. Not configured → 503;
  bad signature → 401.
- **Job** (`keystone/ghapp.py`): App JWT (RS256) → installation token → PR files + added-line ranges → head tarball
  (only `.py`, safe names, no symlinks, 200 MB / 5,000 file caps, temp dir deleted) → cross-file sweep → sandboxed
  exploit witnesses (≤5) → KEYSTONE CI diff gate → verdict.
- **Verdict:** BLOCK = BIG finding on a line this PR added, or a CI BLOCK · REVIEW = BIG elsewhere in a changed file,
  HARDENING on a changed line, or a CI REVIEW · PASS · NOT_ANALYSED = any error, posted as a **failing** check (GitHub
  treats neutral as passing for required checks).
- **Outputs:** a Check Run with line annotations (CWE, traced path, CONFIRMED exploit) and one PR comment, updated in
  place, carrying the signed in-toto/DSSE envelope. It is also appended to a SHA-256 chained ledger.
- **Offline verifier:** `https://cainstudio.online/verify_proofloop_pr.py` (stdlib + cryptography, no CAIN imports):
  KEY, SIG, TYPE, DIGEST, and COMMIT (optional). Tampering with the verdict fails it.
- **Registering the App is an owner action:** create it from `GET /github/proofloop/manifest.json` (permissions:
  checks write, pull requests write, issues write, contents read, metadata read; event: pull_request), then set
  `PROOFLOOP_GH_APP_ID`, `PROOFLOOP_GH_PRIVATE_KEY_PATH`, `PROOFLOOP_GH_WEBHOOK_SECRET`, `PROOFLOOP_GH_APP_SLUG` in the
  gateway environment and restart. Until then the webhook answers 503 and `/github/proofloop/app` says
  `configured: false`.
- **Privacy:** for a private repo, PR code is downloaded to the server for the run and deleted afterwards; findings
  appear only on the PR and in the ledger (repo, PR, commit, envelope hash; no code).
- Tests: `tests/test_proofloop_github_app.py` (11, against a fake GitHub API: BLOCK with a CONFIRMED cross-file
  exploit, REVIEW, PASS, NOT_ANALYSED, comment upsert, ledger chain, tamper rejection by both verifiers, RS256
  JWT, router fail-closed). **Not yet run against real GitHub.**

## 5. Next to build (ranked by demand ÷ effort; not built)

1. ~~GitHub App~~ built (§4b). Remaining: register it, then run it on our own repo's PRs first.
2. **Live AI-layer precision run.** Run `--ai` on HELDOUT with Claude plus a second lab and report the demotions
   against the 11-08 hand labels. Publish only measured numbers.
3. **Dependency reachability (SCA).** OSV advisories joined to the cross-file call graph, so "vulnerable function
   actually called" is shown. OSV-Scanner does this for Go/Rust, not Python.
4. **SSRF / open-redirect / XXE witnesses.** Same recorder pattern (urllib/requests/httpx stubs).
5. **Property-based fuzzing in the behavior witness** (Hypothesis is already installed) in place of 2 fixed input sets.
6. **JS/TS taint**, since `scan_repo` already lists JS/TS leads.
7. **Wire `witness_gate` into `engine.fix_one`.** Pass its feedback as `previous_attempt_result`, and record the
   gate in the signed record as supporting evidence. This needs a verifier schema update in `keystone/family_verify.py`,
   which is a shared file, so check `KEYSTONE_FAMILY_COORDINATION.md` first.

## 6. Sources

- IRIS — https://arxiv.org/html/2405.17238v3 ; SemTaint — https://www.alphaxiv.org/abs/2601.10865 ; AdaTaint — https://arxiv.org/pdf/2511.04023
- VulnRepairEval — https://arxiv.org/html/2509.03331 ; SEC-bench — https://arxiv.org/abs/2506.11791v2 ; SEC-bench Pro — https://www.alphaxiv.org/abs/2605.26548
- PatchDiff — https://arxiv.org/pdf/2503.15223 ; PatchGuru — https://www.alphaxiv.org/abs/2602.05270
- ZeroFalse — https://arxiv.org/html/2510.02534v1 ; Sifting the Noise — https://arxiv.org/abs/2601.22952 ; Tencent FP study — https://arxiv.org/abs/2601.18844v1
- CVE-GENIE — https://www.arxiv.org/pdf/2509.01835 ; PoC-Gym — https://www.arxiv.org/pdf/2602.04165 ; Cve2PoC — https://arxiv.org/html/2602.05721v1 ; DrillAgent — https://www.arxiv.org/pdf/2602.13574
- Validation coverage (Vul4Py, PVBench) — https://www.eweek.com/news/ai-vulnerability-repair-validation/ ; tunnel-vision summary — https://engenious.io/en/blog/ai-generated-patches-fail-half-the-time
- CodeMender — https://the-decoder.com/googles-codemender-is-designed-to-automatically-find-and-fix-security-flaws-in-software/
- Codex Security / market — https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-vulnerability-scanning-market-20260308/
- Autofix tools — https://corgea.com/learn/auto-remediation-tools ; https://www.augmentcode.com/tools/best-ai-sast-tools
- OSV reachability — https://oneuptime.com/blog/post/2026-07-23-osv-scanner-call-analysis/view

**Honesty invariants:** heuristic detectors; determinism is not correctness; the witnesses replace sinks with
recorders, so they show that the payload reaches the call, not that a real system was compromised; the AI layer
is unmeasured on live models; no customers for PROOFLOOP yet; the team is Vincent Noriega (founder), Lena Noriega,
and Monica Diaz.
