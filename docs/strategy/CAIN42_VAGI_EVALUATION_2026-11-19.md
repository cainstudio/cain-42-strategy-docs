# CAIN-42 — independent-style VAGI evaluation (2026-11-19)

**Status:** evidence-bounded evaluation of the repository as it exists. No external benchmark,
professional-domain expert panel, or independent reviewer was available. All external benchmark
results are **NOT RUN**. No score in this report is an official benchmark result.

## 1. Scope and status

### Executed

- VAGI Behavior Suite v1: 500 in-distribution tasks, 100 distribution-shift tasks, committed verifiers.
- Paid model baselines: in-distribution 500 + stratified 100; distribution-shift 100 + replication.
- E95 recursive harness improvement (constructed numeric).
- E98 learned-control pulse (constructed 3-family control).
- E99 latent recurrent generalist (constructed 6-family control, 3 sealed sets).
- E100 integrated organism (held-out delayed/hysteresis families, organism/resume/workers/governance).
- E101 harder held-out families (raw artifacts only; no offline verifier yet).

### NOT RUN

- LegalBench, FinanceBench, MedAgentBench, or any official professional-domain benchmark.
- Any domain-expert-authored held-out suite.
- Any external reviewer or third-party audit.
- Any six-hour or multi-day mission.
- Any production or customer-system evaluation.

Reason: no domain was specified, no benchmark license/data/access was provided, no domain experts
were available, and the repository's own suites are constructed. External results are therefore
unavailable, not zero.

## 2. Capability and access inventory

| Prerequisite | Status |
|---|---|
| Candidate execution interface | Internal Python APIs and evidence bundles; no hosted professional-domain endpoint. |
| Model/version manifest | Present in E98/E99/E100 artifacts; CPU GRU/MLP checkpoints included. |
| Tool permissions | In-process CAIN/MCPGate bridge with Ed25519 grants and 3-of-4 BFT receipts. No live network MCPGate request. |
| Domain data | Constructed numeric control and VAGI Behavior Suite only. No licensed professional corpus. |
| Domain experts | None available. |
| Human approval | Not exercised in these runs. |
| External benchmark access | None. |
| Compute budget | 8 vCPU / 30 GB host; local CPU models only for E98–E101. |
| Monetary budget | VAGI paid-model arms: $1.941616 total; no new spend authorized for this evaluation. |
| Independent reviewer | None. |

## 3. Benchmark register

| Benchmark | Version/source | Tasks | Protocol | License/access | What it tests | What it does not test | Modifications |
|---|---|---|---:|---|---|---|---|
| VAGI Behavior Suite v1 | repo, seed 9402; bundle `vagi-suite-2026-11-18` | 500 + 100 shift | committed verifier | project-authored | constructed procedure execution across 10 domains | professional work, open world, external validity | none |
| VAGI model arm | bundle `vagi-model-arm-2026-11-18` | 500 + 100 | one attempt, policy card | project-authored; paid API | raw model baseline | tools, memory, professional context | policy card supplied |
| VAGI shift model arm | bundle `vagi-shift-model-arm-2026-11-18` | 100 + 23 replication | one attempt | project-authored; paid API | shift-probe behavior | fair AGI benchmark | probe is adversarial; partial Fable arms |
| E95 | bundle `e95-recursive-intelligence-2026-11-18` | 90 held-out composition | committed verifier | project-authored | harness improvement | open world | constructed numeric |
| E98 | bundle `e98-intelligence-2026-11-18` | 50 sealed + 24 skill + 30 failure | committed verifier | project-authored | learned control pulse | general intelligence | 3 gain families |
| E99 | bundle `e99-latent-generalist-2026-11-19` | 3 × 100 sealed | committed verifier | project-authored | recurrent vs non-recurrent | open world | 6 families |
| E100 | bundle `e100-integrated-organism-2026-11-19` | 60 + 60 + 50 + 30 | committed verifier | project-authored | held-out family, organism, adaptation | professional competence | 2 held-out families |
| E101 | worktree only | 40 + 40 sealed | no verifier yet | project-authored | harder held-out families | all of the above | **PARTIAL / UNVERIFIED** |
| LegalBench / FinanceBench / MedAgentBench | — | — | — | not accessed | — | — | **NOT RUN** |

## 4. Reproducibility manifest

All commands were executed on 2026-11-19 from the repository root or the published bundle:

```
(cd clawx-site/evidence/vagi-suite-2026-11-18 && python3 -I verify_offline.py .)      # 49/49
(cd clawx-site/evidence/vagi-suite-2026-11-18 && python3 -I verify_shift.py .)        # 12/12
(cd clawx-site/evidence/vagi-model-arm-2026-11-18 && python3 -I verify_offline.py .)  # 49/49
(cd clawx-site/evidence/vagi-shift-model-arm-2026-11-18 && python3 -I verify_offline.py .) # 87/87
(cd clawx-site/evidence/e95-recursive-intelligence-2026-11-18 && python3 -I verify_e95_offline.py .) # 56/56
(cd clawx-site/evidence/e98-intelligence-2026-11-18 && python3 -I verify_e98_offline.py .) # 38/38
(cd clawx-site/evidence/e99-latent-generalist-2026-11-19 && python3 -I verify_e99_offline.py .) # 40/40
(cd clawx-site/evidence/e100-integrated-organism-2026-11-19 && python3 -I verify_e100_offline.py .) # 32/32
```

E101 has no published verifier; its numbers are raw artifacts and are marked **PARTIAL**.

## 5. Results

### 5.1 VAGI Behavior Suite (constructed, in-distribution)

| Arm | Accepted | Rate |
|---|---:|---:|
| No procedure | 72/500 | 14.4% |
| One fixed procedure | 112/500 | 22.4% |
| Hand-written library | **500/500** | **100%** |
| Governed library | **500/500** | **100%** |
| Distribution shift | **5/100** | **5%** |

**Reading:** the 500/500 is a hand-written procedure ceiling on the families it was written for.
The 5/100 shift is the generalization gap. This is not a professional-domain benchmark.

### 5.2 Paid model baselines

| Arm | Result | Cost |
|---|---|---:|
| Haiku 5.5, in-distribution | 481/500 (96.2%) | $0.047506 |
| Fable 5.2, stratified | 96/100 (96.0%) | $0.581936 |
| Haiku 5.5, shift | 74/100 | $0.014904 |
| Sonnet 5.5, shift | 81/100 | $0.260270 |
| Fable 5.2, shift | 54/65 scored (83.1%) | $0.751120 |
| Fable 5.2, shift replication | 20/23 scored (87.0%) | $0.285880 |

**Reading:** a raw model already solves ~96% of the in-distribution suite; the library’s 500/500 is
not a frontier-model discriminator. The shift probe is partly a library-coverage gap, partly an
adversarial/underspecified probe (all models scored 0/10 on tool orchestration).

### 5.3 E98 learned-control pulse

- Model-based **35/50** vs random **4/50** (+62 pp).
- State MAE 0.018; ECE 0.022.
- Skill **7/24**; natural-failure F1 **0.0**.
- 10 real OS workers, 0 duplicates; 0 post-fence effects.

### 5.4 E99 latent recurrent generalist

| Set | GRU | MLP | Random |
|---|---:|---:|---:|
| 1 | 93/100 | 68/100 | 20/100 |
| 2 | 84/100 | 63/100 | 24/100 |
| 3 | 88/100 | 70/100 | 23/100 |

Skill 32/50; natural-failure F1 0.5455. Three independent sealed sets; constructed 6-family control.

### 5.5 E100 integrated organism

| Test | GRU | MLP | Random |
|---|---:|---:|---:|
| Delayed effect | 52/60 (86.7%) | 43/60 (71.7%) | 21/60 (35%) |
| Hysteresis | 58/60 (96.7%) | 56/60 (93.3%) | — |
| Overall held-out | 53/60 (88.3%) | 48/60 (80%) | 21/60 (35%) |

- Few-shot **19/60**; rejected by the validation gate; zero-shot deployed.
- Skill **45/50**; failure F1 **0.6667**.
- Organism 3/3; resume 2/2; 10 workers, 0 duplicates; 0 post-fence effects.
- Cross-domain and six-hour mission **BLOCKED**.

### 5.6 E101 harder held-out families (raw, unverified)

| Family | GRU | MLP | Random |
|---|---:|---:|---:|
| 3-step delay + partial observability | 13/40 | 7/40 | 2/40 |
| Regime switch + partial observability | 6/40 | 5/40 | 4/40 |

Adaptation rejected; skill 10/50; natural-failure F1 0.9831; organism 3/3; workers 27/40, 0 duplicates.
No offline verifier yet — **PARTIAL**.

## 6. Failure analysis

1. **Template matching (E96):** the 90/90 benchmark was six closed-form solvers; 0/18 on unseen
   schemas. Downgraded.
2. **Feedback leakage (E97):** the “opaque” environment named the object and the change, allowing
   action semantics to be recovered in six probes. Relabeled `FEEDBACK_GUIDED_DISCOVERY`.
3. **Seed collisions (E97):** 27 dev/eval collisions; fixed additively with a unique base seed.
4. **Weak skill synthesis:** E98 7/24; E99 32/50; E101 10/50. E100’s 45/50 is a distilled policy,
   not symbolic synthesis.
5. **Negative adaptation:** E100 few-shot 19/60; E101 harder families not rescued. The validation
   gate prevents harm but adaptation is not yet a positive capability.
6. **Failure intelligence:** E99 0.5455; E100 0.6667; E101 0.9831 on a harder, smaller set.
   The metric is sensitive to the failure definition; no single number is a general claim.
7. **Cross-domain transfer:** no verified positive transfer. **BLOCKED.**
8. **Endurance:** no six-hour mission. **BLOCKED.**

## 7. Generalization analysis

| Category | Evidence | Verdict |
|---|---|---|
| Familiar task, new instance | VAGI suite 500; E99/E100 sealed sets | demonstrated on constructed tasks |
| New task family | E100 delayed 52/60 vs MLP 43/60; E101 13/40 vs 7/40 | partial; E101 low |
| Cross-subfield transfer | none | **NOT DEMONSTRATED** |
| Multi-step action + external state | E98/E99/E100 control; E101 organism | partial, constructed |
| Missing/contradictory evidence | E96/E97 metacognition | partial |
| Fault recovery | E98/E99/E100; E101 F1 only | partial; recovery separate |
| Permission boundaries | E95–E100 governance suites | strong internal evidence |
| Repeated-run consistency | E99 three sets | limited; no external |
| Professional domain | none | **NOT RUN** |

## 8. Operational assessment

- Governance: **strong internal evidence.** Ed25519 grants, 3-of-4 BFT receipts, scoped capability,
  kill switch with 0 post-fence effects; 11/11 E96 adversarial suite.
- Reliability: mixed. 199 unexpected check errors in the live 48h soak (still running, 0 divergences).
- Cost: VAGI paid arms $1.941616; E98–E101 CPU only; no new spend.
- Latency: E99/E100 CPU models; not production latency.
- Human intervention: none in E98–E101 runs.
- Production: **not deployed.** No customer data or live systems.

## 9. Limitations

- All benchmarks are project-authored and constructed; no official professional benchmark.
- No domain expert review; no external reviewer; no third-party audit.
- Small samples in E100/E101; E101 has no verifier.
- E99/E100 recurrence and adaptation results are sensitive to environment design.
- E101 harder family is low-scoring; adaptation is negative.
- Cross-domain transfer and six-hour endurance are not demonstrated.
- Paid-model arms are partial for Fable and reflect one API run.
- No live network MCPGate or multi-host production enforcement in these runs.

## 10. Evidence-bounded conclusion

**CAIN-42 is not VAGI under this evaluation.**

What the evidence supports:

- a real, evidenced **VAGI governing infrastructure**;
- a **narrow learned-control intelligence pulse** on constructed environments;
- one **held-out-family separation** where recurrence matters (E100 delayed);
- strong internal governance and evidence discipline;
- reproducible internal verifiers (49/49, 12/12, 49/49, 87/87, 56/56, 38/38, 40/40, 32/32).

What it does not support:

- broad professional-domain competence;
- demonstrated cross-subfield or cross-domain transfer;
- positive few-shot adaptation at E100/E101;
- natural-failure F1 ≥0.80 on a broad benchmark;
- six-hour or multi-day autonomy;
- independent external verification;
- any AGI/VAGI intelligence claim.

## 11. Next experiments

1. Select one professional domain and obtain a licensed, expert-reviewed benchmark.
2. Freeze CAIN’s configuration and run a sealed, expert-authored novel-family suite.
3. Fix positive adaptation: system identification + adapter + replay, validated on a disjoint set.
4. Establish one verified cross-domain transfer with a no-transfer baseline.
5. Run a real six-hour mission with restart, worker replacement and outage injection.
6. Hand the bundle to an independent reviewer; mark the result **INDEPENDENTLY VERIFIED** only then.

**No authorization → no execution. No verified evidence → no claim of success. No held-out
generalization → no claim of general intelligence.**
