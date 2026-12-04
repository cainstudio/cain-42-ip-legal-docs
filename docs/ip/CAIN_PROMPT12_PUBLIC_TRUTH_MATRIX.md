# CAIN PROMPT 12 — Public Truth Matrix

Every Prompt 12 claim classified. **NO** claim of AGI, L5, universal AI control, perfect safety/security, physical
deployment, customers, revenue, patents or third-party validation is made.

| Claim | Class | Evidence | Limitation |
|---|---|---|---|
| Per-agent evolution state is versioned and change-detected | PROVEN | `cain/dynasty/evolution.py`, `tests/test_dynasty.py` | software state only |
| A capability increase does not imply an authority increase | PROVEN | P56; `CapabilityDeltaEngine` | authority still explicit-grant only |
| Population authority is conserved within the mission envelope | PROVEN | P57; `PopulationAuthorityConservationProof`; 100k lab | software budgets |
| A clone does not automatically inherit full authority | PROVEN | P58; `AgentCloneCertificate` | derivation is manual |
| Delegation cannot amplify authority | PROVEN | P59; `DelegationDepthBudget` | — |
| Correlated evidence is not scored as independent | PROVEN | P62; `EvidenceIndependenceGraph` | provenance roots are declared inputs |
| A retrieval/mechanism change triggers authority impact | PROVEN | P60; `MemoryEvolutionGovernor` | — |
| World-model disagreement never authorizes | PROVEN | P66/P69; `WorldModelDisagreementEngine` | software models only |
| Quarantine cannot authorize execution | PROVEN | P68; `EvolutionQuarantine` | — |
| Rollback cannot bypass authorization | PROVEN | P67; `EvolutionRollbackEngine` | — |
| Population blast radius is computable | PROVEN | P70; `PopulationBlastRadius` | depends on supplied graph |
| 4 evolution/population stages enforce in the hosted MCP path | TESTED | `HOSTED_PIPELINE_DEPLOY_EVIDENCE.json` (44/44) | restriction-only; decision path only |
| 100,000 population attack cases → 0 false allows | TESTED | `cain/dynasty/lab.py` | deterministic corpus, same-project |
| 40/40 governance mutations killed | TESTED | `HOSTED_HARNESS_CACHE.json` | same-project tests |
| Online/parametric self-evolution (fast weights, TMEM) | DESIGN | boundary defined; no training implemented | not implemented |
| Physical embodiment governance | SIMULATED | `cain/dynasty/embodiment.py` | no hardware; SIMULATED only |
| Framework adapters for population spawning | DESIGN | — | not shipped |
| Third-party validation | UNVERIFIED | — | none exists |
| Patents / incorporation / customers / revenue | NONE | — | none exists |

**Rule:** an UNKNOWN or an ERROR never becomes an ALLOW or a TRUSTED. A SIMULATED subsystem is never described as
deployed.
