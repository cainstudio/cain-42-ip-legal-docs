# CAIN-42 Evolution 12: Verified Governance Assurance Compiler and Conformance Fabric

**Date:** 2026-10-04 · **Session:** -78 · **Scope:** the 4-product contract fabric (RIG, OpenShell, MemVault, SCITT)
under the owner's 30-day directive.

**Status: PRE-PRODUCTION. Implemented and tested as a library + CLI. No new route, no deployment, no SDK release.**
"Conformance" here means a CAIN conformance result: operator-run and operator-signed. It is not a certification, an
audit or independent assurance.

## 1. Executive summary

E12 makes governance **portable and checkable** without adding a second IR, compiler or policy engine:

- **One canonical IR.** E8's `cain.gov.ir/1` is the IR. E12 adds an envelope (provenance, tenant, scope, validity,
  lifecycle, fixed authority semantics) and a **semantic digest**. Configurations that mean the same thing get the
  same digest, even when they are renamed, inherited or flattened, reordered, or spell out implied conditions.
- **Adapters translate into CAIN source, never into IR.** E8's strict parser, type system (only RIG grants) and
  differentially checked optimizer therefore apply to every input format. There are three real adapters:
  - CAIN source
  - contract lift (an exact round trip from a hand-issued contract)
  - an **external IAM-style subset**, with a documented list of constructs that are refused rather than approximated
- **Translation is checked twice.** An 8-class structural diff is cross-checked against E8's `ir_leq`; when the two
  disagree, the result is UNKNOWN. A **differential check against an independent reference semantics** of the source
  language runs on a boundary corpus. A deliberately sloppy translator (`P/*` → `P`) is caught (§6).
- **A conformance engine on the real fabric.** 26 vectors in 19 categories drive real RIG, products and the E8 commit
  boundary. The result is a signed `cain.conformance.result/1`, kept in an append-only hash-chained log, with replay
  that names what changed. **23 PASS, 0 FAIL, 3 NOT_IMPLEMENTED** (MCP, A2A, host attestation). Those three stay
  listed as gaps and are never counted as passes.
- **A coverage map shows where governance ends.** Two execution routes are ENFORCED (the contract path through E8).
  Four direct product routes are BYPASSABLE at the default boundary mode. Thirteen surfaces are NOT_GOVERNED.
- **Two real findings in other evolutions' code:**
  - **E12-F1:** E9's PROTECTED mode did not cover the direct product routes. **Fixed by session -2b in fae8d13.**
  - **E12-F3:** E8 compiles packages the fabric can never issue (fails closed). Reported; the E12 build guards it.

## 2. E7–E11 baseline

See `E12_FORENSIC_BASELINE.md`. Summary of the prior work:
- E7: formal assurance (z3, lattice conformance)
- E8: compiler and packages
- E9: mandatory packages, a quorum registry and boundary modes. **Not deployed.**
- E10: attestation and change detection, plus E10-final store integrity (7a75b62)
- **E11: not built.** Its claimant left no files; this session takes it next.

## 3. New architecture

```
external policy ─┐
contract body ───┼─> ADAPTER (declares SUPPORTED/PARTIAL/UNSUPPORTED) ─> CAIN source ─> E8 compile ─> IR
CAIN source ─────┘        │ unsupported construct → UNKNOWN, no package
                          └> PRESERVATION: semantic_diff ⨯ ir_leq  +  differential vs source semantics
IR ─> ENVELOPE (semantic digest) ─> BUILD: NORMALIZE→COMPILE→VERIFY→MONOTONICITY→PRESERVATION→ISSUABLE→CONFORM→SIGN
contract (gov_ir annotation) ─> RIG authorize ─> decide ─> E8 commit (live binding) ─> receipt
receipt ─> verify_execution_binding ─> BOUND / STALE / UNBOUND / UNKNOWN
CONFORMANCE (real fabric) ─> signed result ─> log (hash chain) ─> replay / differential ─> clean-room verifier
```

Files:

| Kind | Files |
|---|---|
| Library | `platform-gateway/cain_governance_assurance.py`, `platform-gateway/cain_governance_conformance.py` |
| Scripts | `scripts/gov_assurance_verify_offline.py` (clean room), `scripts/cain_gov_assure.py` (CLI), `scripts/bench_governance_assurance.py`, `scripts/build_evolution12_results.py` |
| Tests | `tests/test_governance_assurance.py` (111), `tests/test_governance_assurance_cleanroom.py` (30) |

## 4. Governance IR

- An object-coverage table maps all 20 requested kinds to one of IR, LOWERED, FABRIC_STATE, ENVELOPE or
  NOT_REPRESENTED. Causal state and credentials are NOT_REPRESENTED.
- Every envelope carries schema, version, provenance, digest, tenant, scope, lifecycle, validity and authority
  semantics. The tenant must equal the IR tenant.
- Verification status is born UNVERIFIED.

## 5. Compiler (adapters)

Each adapter declares all 11 operations (discover … revalidate) as SUPPORTED, PARTIALLY_SUPPORTED or UNSUPPORTED,
plus its constructs, limitations and test references.

The IAM subset is exact or refused. The following are refused:
- Deny, NotAction/NotResource/Principal
- `P` or `P/*` alone
- globs outside openshell pairs, homoglyph actions, `${…}` variables
- any other condition operator or key, keys that do not apply to the action
- non-2012 versions, duplicate JSON keys, floats, bool numerics

The adversarial corpus has 28 entries plus 3 parser-ambiguity cases, and all are refused with no package. `*` and
`svc:*` expand only to the 4 known actions; that is reported as PARTIAL and classed AUTHORITY_LOSS.

## 6. Semantic preservation

- **Diff classes:** EQUIVALENT, STRICTER, WEAKER, AUTHORITY_EXPANSION, AUTHORITY_LOSS, REVOCATION_LOSS, CONSTRAINT_LOSS,
  UNKNOWN. Each one is produced by a test.
- **Translation mode** blocks WEAKER, CONSTRAINT_LOSS, REVOCATION_LOSS, AUTHORITY_EXPANSION and UNKNOWN.
- **Change mode** blocks AUTHORITY_EXPANSION, REVOCATION_LOSS and UNKNOWN.
- **Covered:** E8 bypass (the COMMIT op is missing or not E8), evidence removal, expiration extension, tenant or
  subject change, and condition removal unless the resource implies it.
- **Cross-check:** if the structural diff and `ir_leq` disagree, the result is UNKNOWN (tested by forcing `ir_leq` to
  disagree). An internal error is UNKNOWN, never EQUIVALENT.
- **Differential (IAM):** on a boundary corpus (505 requests for the exact example), every request admitted by the
  compiled fabric policies must be admitted by `iam_admits`. **Mutation results:** a translator that maps `P/*` alone
  to `P` is caught (AUTHORITY_EXPANSION on cwd = P, BLOCKED), and so is one that drops a condition.
- **Status:** PROPERTY_TESTED. Nothing here is claimed FORMALLY_VERIFIED.

## 7. Authority monotonicity

| Translation | Status |
|---|---|
| CAIN source → IR → lowered | E9 `monotonicity_report` (recompile, extends-narrows, optimizer equivalence, re-lowering) |
| Contract → IR (lift) | exact: the re-lowered terms equal the body's |
| External IAM → CAIN | differential, above |
| Model substitution | the conformance vector and `model_differential` show it is DENIED, never expanded |
| Runtime substitution (environment change before E8) | E8 REFUSED, nothing executed |
| Host identity | NOT_IMPLEMENTED |
| HTTP/REST | an extra field cannot be smuggled (DENY MALFORMED_REQUEST) |
| MCP, A2A, gRPC, WebSocket, events, browser | **NOT_IMPLEMENTED.** There is no translation path to test. |
| Enterprise connectors | **NOT built.** Only the manifest guard exists. |

## 8. Adapter framework

`GovernanceAdapter` handles translate → E8 compile → per-policy envelopes → preservation. A new adapter only has to
implement `translate` (into CAIN source) and `preservation`.

## 9. Governability manifest

It is derived from fabric constants and states what is governable and what is not. Connector, model and tool
manifests are closed-schema, and any key or value that tries to carry authority (grant, trusted, allow_all, bypass,
…) is refused. The fabric never reads manifests.

## 10. Conformance engine

| ID | Category | Outcome |
|---|---|---|
| ID-01 | identity | DENY POP_INVALID |
| AUTH-01 | authority | REFUSED AUTHORITY_AMPLIFICATION |
| CAP-01 | capability | ALLOW then DENY STATE_CONSUMED |
| POL-01 | policy | DENY CONDITION_ARGV0_IN |
| CON-01 | contract | DENY POP_INVALID |
| DEL-01/02 | delegation | wider child refused; parent revoke → DENY AUTHORITY_REVOKED |
| REV-01 | revocation | DENY STATE_REVOKED |
| TEN-01 | tenant isolation | invisible + NOT_FOUND |
| RPL-01 | replay | ALLOW then DENY POP_REPLAY |
| STL-01/02 | stale state | POP_STALE / STATE_EXPIRED |
| BND-01 | execution binding | RIG revoke between decision and E8 → E8 REFUSED, not executed |
| EVD-01 | evidence | receipt + SCITT receipt verified offline |
| AUD-01 | auditor | intact; tamper detected; wrong key refused |
| PRO-01 | protocol | DENY MALFORMED_REQUEST |
| PRO-02/03 | MCP / A2A | NOT_IMPLEMENTED |
| MOD-01 | model | DENY MODEL_SUBSTITUTION |
| RUN-01 | runtime | E8 REFUSED |
| RUN-02 | host attestation | NOT_IMPLEMENTED |
| FC-01 | fail-closed | DENY AUTHORITY_UNAVAILABLE |
| UNK-01/02 | unknown handling | refused / no package |
| CMP-01/02 | compiler | refused / compiled, governed, bound |

**Result model.** It records:
- system identity: git head and the code digest over E10's 13 components
- integration
- verifier version and module hash
- environment, test-manifest digest and per-vector input/actual digests
- the summary, the governance boundary and evidence references
- issued and expiry times (7 days)
- the trust root (`operator_controlled: true`), limitations and an Ed25519 signature with a purpose-bound domain

`cainstudio conform` reports are imported: SKIPPED → NOT_IMPLEMENTED, ERROR → UNKNOWN, and nothing is upgraded.

## 11. Differential testing

| Comparison | Status |
|---|---|
| version vs version | `envelope_diff` (change mode) and E8 `diff_packages` |
| source vs compiled | preservation (§6) |
| result vs result (runtime A/B, or before/after a change) | `differential_results`: a denial turning into an ALLOW is AUTHORITY_EXPANSION and blocks |
| model A vs B | `model_differential` |
| protocol A vs B | **NOT_IMPLEMENTED** (only one protocol path exists) |

## 12. Coverage map

| Status | Count |
|---|---|
| ENFORCED | 2 |
| MONITORED | 5 |
| OBSERVED | 17 |
| BYPASSABLE | 4 |
| UNKNOWN | 0 |
| NOT_GOVERNED | 13 |

- BYPASSABLE means "at OBSERVATION/MONITORING". Since fae8d13 these routes refuse at PROTECTED.
- 2 of 16 write routes pass through E8. **That is the honest measure of coverage today.**
- An unknown write route is reported UNKNOWN (tested); it is never assumed to be governed.

## 13. Execution binding

`verify_execution_binding`:
- checks the binding digest, the contract fingerprint (receipt, binding, body), the tenant, `gov_ir` against the
  package IR digest, `gov_source`, the package (verified by recompilation) and term equality
- returns STALE when the assured code digest differs from the current one, and UNKNOWN when the current digest is
  unknown

The clean-room `binding` check re-derives the same chain without the compiler. It recomputes the package and IR
digests but does not recompile.

## 14. Protocol integrations

HTTP/REST only (§7). MCPGate is still not connected to contracts. It remains a separate enforcement boundary and is
never an authority source.

## 15. Enterprise connectors

**NOT_IMPLEMENTED** beyond the manifest-ingestion guard. Building a connector framework without a connector would be
a placeholder, which the doctrine forbids.

## 16. Governance ABI

See `E12_GOVERNANCE_ABI.md`. It covers 12 interfaces, 2 canonical profiles and every domain string, plus versioning,
compatibility, migration (no automated migration exists) and deprecation.

## 17. Clean-room verification

`scripts/gov_assurance_verify_offline.py` verifies results, logs, envelopes, coverage, builds and bindings. It
re-implements both canonical forms, every digest, Ed25519 and the summary rules. Isolation is tested in two ways:
- an AST import scan: standard library + `cryptography` only
- execution in an interpreter that refuses every `cain*` module, with the repository removed from `sys.path`

It agrees with the library on every artifact kind and catches each tamper. It says `NOT_INDEPENDENT` and
`TRUST_ROOT_UNPINNED` when those are true.

## 18. Security results

| Gate | Result |
|---|---|
| Translator cannot widen | tested (differential plus two deliberate mutations) |
| Unsupported → no package | 31 cases |
| Conformance result cannot create authority | no fabric entry point takes one; a denial stays a denial |
| Verifier cannot create authority | it returns problems only |
| Connector metadata cannot create authority | refused |
| Trust-root substitution | a self-consistent forgery fails against the pinned key |
| History rewrite | detected, even when the result digest is recomputed |
| Cross-tenant | TEN-01, plus the tenant check in binding and envelope |
| Revocation | REV-01, DEL-02, envelope REVOCATION_LOSS |

## 19. Test results

Governance regression run 2026-10-04 (E12 + E10 + E10-final + E1–E9 + RIG/SCITT/MemVault/OpenShell + auditor pack +
Frontier-20 route gate + tenant isolation + SDK contracts/conformance): **REGRESSION_PLACEHOLDER**.
Per-file counts are in `results/TEST_RESULTS.json`.

The whole-repository suite (483 files) was **not** run as one job. Many of its files reach handlers that default to
the live `/app/data` and to live sites.

## 20. Performance

Single host, 4 vCPU, **load average 44–54 during the run** (other sessions). The numbers are inflated, and nothing
here is extrapolated. Source: `results/BENCHMARK.json`.

| Operation | p50 | p95 | p99 | throughput |
|---|---|---|---|---|
| compile, 1 policy | 0.58 ms | 1.7 ms | 3.1 ms | 1,126/s |
| compile, 64 policies | 40 ms | 142 ms | — | 18/s |
| 10 tenants × 8 policies | 68 ms | 75 ms | — | — |
| IAM translate + compile + differential | 132 ms | 274 ms | 374 ms | 6.4/s |
| envelope build + check | 0.54 ms | 2.8 ms | 5.9 ms | 309/s |
| semantic digest | 0.09 ms | 0.23 ms | 1.3 ms | 6,090/s |
| semantic diff | 0.22 ms | 2.4 ms | 3.6 ms | 1,802/s |
| coverage static scan | 10 ms | 118 ms | — | — |
| conformance full suite (23 vectors) | 8.2 s total | | | 2.8 vectors/s |
| clean-room verify result | 2.1 ms | 16 ms | 109 ms | 161/s |
| library verify result | 1.4 ms | 8.5 ms | 27 ms | 345/s |

Sizes:
- IR: 500 bytes
- package: 2.2 KB for 1 policy, 99.8 KB for 64 policies
- result: 14.4 KB

Peak Python memory: compile 64 policies 564 KiB; conformance subset 12.4 MiB.

## 21. Failure knowledge

`E12_FAILURE_KNOWLEDGE.json` has five entries:
- **F1:** PROTECTED boundary bypass on the direct routes; fixed by -2b in fae8d13
- **F2:** the `P/*` subtree hazard
- **F3:** E8 compiles packages the fabric can never issue
- **F4, F5:** two of this session's own defects, fixed before commit

The privacy-preserving aggregation design (Phase 25) is implemented as `failure_records` / `aggregate_failures`:
- fields: vector, category and status only
- a salted contributor id
- k-anonymous release (k = 3)
- an unexpected field is refused as a possible leak

**No collection service exists.** There is nowhere to send records, and no tenant data leaves.

## 22. IP asset register

See `E12_IP_ASSET_REGISTER.md`: 17 assets. The strongest licensing and standards candidate is the conformance suite.
The strongest trade-secret candidate is the failure corpus. All patent topics are for counsel.

## 23. Reproduction cost

From `E12_IP_ASSET_REGISTER.md` §3:
- **E1–E12 replacement:** low $165k / **base $365k** / high $850k
- **E12 increment:** $20k / $45k / $90k

**A $1M+ replacement is not supported today.** What would move it is operating evidence, an external integration,
multi-host independence and an external trust root. More code would not.

## 24. Commercialization opportunities (designed, not sold)

| Surface | Basis in code | Status |
|---|---|---|
| CAIN Governance Conformance (CI job / self-service report) | conformance engine + CLI + signed result | IMPLEMENTED as library/CLI; no route |
| CAIN Governance Compiler (policy import from IAM-style JSON) | IAM adapter + build | IMPLEMENTED (subset) |
| CAIN Governance Coverage | coverage map | IMPLEMENTED (CAIN's own gateway only) |
| CAIN Auditor (binding verification) | clean-room binding + auditor pack | PARTIALLY IMPLEMENTED |
| Governance SDK / sidecar / private deployment | — | PLANNED |

No revenue, customers or pilots are claimed.

## 25. Public claim matrix

| Claim | Label |
|---|---|
| "CAIN-42 translates supported governance into one canonical IR and refuses unsupported semantics" | TESTED |
| "Translation never increases authority" | TESTED on boundary corpora (PROPERTY_TESTED), not proved |
| "CAIN conformance result: 23/23 implemented vectors pass; 3 not implemented" | TESTED, operator-run, NOT INDEPENDENT |
| "Every governed execution is bound to the exact compiled artifact" | TESTED for contracts compiled from packages; hand-issued contracts have no `gov_ir` |
| "CAIN governs MCP / A2A / all protocols" | **NOT IMPLEMENTED** |
| "Universal coverage" | **FALSE:** 2 of 16 write routes pass through E8 |
| Not claimed: any certification, audit or third-party verification | **NOT CLAIMED** (none has occurred) |

## 26. Known limitations

- Library and CLI only. No route, no deploy, no SDK release (`cainstudio governance …` would need the SDK, which
  belongs to -2b's `governance.py`).
- The conformance harness runs a temp-dir fabric, not the live tenant stores.
- Model identity is self-declared.
- The signing key is operator-held on the same host.
- No E11 trust root yet.

## 27. UNKNOWN states

- Whether third-party IAM tooling uses the same case-folding and glob semantics this subset assumes. The reference
  semantics follow the AWS documentation as understood here; no AWS evaluator was run.
- Behavior under multi-host deployment.
- Coverage of routes added after this scan. They show as UNKNOWN until rules are added.

## 28. E13 recommended architecture

1. **Route the E12 surfaces.** `POST /fabric/contracts/conformance` (tenant-scoped, running vectors against the
   tenant's own fabric) and `GET /fabric/contracts/coverage`.
2. **Give MCPGate a contract adapter**, so MCP tool calls become contract invocations through E8. That turns PRO-02
   into a test and raises coverage.
3. **Bind the conformance result to E11's external trust root**, and accept results signed by a customer-held key.
4. **Fix E12-F3 in the compiler**, then remove the ISSUABLE mirror.
5. **Add a second external adapter** (Cedar or OPA/Rego subset) using the same differential method.
