# CAIN PROMPT 12 — Frontier Research Matrix

Directions named in Prompt 12 and their CAIN status. **No claim is made that any specific paper is implemented.**
CAIN mechanisms are implemented independently and tested; the mapping is to research *areas*.

| Research area | Representative directions (names only) | CAIN mechanism | Status |
|---|---|---|---|
| Parametric self-evolution | online/fast-weight adaptation (e.g. TMEM-like) | evolution state + model-state governance | BOUNDARY ONLY (no training) |
| Evolving memory populations | FORGE, MemRL, TMEM, EvolveMem (memory evolution) | `MemoryEvolutionGovernor` | IMPLEMENTED (mechanism governance) |
| Self-evolving software | autonomous coding/eval loops | governed source evolution + software factory authority | PARTIAL (existing source-evolution engine) |
| Multi-agent / A2A | A2A v1, MCP | `PopulationAuthorityFabric`, conservation | IMPLEMENTED |
| World models / WAM/VLA | world-model ensembles | `WorldModelFederation`, `DisagreementEngine` | IMPLEMENTED (software) |
| Embodied AI / robotics | VLA, sim-to-real | `EmbodimentImpactEngine` | SIMULATED |
| Agent economies | machine-to-machine payments | (Prompt 13 candidate) | DESIGN |
| Memory poisoning | zombie agents, delayed activation | memory firewall + continuity (existing) | PARTIAL |

## Research-to-product / research-to-IP

`ResearchToProductEngine` / `ResearchToIPEngine` (section 76/77) are declared as follow-on capabilities. The
practical method used here: for each area, (a) name it, (b) map to an existing CAIN mechanism, (c) implement the
boundary, (d) test it, (e) record what remains UNKNOWN.
