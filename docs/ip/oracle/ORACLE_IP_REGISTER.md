# CAIN ORACLE — IP Register

> Each entry is a **potential invention-disclosure candidate**, not a legal conclusion. No patent filed; no prior-art
> search performed. Overlaps with continuum world_governance, omniscience counterfactual/causal, VIGIL world-state,
> frontier world_model, ATLAS evidence independence and IRONCLAD are excluded to avoid double counting.

## ORACLE (Prompt 19)

| ID | Mechanism | Tier | Code | Tests |
|---|---|---|---|---|
| O-01 | OraclePredictionObject + PredictiveAssuranceCertificate (prediction reliability as an authority condition) | NOVEL | `cain/oracle/prediction.py`, `certificate.py` | `tests/test_oracle.py` |
| O-02 | World-model assurance engine (authority never exceeds world-model evidence) | NOVEL | `worldmodel.py` | `tests/test_oracle.py` |
| O-03 | Prediction-error → authority impact (confident wrong damages authority more) | NOVEL | `calibration.py` | `tests/test_oracle.py` |
| O-04 | Counterfactual authorization (machine-checkable + robustness → NARROW/DEFER/DENY) | NOVEL | `counterfactual.py` | `tests/test_oracle.py` |
| O-05 | Reality override (observed > predicted; untrustworthy observation does not override) | NOVEL | `reality.py` | `tests/test_oracle.py` |
| O-06 | Simulator admissibility (a simulator must not become trusted because it predicted) | NOVEL | `reality.py` | `tests/test_oracle.py` |
| O-07 | Prediction calibration tracker with overconfidence penalty | UNUSUAL | `calibration.py` | `tests/test_oracle.py` |
| O-08 | Predictive assurance certificate with recomputed admissibility + clean-room verifier | UNUSUAL | `certificate.py`, `cain-oracle-verify/` | `tests/test_oracle.py` |
| O-09 | Multi-model / evidence-independence for predictions | UNUSUAL | `certificate.py` | `tests/test_oracle.py` |
| O-10 | 30-category adversarial prediction lab + 14 mutations + P176–P190 | ENGINEERING | `lab.py`, `properties11.py` | `tests/test_oracle.py` |
| O-11 | 3 restriction-only ORACLE hosted stages + `/fabric/oracle` HTTP surface | INTEGRATION | `hosted_stages.py`, `platform-gateway/routers/oracle.py` | `tests/test_oracle.py` |

## ORACLE II — predictive-assurance hardening (Prompt 19b)

| ID | Mechanism | Tier | Code | Tests |
|---|---|---|---|---|
| O-12 | Multi-oracle disagreement engine: independence-root-weighted agreement (agreement is not truth; correlated predictors are not independent evidence) | NOVEL | `disagreement.py` | `tests/test_oracle.py` |
| O-13 | World-model evidence-independence graph for predictions with predictor-specific dependency roots (dataset/training_pipeline/simulator/sensor) and shared-root collapse | NOVEL | `independence.py` | `tests/test_oracle.py` |
| O-14 | Prediction-failure learning engine with a structural governance firewall (never silently increases authority; application requires approval; increases rejected) | NOVEL | `learning.py` | `tests/test_oracle.py` |
| O-15 | Predictive-assurance chaos engine: 17 fault classes with fail-closed verification | NOVEL | `chaos.py` | `tests/test_oracle.py` |
| O-16 | Consequence/uncertainty-driven assurance path selection (FAST/STANDARD/HIGH_ASSURANCE requirement sets) | UNUSUAL | `paths.py` | `tests/test_oracle.py` |
| O-17 | Governed prediction-failure record + clean-room verification extension | UNUSUAL | `learning.py`, `cain-oracle-verify/verify.py` | `tests/test_oracle.py` |
| O-18 | Evidence-root-collapse doctrine applied to predictor agreement (correlated agreement ceiling capped) | UNUSUAL | `disagreement.py`, `independence.py` | `tests/test_oracle.py` |
| O-19 | ORACLE live enforcement: 4 restriction-only stages installed by default (`default_stages_v19`) | INTEGRATION | `hosted_stages.py`, `cain/continuum/hosted_pipeline.py` | `tests/test_oracle.py` |
| O-20 | ORACLE-II lab: 7 new categories (37 total) + 10 new mutations (24 total) + P191–P210 | ENGINEERING | `lab.py`, `properties12.py` | `tests/test_oracle.py` |
| O-21 | Per-operation ORACLE latency benchmark (p50/p95/p99/throughput) + path model | ENGINEERING | `scripts/cain42_evolution/bench_oracle.py` | `artifacts/oracle/ORACLE_BENCH.json` |

## Value contribution
See `docs/ip/crucible_oracle/CRUCIBLE_ORACLE_VALUE_MODEL.md`, `artifacts/valuation/CAIN_ORACLE2_IP_VALUE_RECALC.md` and
`scripts/ip/recalculate_ip_value_v20.py`.

**Internal analytical scenario, NOT an appraisal.** No patent; physical SIMULATED; prediction heuristic.
