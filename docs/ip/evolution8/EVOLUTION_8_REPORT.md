# CAIN-42 Evolution 8: Governance Compiler for the Contract Fabric

**Date:** 2026-10-04 · **Session:** -2b · **Status:** PRE-PRODUCTION library + CLI + clean-room verifier. It is
**not routed, not deployed, and has no evidence bundle.**

## 1. Scope and verdict

The 30-day directive limits work to RIG, OpenShell, SCITT and MemVault. Evolution 8 therefore builds a governance
compiler whose **only back end is the contract fabric that binds those four**. Every artifact it produces turns into
ordinary contract drafts, which then run the normal lifecycle:
1. propose
2. validate
3. authorize, against live RIG
4. subject consent
5. `decide()` on every use
6. the E8 commit

The compiler is **not an authorization path**. A test shows that a package asking for more than RIG granted is refused
at `authorize()`.

**Acceptance gate, item by item:**

| Item | Status | Basis |
|---|---|---|
| Implementation | DONE | `platform-gateway/cain_governance_compiler.py` (843 lines) |
| Integration | PARTIAL | `issue_from_package()` → real fabric, tested end to end; **no HTTP route, no SDK module, no MCPGate/Studio/ClawX surface** |
| Security | DONE for the listed attacks (§6) | tests per attack |
| Testing | DONE | `tests/test_governance_compiler.py`: 98 tests, all pass |
| Formal/property verification | PROPERTY_TESTED | meet lattice laws, monotonicity, optimizer equivalence and diff soundness are tested on seeded random inputs; **no SMT proof in E8** |
| Distributed validation | **INCOMPLETE** | compilation is a pure function. Reproducibility is tested across processes on one host only; there is no multi-node test |
| Tenant isolation | DONE at the package level | tenant in source, manifest, digest; cross-tenant issuance refused |
| Reproducibility | DONE (single host) | same digest across formatting, key order, separate process, different PYTHONHASHSEED |
| Clean-room verification | DONE | `scripts/govc_verify_offline.py`, zero CAIN imports, re-derives IR and lowered args |
| Public evidence | **NOT DONE** | needs the publisher step and the owner's go-ahead |
| Documentation | this report | |
| Commercial surface | **NOT DONE** | CLI only |
| IP analysis | §10 | |

## 2. Forensic baseline (what exists and what this collides with)

Two policy compilers already exist:

| | `cain45/l5/decision.py: GovernancePolicyCompiler` (E13) | `cain45/l5/agency_fabric.py: UniversalPolicyCompiler` (E25) |
|---|---|---|
| What it compiles | fact-comparison rules (`<=`, `<`, ...) | allow/deny rule IR |
| Floats | accepted | — |
| Lowers to the contract fabric? | no | no |
| Imported by the gateway? | no | no |
| Callers | its tests and the L5 CLI | tests and the E27 control plane |

E8 is therefore a **third compiler-shaped abstraction**. It is justified only because it is the one that targets the
deployed four-product fabric. Recommendation: consolidate E13/E25 onto the E8 IR, or retire them, after the 30-day
window. Neither was modified or deleted.

Other relevant facts, read from source:
- The fabric already contains a *mini compiler*: `compile_conditions()` normalizes and sorts conditions. E8
  **reuses** it to normalize every condition, so source and fabric cannot disagree on a condition's meaning.
- E8 also reuses the fabric's request evaluator (`validate_request`, `request_within_resource`, `_cond_ok`) as its
  semantic oracle.
- E4 (peer, e06de67) diffs *decide() versions* by replaying receipts. The E8 diff compares *governance packages* in
  the meet lattice. They are complementary and do not overlap.

Everything else in the prompt's §1 list (E1–E7 history, other Frontier products, PBFT, sites, SDK, deployment) was
**not re-audited** in E8.

## 3. Governance source language: `cain.gov.source/1`

Strict JSON:
- no duplicate keys, floats, NaN or non-NFC strings
- keys must match `[a-z0-9_]`
- at most 64 KiB, at most 64 policies
- YAML is rejected on purpose (parser-differential attacks)

```json
{"language": "cain.gov.source/1", "tenant": "tenant-a", "namespace": "acme.ops", "valid_until_ms": 1790086400000,
 "policies": [
   {"id": "shell_base", "abstract": true, "product": "openshell", "kind": "exec", "resource": "/srv/app",
    "max_uses": 5, "ttl_s": 600, "authority": {"from": "rig"},
    "when": [{"argv0_in": ["ls", "cat", "echo", "grep"]}, {"max_timeout_s": 30}]},
   {"id": "alice_logs", "extends": "shell_base", "subject": "alice", "resource": "/srv/app/logs",
    "purpose": "read application logs", "max_uses": 3, "when": [{"argv0_in": ["cat", "grep", "rm"]}]}]}
```

**Policy fields** (closed set; unknown fields are errors): `id`, `abstract`, `extends`, `subject`, `product`, `kind`,
`resource`, `purpose`, `max_uses`, `ttl_s`, `max_risk_score`, `scitt_required`, `when`, `pin`, `authority`.

**Condition operators** are exactly the fabric's 11 (`argv0_in` … `utc_hour_window`), each legal only for its kinds.

**`extends` is the lattice meet:**

| Value type | Meet |
|---|---|
| lists | intersection |
| numeric maxima | min |
| `min_trust` | max |
| hour windows | intersection |
| `cwd_under` | paths under both |
| `max_uses`, `ttl_s`, `max_risk_score` | min |
| `scitt_required` | OR (evidence can be added, never removed) |

- A child resource must lie inside the base's resource (`AUTHORITY_WIDENING` otherwise).
- An empty meet is a compile error (`EMPTY_AUTHORITY`), never an unconstrained policy.
- A child that declares a wider value is narrowed, with a `NARROWED` diagnostic.
- **Defaults are the narrow ones:** `max_uses` 1, `ttl_s` 300, `scitt_required` true.

### Type system (authority is never created by type conversion)

`authority.from` accepts only `rig`. The following are rejected by name, each with its reason:
- prediction, confidence, consensus, memory, simulation
- identity, capability, contract
- model_output, reputation, self_attestation
- evidence, proof, trust

The check runs on abstract bases too. Any other value is `AUTHORITY_TYPE_ERROR`. 15 tests.

## 4. AST, IR and lowering

**AST.** One frozen `Policy` node per policy:
- provenance: the source path, e.g. `$.policies[1]`
- semantic identity: its IR digest
- lineage: its extends chain, recorded in the IR

**IR (`cain.gov.ir/1`)** is protocol-neutral; it names no HTTP, MCP or Python construct:
```
IDENTIFY(agent_id, tenant) → AUTHORITY(source=rig, action, resource) → CONSTRAIN(cond, arg)* → [PIN(request_hash)]
→ LEASE(max_uses, ttl_ms) → RISK_CEILING(max_score) → REQUIRE_EVIDENCE(scitt) → COMMIT(boundary=E8)
```
- IR digest = `sha256("CAIN/gov/v1/ir" ‖ 0x1F ‖ cj1(ir))`.
- Package digest = `sha256("CAIN/gov/v1/package" ‖ 0x1F ‖ cj1(package without digest/signature))`.
- Signature = Ed25519 over `"CAIN/gov/v1/package-signature" ‖ 0x1F ‖ package_digest`.

**Lowering** (`lower()`) produces `GovernanceContractFabric.draft()` keyword arguments. The contract's annotations
carry `gov_ir`, `gov_source` and `gov_policy`. Annotations are fingerprint-bound, so every receipt is traceable to its
compiled policy.

**Bytecode decision: no VM.** The IR has eight op types in a fixed order, and lowering maps it one to one onto an
existing, tested evaluator (`decide()`). A bytecode runtime would add a second evaluator, a second place for
semantics to drift, and no portability gain for four products. `simulate()` evaluates the request-level part of the
IR with the fabric's own functions. It is labeled SIMULATION and authorizes nothing.

## 5. Optimizer (semantically conservative)

Nine rules. Each drops a condition only when a check the fabric always performs already implies it:

| Rule | Implied by |
|---|---|
| `cwd_under` covering the resource | resource check |
| `namespace_in` containing the resource namespace | resource check |
| `payload_type_in` containing the resource type | resource check |
| `max_timeout_s ≥ 60` | validator bound |
| `max_top_k ≥ 50` | validator bound |
| `min_trust = low` | bottom of the trust order |
| `utc_hour_window = [0,24]` | every hour qualifies |
| `max_argc ≥ 64` | validator bound |
| `max_content_bytes ≥ 64 KiB` | request bound |

**Two safety rules:**
1. **The last condition is never removed.** The fabric's risk score adds +10 for an empty condition list, and high-risk
   contracts need a condition. Dropping it would silently change risk semantics.
2. **Every application is differentially checked** against the unoptimized policy, on a boundary corpus derived from
   the policy's own constants at all 24 UTC hours: 16,800 requests for the example exec policy. The check uses the
   fabric's own validator and condition evaluator. On any disagreement the optimization is discarded and an
   `OPTIMIZATION_REJECTED` diagnostic is emitted.

Two deliberately unsound rules are tested, and both are caught and rejected:
- "`source_type_in` with all 6 known types is redundant". It looks plausible, but `validate_request` accepts any
  source-type string.
- "`max_argc ≥ 2` is redundant".

**Status: PROPERTY_TESTED**, not proved.

## 6. Security: attack → defense → test

| Attack | Defense | Test |
|---|---|---|
| parser differential / serialization ambiguity | strict JSON, no YAML, canonical profile | `test_parse_rejects_ambiguous_input` |
| Unicode normalization | non-NFC strings rejected | `test_parse_rejects_non_nfc_and_odd_keys` |
| policy injection | closed key sets; unknown = error | `test_unknown_fields_are_errors_not_ignored` |
| authority shadowing / duplicate rules | duplicate policy ids refused | `test_duplicate_policy_id_is_refused_no_shadowing` |
| semantic laundering via types | authority type table | `test_non_authority_types_cannot_create_authority` (14) |
| widening via extends | meet + `AUTHORITY_WIDENING` | `test_extends_can_never_widen`, `test_adding_restrictions_never_widens_random` (120 seeded pairs) |
| evidence removal | `scitt_required` meet = OR | `test_evidence_requirement_cannot_be_removed_by_extends` |
| malicious optimization | fabric-implied rules + differential check | `test_unsound_*_rule_is_rejected` |
| IR substitution / lowered tampering | recompile and compare digests | `test_tampering_is_detected_even_with_recomputed_digest` |
| compiler downgrade / IR version | exact version match | same test |
| proof/signature substitution | Ed25519 + pinned key set | `test_signature_pinning` |
| cross-tenant replay | tenant in source and digest; fabric tenant check | `test_cross_tenant_and_expired_packages_are_refused` |
| stale artifact | `valid_until_ms`; a contract never outlives its package | `test_contract_never_outlives_package` |
| compile ≠ grant | RIG re-checked at authorize/invoke | `test_compiler_cannot_exceed_rig`, `test_rig_revocation_still_kills_package_contracts` |
| fail-open verification | verifier faults → UNVERIFIED | `test_verifier_faults_are_unverified_never_raise` |
| cache poisoning | memo keyed by full source digest; value is a digest the package must match | `test_recompile_cache_is_keyed_by_full_source` |

**Not addressed in E8:**
- distributed compiler disagreement: there is no multi-node test
- dependency packages (imports): the language has no imports, so there is no dependency-confusion surface yet
- key rotation for package signers

## 7. Findings during the build (failure corpus: `EVOLUTION_8_FAILURE_CORPUS.json`)

| ID | Finding | Disposition |
|---|---|---|
| E8-F1 | The diff reported an *optimized narrowing* as a widening. The base kept its only, redundant, condition; the child added one; the optimizer dropped the inherited one from the child; `ir_leq` saw a missing constraint. Found by the seeded monotonicity property test. | Fixed: `ir_leq` accepts a missing condition only when an optimizer rule proves the resource implies it. Regression test added. |
| E8-F2 | `verify_package` recompiled with the full equivalence corpus on every issuance: p50 ≈ 1.2 s on the loaded host. Found by measurement. | Fixed: memo keyed by source digest. Warm verify p50 1.1 ms. |
| E8-F3 | Removing every redundant condition would add +10 to the risk score and can break `max_risk_score` or the high-risk rule. Found in design review against `risk_score()`. | Rule: the last condition is kept. Tested. |
| E8-F4 | `source_type_in` with all known types is *not* redundant. | Demonstrated with a synthetic unsound rule that the differential check rejects. |

## 8. Benchmarks (single host, 4 vCPU, heavily loaded: load average ~13; `results/BENCHMARK.json`)

| Operation | p50 |
|---|---|
| compile example (3 concrete policies), with equivalence | 1.3 s (dominated by the 16,800-request exec corpus) |
| compile example, without equivalence | 1.8 ms |
| verify, cold | 1.37 s |
| verify, warm | 1.1 ms |
| clean-room verify | 1.6 ms |
| 64-policy memory_read package, compile | 27 ms |
| 64-policy memory_read package, clean-room verify | 27 ms |

No multi-process, multi-node or multi-region numbers exist. The agent-scale ladder (10 → 100,000 agents) was **not run**.

## 9. Frontier / surface integration matrix

| Surface | Status |
|---|---|
| RIG | SUPPORTED: authority source; re-checked at issuance and use |
| OpenShell (exec) | SUPPORTED: compiled, issued, invoked end to end |
| MemVault (memory_write / memory_read) | SUPPORTED: compiled and issued; the end-to-end invoke test covers exec only |
| SCITT (evidence_register) | SUPPORTED: compiled and issued |
| Other 16 Frontier products | NOT_IMPLEMENTED (directive) |
| CAIN Studio (managed compile) | NOT_IMPLEMENTED: no route |
| MCPGate (consume only verified packages) | NOT_IMPLEMENTED |
| ClawX (explain / denial status) | NOT_IMPLEMENTED (`simulate()` is the building block) |
| SDK | NOT_IMPLEMENTED: the library API exists; no `cainstudio` module |
| CLI | `scripts/govc.py`: compile / verify / inspect / diff / explain (not wired into `cain` CLI) |

Test count: 98 in `tests/test_governance_compiler.py`, all passing.

## 10. IP and reproduction difficulty (honest)

**Size:** about 1,760 lines. Compiler 843, clean-room verifier 286, CLI 88, tests 544.

**What is hard to reproduce:**
- a meet lattice per condition type whose order matches the fabric's semantics
- an optimizer that is safe because it is checked against the fabric's own evaluator
- the risk-score interaction (E8-F3)
- the optimizer/diff interaction (E8-F1)
- a second, independent implementation that agrees on random inputs

None of this is deep compiler engineering. There is no parser generator, no type inference and no SSA. It is a
careful domain compiler.

**Reproduction estimate** for a senior engineer who already has the fabric: **2–4 engineer-weeks**.
Replacement-cost delta, same method as `docs/ip/CAIN_IP_VALUE_MODEL.md`:
- **Low** $15k
- **Base** $30k
- **High** $60k

Most of the value is contingent on the fabric (E1–E3) and RIG existing.

**What each replacement scale would need** (these are not claims):
- **$100k scale:** routes + SDK + MCPGate consuming only verified packages, and one design partner compiling real
  policies.
- **$500k scale:** a customer-facing policy language with imports and versioned packs, an SMT-backed optimizer and
  diff (the E7 approach applied to the lattice), multi-node reproducibility evidence, and 3+ paying users.
- **$1M+ scale:** an ecosystem: third-party packs, conformance and certification of other runtimes against the IR, and
  standards alignment (Cedar/OPA interop).

**Patent candidates (weak):**
- meet-composed contract templates with a fabric-oracle-checked optimizer
- package-to-contract binding via fingerprint-bound annotations

Prior art is strong: Cedar's analyzer and policy templates, OPA partial evaluation, Zanzibar-style rewrites.
**Trade secret:** the boundary-corpus generator. The redundancy rule set is *not* secret: the published clean-room verifier must contain it to re-derive the IR.

**Commercial reading:** "CAIN Governance CI" becomes concrete when combined with E7's gate:
- `govc.py diff` exits 1 on authority expansion
- `contract_assurance_check.py check` exits 2 on stale assurance

The buyer is the platform team that must show change control over agent permissions. Closest alternatives: Cedar,
OPA/conftest.

## 11. Remaining technical debt and UNKNOWN

- No route, no SDK module, no MCPGate enforcement of "only verified packages". Contracts can still be issued without a
  package, so the package path is optional.
- No SMT proof of the meet/leq lattice or of the optimizer rules. Both are PROPERTY_TESTED. This is the natural next
  step, using E7's approach.
- No distributed or chaos validation. The prompt's §17 and §27 are **INCOMPLETE**.
- No package imports or dependency resolution (language v1 is single-document).
- No migration engine between language versions (only v1 exists; old versions are rejected, never reinterpreted).
- Diagnostics are not re-derived by the clean-room verifier (they are covered only by the package digest).
- The prompt's test-count targets were not chased.

## 12. Recommended next step (Evolution 9 frontier, in-window)

The peer session has an "E9 governance runtime/ABI" prompt that consumes these packages. The in-window version is:
1. route + SDK `compile/verify/issue_from_package`
2. an opt-in MCPGate mode that refuses contracts without a verified `gov_ir` annotation
3. an SMT check of `ir_leq`, so "RESTRICTIVE_CHANGE" becomes a proof rather than a test
