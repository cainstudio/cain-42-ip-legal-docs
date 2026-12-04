# CAIN VIGIL — Multi-Agent Viability

`cain/vigil/population.py`, `FleetViabilityEngine`.

Population-level viability over a fleet of agents:

- **collective_authority** (sum), **authority_concentration** (max/total);
- **delegation_cascade_depth** and **authority_amplification** (child authority > parent);
- **correlated_failure** — agents sharing a root dependency (world model, memory, credential, tool, infrastructure);
- **correlated_uncertainty** — the same shared roots;
- **collective_drift** and **swarm_instability** (fraction of non-viable agents).

Agents sharing a compromised root are **correlated, not independent** (P154). A single non-viable agent raises swarm
instability (P155). Integrates conceptually with DYNASTY population governance and ATLAS federation.

## Status
IMPLEMENTED, TESTED.
