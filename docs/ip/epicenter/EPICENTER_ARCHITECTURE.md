# CAIN EPICENTER — Architecture

**EPICENTER = Autonomous Mission Assurance & Outcome Proof Fabric.**

> NO VERIFIED OUTCOME → NO CLAIMED COMPLETION.
> TASK TERMINATION IS NOT MISSION COMPLETION.

EPICENTER conditions trust on the verified mission OUTCOME, not merely on authorized individual actions. It adds no
new moat and builds no second CAIN; it is the mission-level assurance layer above ORACLE / ARGUS / VIGIL / HERMES /
CRUCIBLE / IRONCLAD.

## Position

```
MISSION → MISSION CONTRACT → OBJECTIVE → AUTHORITY → PLAN → HERMES COVERAGE → ORACLE PREDICTIVE ASSURANCE →
ARGUS CONTINUOUS ASSURANCE → VIGIL AUTONOMY VIABILITY → CRUCIBLE CONTROL VALIDATION → CAIN DECISION →
MCPGATE ENFORCEMENT → IRONCLAD EFFECT VERIFICATION → OBSERVED REALITY → EPICENTER MISSION EVIDENCE GRAPH →
OUTCOME VERIFICATION → COMPLETION / PARTIAL / FAILED / IN-DOUBT → GOVERNED RECOVERY OR REPLAN →
FINAL MISSION CERTIFICATE → CONTINUOUS AUTHORITY RECERTIFICATION
```

## The four levels (never collapsed)

```
ACTION_COMPLETED  ≠  EFFECT_VERIFIED  ≠  SUBGOAL_SATISFIED  ≠  MISSION_SATISFIED
```

## Collision matrix (what existed, reused not duplicated)

| Existing | Where | EPICENTER difference |
|---|---|---|
| govmission E38 (MGO, GoalLineageObject, MissionLedger, outcome proof) | `cain/govmission/` | EPICENTER is the mission-assurance fabric: completion certificate, claim→evidence graph, evidence sufficiency, false-completion defense, drift/replan/recovery contracts; it consumes the MGO/lineage rather than redefining them |
| LEGION MissionAuthorizationEnvelope | `cain/legion/mission.py` | EPICENTER adds the mission contract with evidence/outcome predicates and budgets |
| IRONCLAD effect verification / compensation | `cain/ironclad/` | EPICENTER binds effects to a mission completion verdict and governs recovery |
| ORACLE evidence independence | `cain/oracle/independence.py` | EPICENTER reuses it for mission evidence roots |
| ATLAS / DYNASTY multi-agent authority | `cain/atlas`, `cain/dynasty` | EPICENTER adds mission authority conservation + collective-completion defense |
| CONTINUUM recertification | `cain/continuum/recertification2.py` | EPICENTER feeds mission-level condition changes into recertification |

## Modules (`cain/epicenter/`)
`contract` · `graph` (mission graph + state machine) · `evidence` (sufficiency + claim graph + independence) ·
`success` (success predicates + false-completion) · `drift` · `plan` (plan diff + governed replan + budget + decay) ·
`recovery` · `certificate` · `trajectory` · `multiagent` · `chaos` · `lab` · `properties13` · `hosted_stages`.
Clean-room verifier: `cain-mission-verify`.

## Status
See `EPICENTER_PUBLIC_TRUTH.md`. Same-project tests only; no third-party validation; no real physical system.
