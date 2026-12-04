# CAIN CONVERGENCE — IP Register

> Each entry is a **potential invention-disclosure candidate**, not a legal conclusion. No patent filed; no prior-art
> search performed. Overlaps with IRONCLAD, REALITY, CAUSALITY, EPICENTER, ARGUS/VIGIL/HERMES/CRUCIBLE, CONTINUUM and
> external deployment tooling are excluded to avoid double counting.

| ID | Mechanism | Tier | Code | Evidence |
|---|---|---|---|---|
| CV-01 | AutonomousChangeContract bound to an exact change fingerprint + authority | NOVEL | `objects.py` | `tests/test_convergence.py` |
| CV-02 | ChangeFingerprint (material-change detection across all surfaces) | NOVEL | `objects.py` | `tests/test_convergence.py` |
| CV-03 | ProgressiveAuthorityReleaseEngine (staged release, per-stage evidence, backwards demotion) | NOVEL | `authority.py` | `tests/test_convergence.py` |
| CV-04 | EvidenceGatedPromotionEngine (promotion evidence-gated; UNKNOWN never PROMOTE) | NOVEL | `promotion.py` | `tests/test_convergence.py` |
| CV-05 | RollbackVerificationEngine (7 states; ROLLBACK CLAIM ≠ ROLLBACK PROOF) | NOVEL | `rollback.py` | `tests/test_convergence.py` |
| CV-06 | ChangeOutcomeCertificate + clean-room recomputation | NOVEL | `certificate.py`, `cain-convergence-verify/` | `tests/test_convergence.py` |
| CV-07 | ChangeBlastRadiusEngine (R0–R6 explicit classification) | UNUSUAL | `risk.py` | `tests/test_convergence.py` |
| CV-08 | GovernedCanaryEngine (external-state success; liveness ≠ success) | UNUSUAL | `canary.py` | `tests/test_convergence.py` |
| CV-09 | ChangePreconditionVerifier (UNKNOWN blocks autonomous change) | UNUSUAL | `gates.py` | `tests/test_convergence.py` |
| CV-10 | WorldModelAdmissibilityGate (external calibration; model ≠ ground truth) | UNUSUAL | `gates.py` | `tests/test_convergence.py` |
| CV-11 | ChangeCollusionDefense (role correlation + reciprocal approval) | UNUSUAL | `collusion.py` | `tests/test_convergence.py` |
| CV-12 | CONVERGENCE live enforcement: 3 restriction-only stages (`default_stages_v23`) | INTEGRATION | `hosted_stages.py`, `cain/continuum/hosted_pipeline.py` | `tests/test_convergence.py` |
| CV-13 | REAL multi-adapter change experiment (PostgreSQL + Git + HTTP; success + failure/rollback; clean-room) | INTEGRATION | `scripts/cain42_evolution/convergence_experiment.py` | `artifacts/convergence/CONVERGENCE_EXPERIMENT.json` |
| CV-14 | CONVERGENCE lab: 36 categories + 34 mutations + P301–P340 (false-autonomous-promotion = 0) | ENGINEERING | `lab.py`, `properties16.py` | `tests/test_convergence.py` |
| CV-15 | Change chaos (25 faults) + bounded real soak + per-op benchmark + hashed manifest | ENGINEERING | `chaos.py`, `soak_convergence.py`, `bench_convergence.py` | `artifacts/convergence/` |

## Value contribution
See `artifacts/valuation/CAIN_CONVERGENCE_IP_VALUE_RECALC.md` and `scripts/ip/recalculate_ip_value_v24.py`.

**Internal analytical scenario, NOT an appraisal.** No patent; PostgreSQL + Git + HTTP real; Kubernetes not executed;
bounded soak; no third-party validation.
