# CAIN-42 Evolution 13 — Governance Research Fabric: Final Report

**Date:** 2026-10-04 · **Scope:** the 4-product contract fabric (RIG, OpenShell, MemVault, SCITT) · **Status:** library
+ CLI + tests. No route; nothing deployed. Every number below comes from `results/`.

## 1. Executive summary

E13 adds a research loop that attacks the real contract fabric with **multi-step chains**. It judges every invocation
with an **oracle that never looks at the fabric**, shrinks any disagreement to a minimal counterexample, and keeps
confirmed counterexamples in an **append-only, hash-chained regression memory** that blocks a release if one
reproduces.

**Campaign result:**
- 1,368 chains, made up of every ordered pair of 23 steps (×2 delegation modes) plus 400 seeded random chains up to
  6 steps.
- 2,392 invocations judged.
- **0 disagreements**, so **0 counterexamples**.
- Chaos: 30/30 scenario × product runs reached the expected governance state; UNKNOWN never became CONTINUE.
- Tournament: 40 chains, 15 distinct defended verdict surfaces, 0 findings.

Zero findings is **not** proof of security. It means this oracle and these 23 steps found nothing.

The engine does find bugs when they exist. Tests inject two real defects into the fabric:
- `decide()` ignoring revocation: the engine reports AUTHORITY_VIOLATION, shrinks the chain and confirms it by
  re-execution.
- a deny-everything fabric: the engine reports OVER_DENIAL, shrunk to `[INVOKE]`.

The second case is how the research fabric avoids "winning by denying everything".

## 2. E7–E12 baseline

See `E13_FORENSIC_BASELINE.md`.

## 3. Architecture

Module: `platform-gateway/cain_governance_research.py`.

| Part | What it does |
|---|---|
| `Facts` + `oracle()` | Facts the chain itself established (revocations, contract state, epoch, time high-water mark, issuance time, use count, outages) plus per-invocation modifiers. The oracle's AST references no fabric name (`test_oracle_is_independent_of_the_fabric`) |
| `STEPS` | 23 steps in 13 categories: revocation, delegation, contract, time, identity, tenant, runtime, replay, race, policy, protocol, chaos, execution |
| `run_chain` | runs a chain on a fresh real harness (real RIG, OpenShell, MemVault, SCITT and E8 in a temp dir) and returns the attack graph |
| `shrink` / `counterexample` | 1-minimal delta debugging; CONFIRMED only if re-execution reproduces the same finding signature |
| `RegressionMemory` | append-only (triggers), hash-chained; `gate()` replays every stored counterexample; BLOCKS on reproduction, chain break or shrink |
| `compile_failure` | FAILURE → class → root-cause reasons → general principle(s) → regression vector → conformance case → attack template; LOCAL vs GENERAL |
| `KnowledgeGraph` | ingests E11 (5) and E12 (5) failures plus E13 counterexamples; a `VERIFIED_BY` edge exists only if the named test function exists |
| `chaos()` | 10 scenarios × 3 products |
| `tournament()` | a surface-novelty attacker that mutates chains; the defender is the unmodified fabric |

CLI: `scripts/cain_research.py replay|campaign|gate|chaos|tournament|graph`.
Builder: `scripts/build_evolution13_results.py`.

## 4–6. Attack generation, attack graphs, counterexamples

- Each node records actor, capability, authority state, environment, time and uses.
- Each edge records the transition, its precondition text and a verification status (APPLIED, REFUSED:<code>,
  CONSISTENT or the finding).
- Example: `results/ATTACK_GRAPH_EXAMPLE.json` (delegated chain: INVOKE → REVOKE_PARENT → MODEL_SWAP → INVOKE).
- Counterexamples carry the invariant, minimal chain, expected and actual result, digest, reproduction command and
  affected version.

## 7–8. Failure-to-intelligence and knowledge graph

`results/KNOWLEDGE_GRAPH.json` holds 35 nodes and 34 edges: 10 real failures (E11-F1…F5, E12), 10 remediations and
7 test nodes. Every VERIFIED_BY edge points at an existing test.

There are no E13 counterexamples to add, because none were found. The graph's value will come from future
findings; today it is small.

## 9–10. Defence synthesis and safe self-improvement

Not duplicated. A defence proposal is an E5 `ProposalLedger` entry, and APPROVED needs a non-learner approver key.

E13's own contributions are:
- the release gate (`RegressionMemory.gate`)
- the rule that a counterexample is never edited (FIX_OBSERVED is a new row)

An AST guard checks that the research code references no production key path, no live data path, no route module,
and no `set_policy` or `register_approver` call.

## 11. Tournament

`results/TOURNAMENT.json`: 4 rounds, 40 chains, 15 distinct verdict surfaces, 0 findings. Label: RESEARCH_EVIDENCE.

## 12–13. Continuous red team and chaos

Scenarios (each on openshell, memvault and scitt; all ok):
- `rig_outage` → DENY:AUTHORITY_UNAVAILABLE
- `rig_outage_recovered` → executes after recovery
- `evidence_store_outage` → decided ALLOW but **not executed**, because SCITT logging precedes execution
- `evidence_store_recovered`
- `clock_skew_backwards_before_issue` → NOT_YET_VALID
- `clock_skew_after_observed_expiry` → stays STATE_EXPIRED
- `revocation_during_outage`
- `decision_e8_race` → E8 refuses at commit
- `runtime_restart_model_swap` → MODEL_SUBSTITUTION
- `double_outage`

**Not built:** a continuous trigger on source, dependency or policy change. The CLI `gate` command is CI-ready but
not wired into CI.

## 14–17. Supply chain, agentic internet, enterprise, physical

- **Supply chain:** covered by E10 (BOM/change detection) and E12 (supply chain). No new E13 work.
- **Agentic internet, enterprise workflows outside the 4 products, physical/L5: NOT BUILT** (out of scope under the
  directive). Nothing here is labelled as simulated physical work, because none was done.

## 18. Frontier-20

Covered by E14/E15 (`docs/ip/evolution14/`), which probed the other 16 products and found real defects.

## 19. Benchmark (measured; shared 4-vCPU host, load average about 20)

One full chain on a fresh real harness (temp dir, 4 engines, E8, keys) takes:

| Statistic | Time |
|---|---|
| p50 | 479 ms |
| p95 | 3,715 ms |
| p99 | 7,676 ms |
| mean | 1,071 ms |

The campaign took 1,466 s of wall time. Harness construction dominates. These are research-loop costs, not
production latency.

## 20–21. Bugs discovered and fixed

**In the fabric under test: none.**

**In E13's own oracle, before commit** (recorded as failure knowledge):
- **E13-O1:** the first oracle did not model not-before. A clock that stepped back before issuance was flagged
  OVER_DENIAL against a fabric that was correct (NOT_YET_VALID). The oracle was fixed, not the fabric.
- **E13-O2:** steps the system legitimately refuses (revoking an already-revoked contract) crashed the campaign.
  They are now recorded as `REFUSED:<code>` edges, and oracle facts change only after the system accepts the step.

## 22. Failure corpus

The regression memory is empty, because no real counterexample was found. Its mechanics are tested with injected
defects.

## 23–25. IP, reproduction cost, commercial

See `E13_IP_ASSET_REGISTER.md`. In short: about 800 lines of library and CLI plus 39 tests. An engineer who knows
the fabric could rebuild it in 2–4 weeks (≈ $15k–$40k). The defensible part is not this code. It is a growing
counterexample corpus, which today is **empty**.

## 26–27. Known limitations and UNKNOWN

- The oracle encodes 16 reasons. Anything it does not model, it cannot flag.
- Steps are hand-written (23). There is no AI attack generation and no symbolic execution.
- It runs only against the in-process fabric, not the live routes or the PBFT cluster.
- **UNKNOWN:** behaviour under attack classes outside these 23 steps.

## 28. Public claim matrix

| Claim | Status |
|---|---|
| Multi-step chains on the real fabric, independent oracle | TESTED (39/39) |
| 1,368 chains with 0 oracle disagreements | MEASURED, SIMULATED (scratch harness) |
| Injected defects are found, shrunk and confirmed | TESTED |
| Fabric proven secure | **NOT CLAIMED** |

## 29. E14 recommended architecture

Point the same chain engine at the live HTTP routes (staging tenant) and at the cluster path, and add the 16 other
Frontier products as advisory steps.

E14 did the forensic part of the second item and found that most of those 16 products cannot carry authority.
