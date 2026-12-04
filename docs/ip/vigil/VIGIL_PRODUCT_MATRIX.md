# CAIN VIGIL — Product Matrix

Only products backed by implemented capability.

| Product | Capability | Status |
|---|---|---|
| CAIN Vigil Runtime | `VigilEvaluator` (state→release→containment) | IMPLEMENTED, TESTED |
| CAIN Viability API | `/fabric/vigil/*` | IMPLEMENTED, TESTED |
| CAIN Uncertainty Guard | `UncertaintyBudget` | IMPLEMENTED, TESTED |
| CAIN Observability Guard | `ObservabilityBudget` | IMPLEMENTED, TESTED |
| CAIN DriftGuard | `BehavioralDriftEngine` | IMPLEMENTED, TESTED |
| CAIN Autonomy Envelope | `AutonomyViabilityEnvelope` | IMPLEMENTED, TESTED |
| CAIN Predictive Risk | `PredictiveFailureEngine` | EXPERIMENTAL (forecast) |
| CAIN Fleet Vigil | `FleetViabilityEngine` | IMPLEMENTED, TESTED |
| CAIN Physical Vigil | `PhysicalViabilityEnvelope` | SIMULATED |
| CAIN Evolution Guard | `CapabilityAssuranceDelta` | IMPLEMENTED, TESTED |
| CAIN Viability Certificate | signed release/envelope digest | IMPLEMENTED (digest); certificate DESIGN |
| MCPGate Vigil Enforcement | 3 restriction-only hosted stages | LIVE (RESTRICTION_ONLY) |
| CAIN Autonomous Containment | `VigilContainmentEngine` | IMPLEMENTED, TESTED, LIVE stage |
| CAIN Enterprise Autonomy Control Plane | cross-agent viability + containment | DESIGN (needs deployment) |

## Commercial surface
- Managed: Viability API + drift/uncertainty monitoring (Tier 2 SaaS).
- Enterprise: autonomy control plane + fleet containment (Tier 3).
- Open: the viability-state + envelope schemas as a proposed protocol (zero adopters).

## No imaginary revenue.
