# CAIN-42 Evolution 7: Formal Governance Assurance for the Contract Fabric

**Date:** 2026-10-04 · **Session:** -2b · **Status:** PRE-PRODUCTION tooling (offline checks plus a CI gate; nothing
new is routed or deployed)

## 1. Scope, and why it is narrower than the prompt

The owner's 30-day directive (2026-10-04 to 2026-11-03) allows work only on RIG, OpenShell, SCITT and MemVault.
Evolution 7 is therefore applied to the **governance contract fabric** that binds those four products
(`cain_governance_contract.py`), and to the **RIG delegation rules** the fabric relies on.

Not re-audited, and so not claimed:
- E1–E6 history beyond what the fabric touches
- the other 16 Frontier-20 products
- the PBFT cluster
- the three sites, the SDK and the CLI

The baseline lists them as `NOT_ASSESSED` (`EVOLUTION_7_BASELINE.json`).

The peer session -6c built E4, an *empirical* differential: it replays signed historical receipts under a candidate
`decide()` loaded from a git ref (`cain_governance_differential.py`, e06de67). E7 does not duplicate it. E7's checks
are *symbolic and exhaustive*, and the two are complementary.

## 2. What was built

| Component | File | What it does |
|---|---|---|
| Ordered-guard model of `decide()` | `platform-gateway/cain_contract_assurance.py` (`model_decide`, `DIMENSIONS`) | The specification: 12 fault dimensions; the first failing guard names the reason |
| Realizer | same (`DecideRealizer`) | Turns any lattice point into concrete inputs: a real contract from a real fabric over a real RIG chain (root → alice), with real Ed25519 invocations. Nothing is mocked |
| Conformance checker + counterexample minimizer | same (`check_decide_conformance`, `minimize_vector`) | Runs model, production `decide()` and the clean-room verifier `_decide()` at every point. Any disagreement is minimized by delta-debugging to the smallest fault set |
| Lifecycle model checker | same (`check_lifecycle`) | Explicit-state check of the live `TRANSITIONS` table |
| Attenuation proof | same (`z3_attenuation_proof`, `bounded_attenuation_check`, `z3_encoding_matches_python`) | SMT proof over the theory of strings, a bounded exhaustive check of the real functions, and a differential check of the z3 encoding against the Python |
| Temporal trace checker | same (`run_trace_checks`) | Random operation sequences against a real fabric (real RIG, OpenShell, MemVault and SCITT engines in a temp dir), with T1–T8 checked on the recorded log |
| Assurance artifacts + graph | same (`make_artifact`, `check_artifact`, `propagate`, `meta_invariants`) | Each result is bound to sha256 digests of the sources it depends on, plus tool versions. `VALID / STALE / FAILED / TAMPERED`; dependants read `DEGRADED` |
| CI gate | `scripts/contract_assurance_check.py` | `run` writes `results/`; `check` exits 2 when any artifact is no longer valid for the code on disk |
| Tests | `tests/test_contract_assurance.py` | 64 tests, including tests *of the checkers* (mutants) and replay of the counterexample corpus |

## 3. Results (all measured this session; raw output in `results/`)

### 3.1 `decide()` conformance: exhaustive over the abstraction

- **Lattice:** 12 dimensions, 435,456 points
  - tenant, state, time window, uses, epoch
  - 9 snapshot conditions: RIG outage, unknown agent, subject mismatch, chain mismatch, revoked ancestor, identity
    substitution, model substitution in the snapshot, ancestor scope narrowed
  - runtime model, environment, policy (unavailable/drift)
  - 6 request conditions, 7 invocation conditions (missing, mismatch, stale, malformed nonce, bad signature, replay)
  - quorum
- **Result:** exactly **1 ALLOW** (the no-fault point). Production `decide()`, the clean-room verifier and the model
  agree on **435,456 / 435,456** points. Runtime 171–569 s over two full runs (varies with host load).
- **The checker was tested against itself.** Eight deliberately broken `decide()` variants (mutants) were run through
  it:
  - replay check removed
  - policy fails open on UNAVAILABLE
  - revoked ancestor ignored
  - quorum fails open
  - tenant bypass
  - epoch ignored
  - RIG outage fails open
  - argv0 condition skipped

  Every one was caught and minimized to its single-fault vector, where the mutant returned ALLOW.
- A first version sampled the lattice at random and **missed** the replay mutant: a lone fail-open guard only shows
  when nothing else denies first. The sampled mode now always includes every 1- and 2-fault point. This is recorded
  because it is exactly the kind of false assurance the evolution exists to prevent.
- **Not proved:** behavior on inputs outside the lattice (other strings, other request shapes). The fuzz and attack
  suites from E1–E5 remain the evidence there. **Assurance level 3 (PROPERTY_VERIFIED)**, not 5.

### 3.2 Lifecycle: explicit-state model check (level 4, FORMALLY_MODELED)

The live table (12 states, 22 edges) was checked for 9 properties:

| Property | Result |
|---|---|
| table closed | holds |
| terminals are sinks | holds |
| acyclic (every run terminates; the longest run is 5 transitions) | holds |
| no live deadlock | holds |
| ACTIVE is reachable only through PROPOSED → VALIDATED → AUTHORIZED | holds |
| only AUTHORIZED enters ACTIVE | holds |
| nothing re-enters DRAFT | holds |
| **REVOKED is legal from every live state ("revocation never optional")** | holds |

Seven mutated tables were each caught by the property they break: resurrection, skipping authorize, optional
revocation, cycle, back-to-draft, undeclared state, deadlock.

**Not proved:** that every code path goes through `_transition()`. The trace checker (§3.4) is the evidence for that,
and it is testing, not proof.

### 3.3 Delegation scope attenuation: SMT proof (level 5, FORMALLY_VERIFIED, with one stated lemma)

**Property.** For all strings `child`, `parent`, `res`:

> `_scope_within(child, parent) ∧ _within(res, child) ⇒ _within(res, parent)`

where scopes are as RIG stores them (non-empty, no trailing `/` unless exactly `/`, or `*`) and `res` contains no `*`.
By induction over hops, the property holds for delegation chains of any depth.

**Proof.** 13 z3 queries, all **UNSAT**:
- 3 lemmas:
  - `L1b`
  - `L1a'`
  - `PW`: prefix ⇔ concatenation witness
- 10 shape cases. The concrete/concrete case is split with explicit prefix witnesses.

**Assumed, not proved by SMT:** `L1a''`, "a non-empty string of only `/` ends in `/`". This is the definition of
`str.rstrip`, and z3's regex reasoning times out on it. Its use is covered by:
- the bounded check: all normalized scopes up to length 5 over `{a,b,/,*,.}` (3,066 scopes, 18,912 accepted pairs)
  against all 3,923 resources up to length 6, run on the real functions, with 0 violations
- the encoding differential: z3 formulas evaluated on 300 random strings, all equal to the Python

**Real finding, CX-E7-001.** With the normalization precondition dropped, z3 found the counterexample
`child="C///"`, `parent="C//*"`, `res="C/KR"`: `_scope_within` alone accepts the delegation, but the child covers a
resource the parent does not.
- Production is **not** vulnerable: `register_agent()` normalizes `C///` to `C` *before* the check, and `C` is refused.
- The normalization step is therefore a **load-bearing security precondition**, not cosmetics. A future refactor that
  calls `_scope_within` on raw input would reopen it.
- It is now documented in code and pinned by a regression test against the real engine.

### 3.4 Temporal trace properties (level 2, testing)

8 seeded runs of 80 random operations each against a real fabric:
- issue, invoke, replay, revoke, abort
- clock advance, including past expiry
- revocation of the RIG root halfway through

Properties checked on the recorded transition log and receipts:

| ID | Property |
|---|---|
| T1 | every logged edge is legal |
| T2 | ALLOW only from ACTIVE |
| T3 | no ALLOW after a terminal state |
| T4 | ALLOWs ≤ max_uses |
| T5 | no ALLOW after any ancestor's RIG revocation |
| T6 | every invoke() produced exactly one decision receipt |
| T7 | no replayed nonce is ALLOWed |
| T8 | the transition hash chain is intact |

Totals: 292 invokes, 43 ALLOWs, 0 violations (`results/results.json`). A mutant fabric that ignores revoked RIG ancestors is caught by T5.

### 3.5 Assurance artifacts

Each artifact records:
- the method, and a level no higher than that method's ceiling (meta-invariant M1)
- `valid_from` / `valid_until`
- sha256 of each dependency source: `cain_governance_contract.py`, `cain_rig_identity.py`, the clean-room verifier,
  this module
- tool versions (Python, z3, cryptography)

`check` recomputes the digests. Editing `decide()` turns every dependent artifact `STALE`, and the graph marks
`AUTHORIZATION_DECISION` / `REVOCATION_NEVER_OPTIONAL` as `DEGRADED`. A tampered artifact reads `TAMPERED`. No artifact
lists itself as a dependency (meta-invariant M3), and no result reaches level 7 (that needs an outside party).

### 3.6 Bugs found in my own harness during the session (fixed before any result was recorded)

- T8 read the wrong key from `verify_transition_chain()`: `ok` instead of `intact`. It reported false violations
  until fixed.
- Random sampling missed the lone-replay mutant (§3.1).
- A badly written mutant substituted a snapshot from a different realizer, which failed closed for an unrelated
  reason and made the mutant look "uncaught". Rewritten as a true fail-open-on-outage mutant.

## 4. Threat model and security model (for this layer)

**What the layer protects against:**
- Silent regressions in `decide()` that open a fail-open path: a removed guard, a reordered check, an exception that
  turns into ALLOW
- Lifecycle-table edits that allow resurrection or skip authorization
- RIG delegation that widens authority
- Stale assurance: a "verified" claim that outlives the code it was computed on

**Trust assumptions:**
- z3 is correct (version recorded)
- The realizer realizes each fault as named. This is cross-checked by the clean-room verifier agreeing at every point,
  and by single-fault tests asserting each fault's own reason.
- The Python runtime matches the recorded version

**Out of scope:**
- the E8 commit boundary and the E3 forecast gate (neither is modeled)
- distributed revocation and quorum (in-process only; not deployed)
- route-level tenant isolation
- side channels
- key compromise

**Meta-invariants enforced in code:**

| ID | Invariant |
|---|---|
| M1 | no level above the method's ceiling |
| M2 | a failed result has level 0 |
| M3 | no self-dependency |
| M4 | the module never references live data paths |

AI-generated proofs are not used. Every claim here is checked by z3, by enumeration or by execution.

## 5. Assurance matrix for the four products

| Product path | decide() / lifecycle | Delegation | Revocation | Classification |
|---|---|---|---|---|
| RIG | n/a | FORMALLY_VERIFIED (scope attenuation, modulo L1a'') | PROPERTY_VERIFIED in decide(); trace-tested | **FORMALLY_MODELED** (scopes); actions, TTL and audit chain TEST_ASSURED |
| OpenShell via contracts | PROPERTY_VERIFIED (lattice uses an exec contract) | inherited | inherited | **PROPERTY_VERIFIED** at the decision layer; sandbox confinement TEST_ASSURED only |
| MemVault via contracts | trace-tested (memory_write contracts) | inherited | trace-tested | **TEST_ASSURED** (decide() itself is kind-independent up to request validation; the lattice exercises exec only) |
| SCITT via contracts | not exercised by E7 | inherited | n/a | **TEST_ASSURED** (E1–E3 suites) |
| Other 16 Frontier products | — | — | — | **NOT_ASSESSED** |

## 6. Reproduction difficulty and IP (honest)

- **Size.** This evolution is about 935 lines of module code, 380 lines of tests and 110 lines of CI script.
- **Effort to reproduce *this layer*.** An engineer comfortable with z3 and property-based testing, given the
  existing fabric, would plausibly need **1–2 engineer-weeks**. The hard-won parts:
  - the realizer, because every fault must be realized on real signed inputs without breaking the other guards
  - the proof decomposition, because the naive SMT query returns UNKNOWN; finding the lemma and witness split took
    several iterations, all logged above
- **Where the real reproduction cost sits.** The fabric itself (E1–E3) plus the RIG/SCITT/MemVault engines. E7 raises
  the cost of reproducing them *with equal assurance*, but on its own it is not a large asset.
- **Replacement-cost delta from E7, by the same method as `docs/ip/CAIN_IP_VALUE_MODEL.md`:**
  - **Low** $8k: 1 engineer-week
  - **Base** $15k: 2 engineer-weeks
  - **High** $30k: 4 engineer-weeks, including re-deriving the proof decomposition
- **Not claimed:** any valuation or market-size figure.
- **Patent candidate (weak to moderate).** "Exhaustive fault-lattice conformance of a governance decision function
  against an ordered-guard specification, cross-checked by an independent clean-room re-implementation, with
  code-digest-bound assurance artifacts that degrade through a dependency graph." Prior art in model-based testing
  and combinatorial testing is extensive. Novelty risk is HIGH, and it is better kept as a trade secret plus
  published method.
- **Proprietary corpus.** `EVOLUTION_7_COUNTEREXAMPLE_CORPUS.json` has 10 entries:
  - 1 SMT-found property counterexample (CX-E7-001)
  - 8 mutant-derived minimal vectors (synthetic, marked `historical_event: false`)
  - 1 historical defect (E5-F2, fixed in 10688f7)

  All are replayed by the test suite.

## 7. Commercial reading (what this evidence supports)

- **CAIN Governance CI.** `contract_assurance_check.py run|check` is a working, if narrow, CI gate. A buyer-facing
  version needs the gate to accept a *customer's* contract templates and policies, not only CAIN's fabric code. That
  is not built.
  - Buyer: platform/security teams shipping agents that must show change control to auditors.
  - Alternatives: OPA conftest, Cedar's analyzer (SMT over Cedar policies), in-house tests. Cedar's analyzer is the
    closest real competitor for the policy-proof part.
- **Assurance artifacts in the SCITT auditor pack** (roadmap #4). Code-digest-bound, expiring assurance records are a
  natural addition to the auditor download. This is the in-window step that turns E7 into something a pilot customer
  sees.
- **Not supported by this evidence:** "formal verification of agent behavior", certification, or any claim about the
  other 16 products.

## 8. Requested deliverables: where each one is

| Requested | Delivered as |
|---|---|
| EVOLUTION_7_BASELINE.json | `EVOLUTION_7_BASELINE.json` (scoped) |
| FORENSIC_REPORT, FORMAL_GOVERNANCE_MODEL, SECURITY_MODEL, THREAT_MODEL, CHANGELOG | this report (§2–§4) and the module docstring; one file instead of five |
| INVARIANT / PROPERTY / PROOF registries | `EVOLUTION_7_PROPERTY_REGISTRY.json` (properties, statements, results) + `results/artifacts.json` (digest-bound artifacts) |
| COUNTEREXAMPLE_CORPUS | `EVOLUTION_7_COUNTEREXAMPLE_CORPUS.json` |
| ASSURANCE_MATRIX / FRONTIER20 matrix | §5 (four products; the other 16 NOT_ASSESSED) |
| REPRODUCTION_DIFFICULTY, IP_ASSET_REGISTER, COMMERCIAL_VALUE_MODEL | §6–§7 |
| TEST_MANIFEST | `tests/test_contract_assurance.py` (64 tests) + `results/results.json` |
| EVIDENCE_BUNDLE, PUBLIC_CLAIMS | **not produced.** Nothing was published. Publishing needs the clean-worktree publisher step and the owner's go-ahead |

**Deliberately not built:**
- the "AI-assisted formal reasoning" components
- a property marketplace
- an SDK surface (`verify/prove/assess/...`)
- distributed or chaos assurance
- symbolic execution of the whole route stack

Each is either outside the four-product window or would need infrastructure that does not exist yet (deployed
quorum, multi-host revocation). The test-count targets in the prompt (2,500+ per category) were not chased: the 64
tests here each assert something the checks depend on.

## 9. Next in-window steps

1. Add the assurance artifacts to the SCITT auditor pack (roadmap #4) and run `check` in the deploy script, so a
   deploy with STALE assurance is visible.
2. Extend the lattice to memory_read/write and evidence_register contracts. Today it exercises exec only.
3. Model the E3 forecast gate's "can only deny" property the same way (a gate-in-front-of-decide lattice).
