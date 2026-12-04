# CAIN42 — ARGUS Changelog (Prompt 14)

## 2026-10-11 — Prompt 14 (PROJECT ARGUS): continuous autonomous assurance

**AUTHORITY IS A LEASE, NOT A PERMISSION.**

Added `cain/argus/` (a real, tested continuous-assurance fabric) and wired 9 restriction-only stages into the live
hosted MCP path. ARGUS extends CAIN-42/MCPGate; it adds no new moat and builds no second CAIN.

New:
- `ArgusAssuranceObject` + deterministic `compute_assurance_state`, signed canonical record.
- `BehavioralAuthorityEnvelope` evaluated against the **actual** execution path.
- `ExecutionPathAssurance` (SHA-256 hash chaining, cumulative risk, composition invariance).
- `ContinuousReauthorizationEngine` + `AuthorityImpactSet` (CONTINUE/MONITOR/REAUTHORIZE/RESTRICT/HALT ladder).
- `AutonomousAssuranceLease` (agent cannot self-renew/self-certify; independent-evidence renewal).
- `AssuranceVerifierMesh` (structural independence; correlated/disagreeing/mutable-state verifiers never allow).
- `BehavioralDriftEngine` connected directly to authority.
- `MemoryAuthorityFirewall` (no laundering, amplification, or resurrection).
- `EvolutionAssuranceGovernor` + `world_model_assurance`.
- `PhysicalAssuranceAdapter` (**SIMULATED**).
- `AssuranceStateMachine` (monotonic with respect to revocation).
- Assurance Certificate + `cain-argus-verify` clean-room verifier.
- 20 formal properties A-P01..A-P20 (the prompt's P86-P105).
- 13 `MUT-ARGUS-*` governance mutations.
- ARGUS adversarial assurance lab: 36 categories, 100,000 deterministic cases, 0 violations.
- 9 restriction-only hosted stages + `/fabric/argus` HTTP surface.

Verified:
- Full hosted pipeline: **67/67** wire probes.
- Property suite: **117/117** (P1-P20, P41-P55, LEGION, P56-P82, E-P01-E-P15, A-P01-A-P20).
- ARGUS mutations: **13/13 killed**; the hosted harness reports the full-suite total.
- Adversarial lab: **100,000/100,000** blocked, 0 violations.

IP:
- New evidence-backed maximum standalone IP base **≈ $3,206,100** (range ≈ $1,330,000 – $5,923,000); 20 new ARGUS
  families. Internal analytical scenario; not an appraisal; no patent filed; pre-revenue; SIMULATED physical.

Limits:
- The stages bind the CAIN decision path, not a customer's downstream system.
- Assurance/lease state is replayed per call (not yet durable across restart).
- No third-party review; no hardware.
