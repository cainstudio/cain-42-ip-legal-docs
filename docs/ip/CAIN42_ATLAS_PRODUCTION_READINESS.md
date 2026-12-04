# CAIN42 — ATLAS Production Readiness (Prompt 15)

Status vocabulary: IMPLEMENTED / TESTED / INTEGRATED / STAGED / LIVE / INDEPENDENTLY VERIFIED / EXPERIMENTAL /
SIMULATED / DESIGN / PARTIAL / NOT IMPLEMENTED. A status is never upgraded because code exists.

| Capability | Status | Evidence |
|---|---|---|
| Assurance ladder A0–A8 | IMPLEMENTED, TESTED | `cain/atlas/levels.py`; `tests/test_atlas.py` |
| Federated evidence + independence graph | IMPLEMENTED, TESTED, LIVE | `evidence.py`; `evidence_independence` stage |
| Negotiation protocol + bounded negotiator | IMPLEMENTED, TESTED, LIVE | `negotiation.py`; `federation_assurance` stage |
| Transaction-scoped assurance | IMPLEMENTED, TESTED, LIVE | `transaction.py`; `transaction_assurance` stage |
| Trust composition (typed, no score summing) | IMPLEMENTED, TESTED | `composition.py` |
| Federated assurance certificate + clean-room verifier | IMPLEMENTED, TESTED, LIVE | `certificate.py`; `cain-atlas-verify`; `federated_certificate` stage |
| Federated delegation proof | IMPLEMENTED, TESTED, LIVE | `delegation.py`; `federated_delegation` stage |
| Federated revocation network | IMPLEMENTED, TESTED, LIVE | `revocation.py`; `federated_revocation` stage |
| Continuous federated assurance (ARGUS) | IMPLEMENTED, TESTED, INTEGRATED | `continuous.py` |
| Counterparty registry (evidence-clamped) | IMPLEMENTED, TESTED | `registry.py` |
| Evidence-based reputation | IMPLEMENTED, TESTED | `reputation.py` |
| Agent risk evidence bundle | IMPLEMENTED, TESTED | `risk.py` |
| Machine economy | **SANDBOX** (no real rails) | `economy.py`; `machine_economy` stage |
| Physical AI federation | **SIMULATED** | `physical.py`; `physical_federation` stage |
| Trust handshake over HTTP/MCP/A2A | IMPLEMENTED, TESTED | `handshake.py`; `tests/test_atlas.py` |
| Durable cross-organization federation path | IMPLEMENTED, TESTED | `federation.py`; `tests/test_atlas_federation.py` (19 tests) |
| Signed anti-replay transport + peer responder over HTTP | IMPLEMENTED, TESTED | `federation.py`; `platform-gateway/routers/atlas.py`; HTTP round-trip test |
| Durable federation ledger (hash-chained, per-tenant) | IMPLEMENTED, TESTED | reuses `cain/legion/persistence.py`; crash-recovery test |
| Evidence-clamped assurance at the federation boundary | IMPLEMENTED, TESTED | `federation.py`; `test_declared_level_clamped_to_evidence` |
| 8 restriction-only hosted stages | **LIVE** (RESTRICTION_ONLY) | `hosted_stages.py`; 83/83 wire probes |
| Adversarial federation lab | IMPLEMENTED, TESTED | `cain/atlas/lab.py`; 100,000 cases, 0 violations |
| Clean-room federation-bundle verifier | IMPLEMENTED, TESTED | `cain-atlas-verify/verify.py federation`; valid accepted, tampered rejected |
| FAAP open protocol schemas | **DESIGN** | `CAIN42_ATLAS_PROTOCOL.md`; no adopters |
| Real cross-organization deployment with a third-party counterparty | **NOT IMPLEMENTED** (top blocker) | in-process + same-host HTTP only |
| Real financial settlement rails | **NOT IMPLEMENTED** | sandbox only |
| Hardware validation | **NOT IMPLEMENTED** | SIMULATED |
| Third-party security review | **NOT IMPLEMENTED** | none |

## Known limitations / blockers

1. The federation path runs in-process and over the local HTTP surface; there is no live external counterparty yet.
2. Federation objects are durable on the receiving/issuing side; there is no distributed consensus on federation state.
3. Machine economy is SANDBOX; physical federation is SIMULATED.
4. Same-project tests only; no third-party audit, SOC 2, or compliance certification.
5. No long-duration soak.
