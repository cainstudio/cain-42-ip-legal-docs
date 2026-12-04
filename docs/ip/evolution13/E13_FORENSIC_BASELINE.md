# CAIN-42 Evolution 13 — Forensic Baseline

**Date:** 2026-10-04. **Scope:** the 4-product contract fabric, per the 30-day directive. **Method:** code and tests, read
directly. Earlier reports were not relied on.

## What already existed (reused, not rebuilt)

| Capability E13 asks for | Existing implementation | Gap |
|---|---|---|
| Attack generation | E5 `cain_governance_learning.AdversarialGenerator`: about 25 single-step mutation operators on `decide()` inputs and requests, with an independent `oracle_permits` | single-step only; mutates decide() arguments, not the live object graph (RIG, time, tenant, outages, decision-to-E8 races) |
| Failure compiler | E5 `FailureCompiler`; E11/E12 failure-knowledge files | per-evolution prose and JSON; no shared graph; no link from a failure to its regression test |
| Safe self-improvement | E5 proposal lifecycle PROPOSED → SIMULATED → ADVERSARIAL_TESTED → REGRESSION_ATTACHED → APPROVED (needs a registered approver key that is not the learner's) → CANARY → PROMOTED; `EVALUATION_SHRUNK` guard | none for E13's purpose; **E13 does not add a second lifecycle** |
| Differential testing | E4 `cain_governance_differential` | — |
| Conformance | E12, 26 vectors on the real fabric | each vector is one scenario; nothing composes steps |
| Chaos | E12 `v_fail_closed` (RIG down) only | no evidence-store outage, recovery, clock skew or combined faults |
| Regression memory | E5 receipts pin the operator set and vector count | no store of counterexamples that is replayed at release |

## What E13 had to add

1. Multi-step chains on the **live** fabric, judged at every invocation by an oracle that is independent of the
   fabric.
2. Minimal, reproducible counterexamples.
3. An append-only regression memory with a release gate.
4. One knowledge graph across E11, E12 and E13 failures.
5. Dependency chaos on all 3 products.
6. An attacker/defender tournament.

## Out of scope (not built, stated rather than simulated)

- Physical/L5 simulations (Phase 20).
- The agentic-internet lab (Phase 17).
- Enterprise workflow chains outside the 4 products (Phase 19).
- AI-model attack generation (Phase 12; the generator is seeded and deterministic, and no model is involved).
- Responsible-disclosure automation (Phase 23).
- A cross-customer network effect (Phase 28; no customers yet).
