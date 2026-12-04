# CAIN-42 Evolution 12: Forensic Baseline

**Date:** 2026-10-04 · **Session:** -78 · **Scope:** the 4-product contract fabric (RIG, OpenShell, MemVault, SCITT).
This scope follows the owner's 30-day directive of 2026-10-04 (income work on these 4 products only).
**Method:** read the code and run it. Earlier reports were not trusted.

## 1. Coordination at the start

| Work | Owner | State at baseline |
|---|---|---|
| E7 (formal assurance), E8 (compiler), E9 (package runtime) | session -2b | committed 8fd9a82, cc39e00, bcbfc49; bundles 9b839c3 |
| E10 + E10-final (attestation, store integrity) | session -ff | E10 2c2b451; E10-final in progress at the baseline, committed later as 7a75b62 |
| E11 (external trust roots) | claimed by -6c | no files exist; -6c is not running |
| E12 | this session | new files only; E7–E10 modules used read-only |

## 2. What already existed (reused, not rebuilt)

| E12 phase | Existing primitive | Where | What E12 adds |
|---|---|---|---|
| 1 IR | `cain.gov.ir/1`: IDENTIFY, AUTHORITY(rig), CONSTRAIN, PIN, LEASE, RISK_CEILING, REQUIRE_EVIDENCE, COMMIT(E8) | `cain_governance_compiler.build_ir` | an envelope (provenance, tenant, scope, validity, lifecycle, authority semantics), a semantic digest, an object-coverage table |
| 2 compiler | strict source → AST → meet → IR → optimizer (differentially checked) → lowered fabric kwargs | `cain_governance_compiler` | an adapter interface; two new input formats (contract lift, external IAM subset) that translate **into CAIN source**, so E8 compiles every input |
| 3 diff | `diff_packages` (5 classes), `ir_leq`; E4 decision differential; contract `diff_contracts` | E8, E4, fabric | the 8-class semantic diff requested, cross-checked against `ir_leq` (disagreement → UNKNOWN), translation vs change blocking modes |
| 4 monotonicity | `monotonicity_report` (source→IR→opt→lowered→contract) and z3 operator lemmas | `cain_governance_lattice` (E9) | monotonicity of **translations from other formats**: differential against an independent reference semantics |
| 7 conformance | `cainstudio conform`: 32 black-box HTTP checks against a deployment | SDK 0.6.0 `conformance.py` | a library-level semantic suite on the real fabric, a signed result model, an append-only log, replay; SDK reports are imported, not duplicated |
| 10 differential | E4 replays decisions under two governance versions | `cain_governance_differential` | result-vs-result (runtime A/B), model A/B |
| 12 execution binding | `cain.contract.execution_binding.v1`: contract, identity, authority, capability, policy, risk, action, resource, environment, model, tenant, epoch, nonce, expiration, revocation digests; re-derived live at E8 | fabric | a verifier for the chain receipt → binding → fingerprint → `gov_ir` annotation → verified package |
| 15 supply chain | E10 BOM, `code_components`, `detect_code_changes`, `impact` | `cain_governance_attestation` | a graph across agents, models, tools, policies, contracts, packages, code and dependencies, with downstream impact |
| 20 clean room | 4 zero-import verifiers (contract, govc, govreg, attestation) | `scripts/*_verify_offline.py` | a 5th for E12 artifacts, with the same isolation tests |

Prior IR-like code outside the gateway: `cain45/l5` has `GovernancePolicyCompiler` (E13) and `UniversalPolicyCompiler`
(E25). Both are library-only and unreachable from the gateway (E8 forensic). **E12 does not consolidate them.**
They are not on any live path, and merging them is a post-window task. The canonical IR is E8's.

## 3. Execution paths (measured by reading handlers)

| Path | Chain present | Status |
|---|---|---|
| `POST /fabric/contracts/invoke`, `/invoke-exec` | identity, authority, capability, policy, contract, package (at PROTECTED), E8, execution, evidence | ENFORCED |
| `POST /fabric/openshell/execute-sandboxed` | API key, OpenShell sandbox policy | BYPASSABLE at OBSERVATION/MONITORING |
| `POST /fabric/memvault/inspect-write`, `/search` | API key, MemVault detector | BYPASSABLE at OBSERVATION/MONITORING |
| `POST /fabric/scitt/register-statement` | API key, append-only log | BYPASSABLE at OBSERVATION/MONITORING |
| MCP (`cain/mcp_proxy.py`, MCPGate) | its own guard (default deny) | not connected to contracts or E8 |

## 4. Findings during the baseline

| ID | Finding | Severity | Disposition |
|---|---|---|---|
| **E12-F1** | E9's PROTECTED / HIGH_ASSURANCE boundary modes were read only on the contract path. The direct product routes never consulted them, so a tenant key could execute at a "PROTECTED" boundary with no package, contract or E8 commit. Latent: E9 was not deployed. | High (latent) | Reported to -2b, who fixed it as **E9-F7 in fae8d13**: the direct routes return 403 BOUNDARY_PROTECTED and fail closed on an unreadable mode store. |
| **E12-F3** | E8 compiles an exec policy with no conditions and no pin (risk class high), but the fabric's `validate_body` refuses such a contract at issue (RISK_LIMIT). A package can verify, publish and activate, yet never issue. | Low (fails closed) | Reported to -2b (compiler owner). E12's build has an ISSUABLE stage, so such a package is never VERIFIED. |

## 5. UNKNOWN at baseline

- Whether the live gateway runs E9: the `/fabric/contracts/packages/boundary` route returned 404 at 12:38Z (not deployed).
- Multi-host behavior of the package registry: four SQLite replicas on one host (E9 §7).
- Model identity is the RIG `runtime_digest`, which the agent declares at registration. It is not attested.
