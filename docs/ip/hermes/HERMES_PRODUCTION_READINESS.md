# CAIN HERMES — Production Readiness

Status vocabulary: IMPLEMENTED / TESTED / INTEGRATED / STAGED / LIVE / INDEPENDENTLY VERIFIED / EXPERIMENTAL /
SIMULATED / DESIGN / PARTIAL / NOT IMPLEMENTED.

| Capability | Status | Evidence |
|---|---|---|
| GovernanceSpec | IMPLEMENTED, TESTED | `cain/hermes/spec.py`; `tests/test_hermes.py` |
| Governance Compiler | IMPLEMENTED, TESTED | `cain/hermes/compiler.py` |
| Semantic preservation | IMPLEMENTED, TESTED, LIVE | `semantic.py`; `semantic_preservation` stage |
| Coverage proof + certificate | IMPLEMENTED, TESTED, LIVE | `coverage.py`; `governance_coverage` stage |
| Governance SBOM | IMPLEMENTED, TESTED | `sbom.py` |
| Governance drift | IMPLEMENTED, TESTED | `drift.py` |
| Enforcement integrity | IMPLEMENTED, TESTED, LIVE | `integrity.py`; `enforcement_integrity` stage |
| 3 hosted stages | **LIVE** (RESTRICTION_ONLY) | `hosted_stages.py`; `default_stages_v16` |
| HTTP surface | IMPLEMENTED, TESTED | `platform-gateway/routers/hermes.py` |
| Formal properties | TESTED (14/14, self) | `properties8.py` |
| Adversarial lab | TESTED (self) | `lab.py`; 31 categories |
| Kubernetes / cloud-IAM / OpenShell / DB adapters | **DESIGN / NOT IMPLEMENTED** | none |
| Real third-party enforcement target certified | **NOT IMPLEMENTED** | adapters lower to declared controls |
| Third-party security review | **NOT IMPLEMENTED** | none |

## Known limitations / blockers
1. Adapters lower to declared controls; HERMES cannot prove a target that ignores its control.
2. Coverage/integrity are proven over the hosted decision path and in-process adapters, not a real third-party system.
3. No independent audit, SOC 2 or compliance certification.
4. Same-project tests only.
5. No long-duration soak.

## Deployment stages
OFF → OBSERVE → SHADOW → RESTRICTION_ONLY (current) → ENFORCED → CANARY → PRODUCTION. No silent enforcement; the
HERMES stages can only add a refusal and abstain otherwise.
