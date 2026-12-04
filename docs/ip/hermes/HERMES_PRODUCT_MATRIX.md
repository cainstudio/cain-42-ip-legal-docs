# CAIN HERMES — Product Matrix

Only products backed by actual implemented capability are listed. Status is never upgraded because a doc exists.

| Product | Capability | Status |
|---|---|---|
| CAIN Governance Compiler | `GovernanceCompiler.compile` → plan + coverage + verification | IMPLEMENTED, TESTED |
| CAIN Coverage | `CoverageGraph` / `CoverageProof` / `CoverageCertificate` + verifier | IMPLEMENTED, TESTED, LIVE stage |
| CAIN Semantic Preservation | `SemanticPreservationEngine` | IMPLEMENTED, TESTED, LIVE stage |
| CAIN Governance SBOM | `GovernanceSBOM` + impact sets | IMPLEMENTED, TESTED |
| CAIN Drift | `GovernanceDriftEngine` + response ladder | IMPLEMENTED, TESTED |
| CAIN Enforcement Integrity | `EnforcementIntegrityEngine` | IMPLEMENTED, TESTED, LIVE stage |
| CAIN Governance API | `/fabric/hermes/*` | IMPLEMENTED, TESTED |
| MCPGate Governance Enforcement | 3 restriction-only hosted stages in the live MCP path | LIVE (RESTRICTION_ONLY) |
| CAIN Governance Certificates | signed coverage certificate, recomputed verification | IMPLEMENTED, TESTED |
| CAIN Conformance | existing conformance harness (reused) | EXISTING (not HERMES) |
| CAIN Autonomous Compliance | statutory compliance engine (existing) | EXISTING (not HERMES) |
| CAIN Enterprise Governance Control Plane | cross-org + coverage + drift | DESIGN (needs deployment + third-party validation) |

## Commercial surface
- Managed: Governance API + coverage certificates (Tier 2 SaaS).
- Enterprise: on-prem governance control plane + enforcement-integrity monitoring.
- Open: the GovernanceSpec and coverage-proof schemas as a proposed protocol (zero adopters today).
