# CAIN-42 SUPERIOR AI AGENTIC MESH — Architecture

**Invariant:** *AUTHORITY IS A LEASE THAT ONLY EVIDENCE RENEWS; EVERY CLUSTER MAY ONLY RESTRICT; NO CLUSTER MAY GRANT.*

The mesh is one fail-closed authority-and-evidence spine, not a set of standalone products. It adds no new moat; each
cluster extends an existing one.

| Cluster | Extends | What it enforces |
|---|---|---|
| **ANCESTRY** | Moat 2 (Security-Context Continuity) | Delegation-chain integrity with monotone authority attenuation on every dimension; detects authority widening / laundering through a trusted intermediary. |
| **BASIS** | Moat 5 (Predictive Trust & Blast Radius) | Blast-radius bounding, reversibility containment (REVERSIBLE/COMPENSABLE/IRREVERSIBLE/UNKNOWN), duplicate-execution guard. |
| **PRAXIS** | Moat 2 (Security-Context Continuity) | Control-plane authority transfer: no control-plane authority without an approval bound to the exact change fingerprint. |
| **MNEMOSYNE** | Moat 1 (Trust State) | Governed-memory write-path provenance: digest binding, provenance chain, corroboration-gated VERIFIED elevation. |
| **LUMEN** | Moat 4 (Provenance & Attestation) | Normative observability overlay: standard `gen_ai.*` + `cain.*` authority/effect/outcome, verifiable offline. |
| **MESH** | the spine | Restriction-only monotone composition; any non-restriction signal fails closed to RESTRICT. |

**Flows.** Authority flows inward/downward (identity → ANCESTRY → MNEMOSYNE/PRAXIS → BASIS → CAIN decision → MCPGate).
Evidence flows outward/upward (effect → independent observation → CAUSALITY/REALITY → LUMEN → certificate).

**Why it is more than the sum.** A competitor can copy any one cluster, but copying the invariant means adopting
fail-closed composition, which breaks visibility-first business models. A compromised or silenced cluster can narrow
authority but can never widen it.

**Evidence.** 25/25 formal properties (P341–P365); 100,000/100,000 adversarial cases (false-allow = 0); 32/32 mutations;
25/25 chaos; a REAL PostgreSQL + Kubernetes experiment (success NO_RESTRICTION and failure DENY), clean-room verified by
`cain-mesh-verify` (zero CAIN imports); 5 restriction-only stages live by default (`default_stages_v24`).
