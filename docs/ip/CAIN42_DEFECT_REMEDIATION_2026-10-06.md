# CAIN-42 Defect Remediation Log — 2026-10-06

Real defects found and fixed while making the invention register and the code
stub-free and test-clean. Every entry is a change to production code or a test,
verified by running the affected suites.

## A. `platform-gateway/cain_control_loop.py` (Trust Dynamics / Autonomous Control Loop)

| # | Defect | Type | Fix | Evidence |
|---|---|---|---|---|
| A1 | `TrustReplay.detect_tampering()` compared each record's `previous_hash` to the previous record's **transition id**, so a clean chain was always flagged as a discontinuity. | False-positive integrity bug | Compare against `sha256(f"{prev.transition_id}:{prev.signature}")[:32]`, the value actually written. | Conformance `outcome_rewrite` clean chain now reports 0 violations |
| A2 | `reconcile()` hard-coded `resource_match = True  # Simplified` — a fake result. | Fake logic | Real comparison of `expected_resource_impact` vs `actual_resource_impact` from the database. | `test_reconciliation_...`; reconcile path |
| A3 | `test_reconciliation_cannot_be_forged` returned `passed = True  # Placeholder`. | Fake test | Now records a signed transition, verifies the legit record, forges `to_state`, and asserts the forgery fails verification. | `legit_record_valid True / forged_record_valid False` |
| A4 | `test_outcomes_cannot_be_rewritten` returned `passed = True  # Placeholder`. | Fake test | Records two transitions, asserts a clean chain has no violations and a rewritten record is detected. | `clean 0 / tampered 1` |
| A5 | `transition_state()` PROMOTE ladder omitted QUARANTINED/PROBATION/COOLDOWN, raising `ValueError: list.index(x)`. | Crash | Use `sorted(TrustState, key=ordinal)` as the ladder. | Conformance suite runs |
| A6 | `CounterfactualTrustSimulation._clone_vector()` constructed the undefined `TrustVectorDimension`. | Crash (NameError) | Construct `ImmutableTrustVectorDimension({...})`. | Conformance suite runs |
| A7 | `simulate_malicious_response()` / `simulate_repeated_behavior()` mutated immutable dimensions (`dim.value *=`) and were written against a mutable class that no longer exists. | Crash | Reassign via `dim.with_value(...)` on the 12 named dimension fields. | Conformance suite runs |
| A8 | `transition_state()` allowed PROMOTE/RESTORE/RECOVER/RELEASE/EXIT with **no evidence** — trust could self-inflate. | **Security hole** | Recovery/promotion now requires evidence. | `test_trust_cannot_self_inflate` passes; 153 tests pass |
| A9 | Evidence ids were accepted verbatim — a forged id (`fake_evidence_id`) granted a trust increase. | **Security hole** | Added a verified-evidence registry (`TrustDynamicsEngine.attest_evidence`); recovery requires every id to be attested. | `test_evidence_cannot_be_substituted` passes |

After these fixes, the module's 16-test adversarial conformance suite passes
16/16, and the 153 tests that import the module pass 153/153.

## B. Test-collection defect

| # | Defect | Fix |
|---|---|---|
| B1 | Two test modules shared the basename `test_memory_governance.py` (`tests/` and `tests/clawx_foundation/`), which aborted full-suite collection with a duplicate-module error. | Renamed the ClawX one to `tests/clawx_foundation/test_bounded_memory.py`; updated two comment references. |

## C. Stub elimination in the Invention Atlas

The atlas builder (`scripts/ip/build_invention_atlas.py`) now detects and
**excludes** stub modules so no mock, placeholder or simplified stand-in can be
registered as an invention:

- known stub services (cain-evolver, trust-decision-engine, control-plane-fuzzer,
  satisfaction-guarantor, orchestrator, rag-verifier, spatial-synthesizer,
  forensic-replay-engine, swarm-orchestrator naming verifier, …);
- code markers `# PLACEHOLDER -`, `in production this`, `actual test would`,
  `simplified mock`, `simplified relevance`, `mock evaluation`,
  `not implemented this session`, `# stub`, `TODO: implement`.

29 modules were excluded; the register is now 1,673 inventions and records each
exclusion with its reason.

**Same-project work only. No third party has reviewed these fixes.**

## D. Stub-service remediation (microservices)

| Service | Was | Now |
|---|---|---|
| `cain-microservices/trust-decision-engine` | Always returned `PROCEED` (fail-open mock). | Real, fail-closed policy engine: unknown policy → BLOCK, forbidden action → BLOCK, resource outside scope → BLOCK, approval-required → REQUIRE_APPROVAL, evaluation error → BLOCK; canonical-JSON Ed25519 signature; `/policies` and `/health`. |
| `cain-microservices/cain-evolver` | `while True: log; sleep(60)` — a fake "evolution" loop. | Observes P99 against watermarks and emits **bounded proposals that are never auto-applied**; an approval path applies them; `/proposals`. Adaptation is not authority. |
| `cain-microservices/satisfaction-guarantor` | Comment-marked "Simplified check". | Real entitlement-vs-delivery audit with a fail-closed `assess_delivery` (missing entitlement/usage → DEFICIT). |
| `cain-microservices/orchestrator` | Imported a non-existent `causal_engine`; malformed transition lambda. | Added a real `causal_engine.py` (CausalGraph/Simulator/StabilityEvaluator); fixed the transition function; made the Docker client a lazy, optional dependency. |
| `cain-microservices/rag-verifier` | `_calculate_relevance` ignored the query and returned a fabricated constant. | Deterministic content-quality score (lexical richness, length, keywords, recency); no fabricated constant. |
| `cain-microservices/spatial-synthesizer` | `np.random` face dropping for "simplify". | Deterministic uniform decimation; honest midpoint-subdivision comment. |
| `cain-microservices/swarm-orchestrator/verify_naming.py` | Excluded because a comment contained the word "stub". | Confirmed to be a **real Z3 verifier**; re-included. |

After remediation the register excludes **10** modules, all genuinely partial
and requiring resources this environment does not have (real OAuth client
secrets, hardware attestation, or a populated incident database). They are kept
out of the register rather than faked:

`platform-gateway/cain_capability.py`, `cain_mcp_discovery.py`,
`cain_control_plane.py`, `cain_gateway.py`, `benchruns.py`, `cain_impact_api.py`,
`cain_hardware_identity.py`, `cain_drift.py`,
`quorum-i18n/gdpr_compliance.py`, `tools/e20/e20_contract.py`.

## E. Per-invention stress run — defects found and fixed (session b9)

Found by running every mapped test file per invention (`scripts/ip/stress_inventions.py`).
Each row is a committed change, verified by re-running the affected suite.

| # | Where | Defect | Type | Fix | Evidence | Commit |
|---|---|---|---|---|---|---|
| E1 | `agent-id/main.py` | Delegation-token signatures were decoded by a base64url decoder that ignores the unused low bits of the last character, so up to 15 other token strings verified for the same signature. | **Token malleability** | Reject any encoding that does not re-encode to itself. | 12,600 last-character variants over 200 tokens: 0 accepted; new regression test; 12/12 | `62affb28` |
| E2 | `cain-microservices/swarm-orchestrator/verify_naming.py` | The Z3 naming verifier counted a solver timeout (`unknown`) as "proven safe". On Z3 5.1 the satisfiable case — the old `swarm_` prefix that broke the Kubernetes API — timed out, so the known-bad generator was reported **PROVEN SAFE**. | **False proof (UNKNOWN → SAFE)** | Timeout = INCONCLUSIVE, never safe; each query is one regex membership in `Intersect(P, .*c.*)` (milliseconds). The node-id proof now covers the full 1–63 range (was bounded at 20). | forced-timeout test, mutated-validator counterexample test, full-range test; 18/18 | `9b619fed` |
| E3 | `scripts/ip/stress_inventions.py` | pytest-xdist `load` split order-dependent tests of one file across workers, so tamper tests ran without their setup and were reported FAILING. | False failures in the harness | `--dist loadfile`. | lexisguardian / cainpay reproduced with `load`, clean with `loadfile` | (runner) |
| E4 | `cainpay`, `lexisguardian` tests | Tamper tests depended on records written by earlier tests. | Order dependence | Each test writes the record it tampers with. | 5 runs under split workers: all pass | `62affb28` |
| E5 | `multi-agent-failure-tracer` | Integration test needed a causal-network service that is not running outside Docker. | Environment | conftest starts the **real** causal-network service on loopback (no mock). | 3/3, attribution ranks the true cause first | `9b619fed` |
| E6 | `ai-sdk` | The repository-root `cain_sdk` package shadowed ai-sdk's own `cain_sdk`. | Collection failure | conftest puts ai-sdk's source first. | 12/12 | `9b619fed` |
| E7 | `platform-gateway/tests` (7 files) | Tests still asserted behaviour that later security fixes deliberately tightened: F-02 (trust needs 5 positive decisions), S-01 (operator-only `/openapi.json`), loopback service routing, tenant read gate refusing foreign-tenant reads (401), caller-derived governance tenant, key stripped from upstream websocket URL, 20 fixed demo scenarios, SDK default-deny. | Stale tests | Each test now asserts the stricter property, with new regressions (one approval + CRITICAL → DENIED; a request body cannot replace a demo payload; anonymous foreign-tenant read never reaches the handler). | 60 + 111 + 208 + 150 + 10 + 7 passed | `e8793b29`, `6a1c9d8a`, `41e01517` |
| E8 | `platform-gateway/tests/test_hardening.py`, `test_tenant_read_gate.py` | `fabric_control_plane` reads its session secret once at import; if an earlier file imported it without the key, every session/signature test failed. | Order dependence | Pin the secret per test. | the 17-file group: 308/308 | `359545e8` |
| E9 | `tests/test_historical_evidence_presentation.py` | Required published, hash-pinned evidence to equal a canonical verifier that evolved later. | Test would force rewriting evidence | Pin the published verifier by its recorded sha256; also run the evolved verifier (INTACT). | 22/22 | `41e01517` |

Not fixed here, and why: `cain-microservices/weight-alchemist` needs Apache TVM, which this host
does not have (reported as an environment block, not a pass). Several suites also needed Python
packages installed on the host (sympy, docker, onnx, pandas, scipy, scikit-learn, networkx,
torch CPU, transformers, accelerate, kubernetes).

**Same-project work only. No third party has reviewed these fixes.**
