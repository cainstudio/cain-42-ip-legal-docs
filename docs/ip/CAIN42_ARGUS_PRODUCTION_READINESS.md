# CAIN42 — ARGUS Production Readiness (Prompt 14)

Status vocabulary: IMPLEMENTED / TESTED / INTEGRATED / STAGED / LIVE / INDEPENDENTLY VERIFIED / EXPERIMENTAL /
SIMULATED / DESIGN / PARTIAL / NOT IMPLEMENTED. A status is never upgraded because code exists.

| Capability | Status | Evidence |
|---|---|---|
| ArgusAssuranceObject (signed, canonical) | IMPLEMENTED, TESTED | `cain/argus/assurance.py`; `tests/test_argus.py` |
| Behavioral authority envelope vs actual path | IMPLEMENTED, TESTED, LIVE | `envelope.py`; `behavioral_envelope` stage (wire probe) |
| Path-aware authority + composition invariance | IMPLEMENTED, TESTED | `path.py`; `tests/test_argus.py` |
| Continuous re-authorization engine | IMPLEMENTED, TESTED, LIVE | `reauthorization.py`; `continuous_reauthorization` stage |
| Autonomous assurance lease | IMPLEMENTED, TESTED, LIVE | `lease.py`; `assurance_lease` stage |
| Independent assurance verifier mesh | IMPLEMENTED, TESTED, LIVE | `verifier_mesh.py`; `independent_verification` stage |
| Memory-to-authority firewall | IMPLEMENTED, TESTED, LIVE | `memory_firewall.py`; `memory_authority` stage |
| Evolution → authority → assurance governance | IMPLEMENTED, TESTED, LIVE | `evolution.py`; `evolution_authority` stage |
| World-model assurance | IMPLEMENTED, TESTED, LIVE | `evolution.py`; `world_model_assurance` stage |
| Assurance certificate + clean-room verifier | IMPLEMENTED, TESTED, LIVE | `receipt.py`; `cain-argus-verify/verify.py`; `assurance_certificate` stage |
| Assurance state machine | IMPLEMENTED, TESTED | `state_machine.py` |
| Physical-AI assurance adapter | **SIMULATED** | `physical.py`; `physical_assurance` stage (no hardware) |
| Adversarial assurance lab (100k cases) | IMPLEMENTED, TESTED | `cain/argus/lab.py`; 100000 cases, 0 violations |
| 9 restriction-only hosted stages | **LIVE** (RESTRICTION_ONLY) | `hosted_stages.py`; 67/67 wire probes |
| Mutation coverage | TESTED | 13 ARGUS mutations killed; full suite from the hosted harness |
| CAAP open protocol schemas | **DESIGN** | `CAIN42_ARGUS_PROTOCOL.md` Part B; no adopters |
| Binding a customer's downstream execution | **NOT IMPLEMENTED** (top blocker) | decision path enforced; downstream not bound |
| Persistence of assurance state across restart | **PARTIAL** | decision ledger durable; lease/assurance cache not yet durable |
| Distributed assurance coordination | **PARTIAL** | reuses the existing distributed authority lab |
| Third-party security review | **NOT IMPLEMENTED** | none |
| Physical hardware validation | **NOT IMPLEMENTED** | none |

## Known limitations / blockers

1. The hosted stages bind the CAIN decision path, not a customer's downstream system.
2. Assurance/lease state is not yet persisted across a gateway restart; a caller replays the objects.
3. Physical adapters are SIMULATED; no hardware, no robot, no actuator was commanded.
4. Same-project tests only; no independent audit, no SOC 2, no compliance certification.
5. No long-duration soak yet.

## Deployment

Live deployment mode is **RESTRICTION_ONLY**: stages can only add a refusal and abstain on ordinary traffic.
Enforcement is never silently enabled; the ladder `OFF → OBSERVE → SHADOW → RESTRICTION_ONLY → ENFORCED →
PRODUCTION_CANARY → PRODUCTION` is explicit.
