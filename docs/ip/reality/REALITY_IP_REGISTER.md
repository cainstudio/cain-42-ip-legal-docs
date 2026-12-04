# CAIN REALITY — IP Register

> Each entry is a **potential invention-disclosure candidate**, not a legal conclusion. No patent filed; no prior-art
> search performed. Overlaps with IRONCLAD, EPICENTER, ORACLE, ARGUS/VIGIL/HERMES/CRUCIBLE, ATLAS/DYNASTY, CONTINUUM
> and govmission E38 are excluded to avoid double counting.

| ID | Mechanism | Tier | Code | Evidence |
|---|---|---|---|---|
| RT-01 | ExternalRealityObserver + source identity + trust classes R0–R6 (same source twice ≠ two observers) | NOVEL | `observers.py`, `objects.py` | `tests/test_reality.py` |
| RT-02 | ExpectedState from the authorization + field-level reconciliation (UNKNOWN never MATCH) | NOVEL | `objects.py`, `reconciliation.py` | `tests/test_reality.py` |
| RT-03 | CausalEffectReconciliationEngine (governed-token; temporal correlation ≠ causation) | NOVEL | `causal.py` | `tests/test_reality.py` |
| RT-04 | ConcurrentActorDetector (external change by another actor not attributed to CAIN) | NOVEL | `causal.py` | `tests/test_reality.py` |
| RT-05 | GroundTruthCertificate + clean-room recomputation (NO VERIFIED REALITY → NO VERIFIED OUTCOME) | NOVEL | `certificate.py`, `cain-reality-verify/` | `tests/test_reality.py` |
| RT-06 | ExternalStateSnapshot (source/integrity/freshness/causal position) | UNUSUAL | `objects.py` | `tests/test_reality.py` |
| RT-07 | MultiObserverReconciler (independence-weighted) + RealityContradictionEngine | UNUSUAL | `reconciliation.py` | `tests/test_reality.py` |
| RT-08 | Policy-driven freshness windows across distinct time domains | UNUSUAL | `temporal.py` | `tests/test_reality.py` |
| RT-09 | EventualConsistencyTracker (non-convergence is neither success nor failure) | UNUSUAL | `reconciliation.py` | `tests/test_reality.py` |
| RT-10 | ExternalRealityDriftEngine + WorldModelRealityCalibration (error never increases authority) | UNUSUAL | `drift.py` | `tests/test_reality.py` |
| RT-11 | REALITY live enforcement: 3 restriction-only stages installed by default (`default_stages_v21`) | INTEGRATION | `hosted_stages.py`, `cain/continuum/hosted_pipeline.py` | `tests/test_reality.py` |
| RT-12 | REAL external canary path (real effect → real observation → reconciliation → clean-room verification) | INTEGRATION | `scripts/cain42_evolution/reality_canary.py` | `artifacts/reality/REALITY_CANARY.json` |
| RT-13 | REALITY lab: 35 categories + 20 mutations + P241–P270 (false-verified-outcome = 0) | ENGINEERING | `lab.py`, `properties14.py` | `tests/test_reality.py` |
| RT-14 | Reality chaos (16 faults) + per-op benchmark + hashed `artifacts/reality/` manifest | ENGINEERING | `chaos.py`, `bench_reality.py` | `artifacts/reality/` |

## Value contribution
See `artifacts/valuation/CAIN_REALITY_IP_VALUE_RECALC.md` and `scripts/ip/recalculate_ip_value_v22.py`.

**Internal analytical scenario, NOT an appraisal.** No patent; one real external system demonstrated; physical
SIMULATED; no third-party validation.
