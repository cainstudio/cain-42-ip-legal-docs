# CAIN VIGIL — Production Readiness

Status vocabulary: IMPLEMENTED / TESTED / INTEGRATED / STAGED / LIVE / INDEPENDENTLY VERIFIED / EXPERIMENTAL /
SIMULATED / DESIGN / PARTIAL / NOT IMPLEMENTED.

| Capability | Status | Evidence |
|---|---|---|
| Viability state machine | IMPLEMENTED, TESTED | `cain/vigil/state.py` |
| Viability envelope | IMPLEMENTED, TESTED | `envelope.py` |
| Authority release engine | IMPLEMENTED, TESTED, LIVE | `release.py`; `vigil_authority_release` stage |
| Uncertainty / observability budgets | IMPLEMENTED, TESTED | `budgets.py` |
| Behavioral drift | IMPLEMENTED, TESTED | `drift.py` |
| World-state confidence | IMPLEMENTED, TESTED | `worldstate.py` |
| Predictive failure | **EXPERIMENTAL** | `predict.py` (heuristic forecast) |
| Containment | IMPLEMENTED, TESTED, LIVE | `containment.py`; `vigil_containment` stage |
| Fleet viability | IMPLEMENTED, TESTED | `population.py` |
| Physical viability | **SIMULATED** | `population.py`; `hardware=None` |
| 3 hosted stages | **LIVE** (RESTRICTION_ONLY) | `hosted_stages.py`; `default_stages_v17` |
| HTTP surface | IMPLEMENTED, TESTED | `platform-gateway/routers/vigil.py` |
| Formal properties | TESTED (15/15, self) | `properties9.py` |
| Mutations | TESTED (12/12 killed, self) | `lab.py` |
| Real physical system connected | **NOT IMPLEMENTED** | none |
| Third-party security review | **NOT IMPLEMENTED** | none |

## Known limitations / blockers
1. Prediction is a heuristic forecast; short histories are UNCERTAIN.
2. Physical AI is SIMULATED; no vehicle/drone/robot is connected.
3. No independent audit, SOC 2 or certification; same-project tests only.
4. No long-duration soak.

## Deployment stages
Default **OBSERVE** → SHADOW → RESTRICTION_ONLY (current) → ENFORCED. No silent enforcement; the VIGIL stages can
only add a refusal and abstain otherwise. Enforcement mode is fail-closed.
