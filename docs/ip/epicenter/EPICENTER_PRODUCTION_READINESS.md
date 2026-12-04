# CAIN EPICENTER — Production Readiness

| Capability | Status | Evidence |
|---|---|---|
| Mission contract | IMPLEMENTED, TESTED | `contract.py` |
| Mission graph + state machine | IMPLEMENTED, TESTED | `graph.py` |
| Success predicates + false-completion defense | IMPLEMENTED, TESTED | `success.py` |
| Evidence sufficiency + claim graph + independence | IMPLEMENTED, TESTED | `evidence.py` |
| Mission drift + objective substitution | IMPLEMENTED, TESTED | `drift.py` |
| Governed replan + plan diff + budget + decay | IMPLEMENTED, TESTED | `plan.py` |
| Recovery contract + compensation | IMPLEMENTED, TESTED | `recovery.py` |
| Completion certificate | IMPLEMENTED, TESTED | `certificate.py` |
| Trajectory automaton + next-step risk | IMPLEMENTED, TESTED | `trajectory.py` |
| Multi-agent authority conservation | IMPLEMENTED, TESTED | `multiagent.py` |
| 3 hosted stages | **LIVE (RESTRICTION_ONLY)** — installed by default via `default_stages_v20` | `hosted_stages.py`; `install_hosted_pipeline` |
| Clean-room verifier | IMPLEMENTED, TESTED | `cain-mission-verify/verify.py` |
| Latency benchmark | MEASURED (local) | `artifacts/epicenter/EPICENTER_BENCH.json` |
| Real mission outcome reconciled with a real effect system | **PARTIAL** — over the hosted path; no external system |
| Real physical system | **NOT IMPLEMENTED** — SIMULATED | none |
| Third-party validation | **NOT IMPLEMENTED** | none |

## Known limitations / blockers
1. Mission reliability is not a guarantee; evidence sufficiency depends on real observer data.
2. No real physical system; physical AI missions are SIMULATED.
3. No third-party audit; same-project tests only.
4. Completion reconciliation over the hosted path is partial — no external effect system is wired.
5. EPICENTER composes govmission E38 (pre-production); the hosted mission stages are restriction-only.

## Deployment stages
OFF → OBSERVE → SHADOW → RESTRICTION_ONLY (current, installed by default) → ENFORCED. Selected by
`CAIN_HOSTED_PIPELINE_VERSION` (default `20`); `17`/`18`/`19` remain available for rollback. The mission stages can
only add a refusal and abstain otherwise. Consequence-critical execution defaults to fail-closed.
