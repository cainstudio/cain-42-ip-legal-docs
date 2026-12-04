# CAIN CONVERGENCE — Architecture

**CONVERGENCE = Autonomous Production Change Assurance & Evidence-Gated Control Fabric.**

> NO VERIFIED CHANGE OUTCOME → NO AUTONOMOUS PROMOTION.
> ROLLBACK CLAIM ≠ ROLLBACK PROOF; SIMULATED SUCCESS ≠ PRODUCTION SUCCESS.

CONVERGENCE unifies the autonomous change lifecycle and makes **promotion itself evidence-gated**. It adds no new moat
and builds no second CAIN; it is the production-change layer above AUTHORITY/HERMES/ORACLE/ARGUS/VIGIL/CRUCIBLE
(governance), IRONCLAD (effects), REALITY (external truth), CAUSALITY (attribution) and EPICENTER (outcome).

## Position

```
AGENT → IDENTITY → MISSION → AUTHORITY → HERMES → ORACLE → ARGUS → VIGIL → CRUCIBLE → CONVERGENCE → CHANGE CONTRACT →
PROGRESSIVE AUTHORITY → MCPGATE → IRONCLAD → REAL EXTERNAL SYSTEM → REALITY → CAUSALITY → EPICENTER →
EVIDENCE-GATED PROMOTION → VERIFIED ROLLBACK → CLEAN-ROOM VERIFICATION → EVIDENCE → RECERTIFICATION
```

## Collision matrix (reused, not duplicated)

| Existing | Where | CONVERGENCE difference |
|---|---|---|
| IRONCLAD effect + compensation | `cain/ironclad/` | CONVERGENCE adds rollback **proof** (7 states, externally verified restoration) |
| EPICENTER mission verdict | `cain/epicenter/` | CONVERGENCE makes **promotion** evidence-gated with a change certificate |
| REALITY | `cain/reality/` | reused for change effect verification |
| CAUSALITY | `cain/causality/` | reused for causal promotion |
| CONTINUUM recertification | `cain/continuum/` | CONVERGENCE binds change fingerprint → recertification |
| Argo/Flagger/GitOps (external) | n/a | CONVERGENCE adds an authority+effect+reality+causality+outcome gate **above** rollout, not a replacement |

## Modules (`cain/convergence/`)
`objects` (contract + fingerprint) · `risk` (R0–R6) · `authority` (progressive release) · `gates` (preconditions +
world-model admissibility) · `canary` · `promotion` (evidence-gated) · `rollback` (verified) · `experience`
(experience/probing) · `collusion` · `certificate` · `adapters` (PostgreSQL/Git/HTTP/Kubernetes) · `chaos` · `lab` ·
`properties16` · `hosted_stages`. Clean-room verifier: `cain-convergence-verify`.

## Status
See `CONVERGENCE_PUBLIC_TRUTH.md`. Real PostgreSQL + Git + HTTP; Kubernetes adapter present but not executed (no
cluster); bounded soak; same-project tests only; no third-party validation.
