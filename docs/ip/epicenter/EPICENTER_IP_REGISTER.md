# CAIN EPICENTER — IP Register

> Each entry is a **potential invention-disclosure candidate**, not a legal conclusion. No patent filed; no prior-art
> search performed. Overlaps with govmission E38, LEGION, IRONCLAD, ORACLE, ARGUS/VIGIL/HERMES/CRUCIBLE,
> ATLAS/DYNASTY and CONTINUUM are excluded to avoid double counting.

| ID | Mechanism | Tier | Code | Tests |
|---|---|---|---|---|
| E-01 | MissionContract: mission-level authority/objective/evidence/outcome binding; authority bounded by the contract | NOVEL | `contract.py` | `tests/test_epicenter.py` |
| E-02 | MissionCompletionCertificate + clean-room recomputation (UNKNOWN never COMPLETE) | NOVEL | `certificate.py`, `cain-mission-verify/` | `tests/test_epicenter.py` |
| E-03 | FalseCompletionDetector (deterministic 13-mode false-completion defense) | NOVEL | `success.py` | `tests/test_epicenter.py` |
| E-04 | Mission drift + objective-substitution engine | NOVEL | `drift.py` | `tests/test_epicenter.py` |
| E-05 | GovernedReplanEngine + PlanDiffEngine (replan exceeding authority → AUTHORITY_EXPANSION_REQUIRED) | NOVEL | `plan.py` | `tests/test_epicenter.py` |
| E-06 | MissionGraph four-level separation + evidence-gated mission state machine | NOVEL | `graph.py` | `tests/test_epicenter.py` |
| E-07 | MissionEvidenceSufficiencyEngine (E0-E5, independent-root sufficiency) | UNUSUAL | `evidence.py` | `tests/test_epicenter.py` |
| E-08 | MissionClaimEvidenceGraph (machine-checkable verdict explanation) | UNUSUAL | `evidence.py` | `tests/test_epicenter.py` |
| E-09 | MissionAuthorityBudget + MissionAuthorityDecayEngine | UNUSUAL | `plan.py` | `tests/test_epicenter.py` |
| E-10 | MissionRecoveryContract + compensation states (no false rollback on irreversible) | UNUSUAL | `recovery.py` | `tests/test_epicenter.py` |
| E-11 | MissionTrajectoryAutomaton + MissionNextStepRiskEngine | UNUSUAL | `trajectory.py` | `tests/test_epicenter.py` |
| E-12 | Multi-agent mission authority conservation + clone correlation | INTEGRATION | `multiagent.py` | `tests/test_epicenter.py` |
| E-13 | EPICENTER live enforcement: 3 restriction-only stages installed by default (`default_stages_v20`) | INTEGRATION | `hosted_stages.py`, `cain/continuum/hosted_pipeline.py` | `tests/test_epicenter.py` |
| E-14 | EPICENTER lab: 35 mission-attack categories + 24 mutations + P211-P240 | ENGINEERING | `lab.py`, `properties13.py` | `tests/test_epicenter.py` |
| E-15 | Per-operation mission benchmark + canonicalized/hashed evidence manifest | ENGINEERING | `scripts/cain42_evolution/bench_epicenter.py` | `artifacts/epicenter/` |

## Value contribution
See `artifacts/valuation/CAIN_EPICENTER_IP_VALUE_RECALC.md` and `scripts/ip/recalculate_ip_value_v21.py`.

**Internal analytical scenario, NOT an appraisal.** No patent; physical SIMULATED; mission reliability is not a
guarantee.
