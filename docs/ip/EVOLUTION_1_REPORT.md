# IP Evolution 1 of 42: Governance Contract Fabric (report)

**Date:** 2026-10-04
**Code:** commit `57611d6`
**Evidence:** `clawx-site/evidence/evolution-1-frontier-contract-fabric-2026-10-04/`
**Status:** TESTED + REPRODUCIBLE. **Not deployed.**

This one file stands in for the implementation, security, evidence, performance, IP-delta and final-grades reports.

## 1. Implementation

| Item | Detail |
|---|---|
| Module | `platform-gateway/cain_governance_contract.py` (1,295 non-blank lines) |
| Spec | `docs/ip/evolution1/CONTRACT_SPEC.md` |
| Products bound | RIG (authority source), OpenShell (exec), MemVault (memory write/read), SCITT (evidence kind + receipt log). The other 16 were not touched, per the owner's 30-day directive |
| Prompt names → actual implementation | `CAINFrontierContract*` → one body schema plus `GovernanceContractFabric` (draft, propose, validate/compile, authorize, activate, invoke, revoke, replay, export), `diff_contracts`, `decide`, `replay_record`, and `scripts/contract_verify_offline.py` |
| Reused, not duplicated | RIG's delegation model and scope semantics (kept in lockstep by a test), `cain_secret_material` key handling, the products' own enforcement |

## 2. Security

Attacks were run as tests against the real engines in temp dirs. The bundle's `ATTACKS.json` records **23 of 23 attack
classes detected**, with a pytest case behind each:
* substitution of identity, authority, capability or product, policy, risk, tenant, model, environment, evidence and signature;
* timestamp manipulation, version rollback and downgrade, invocation replay;
* partial or duplicate contracts and lineage forks, contract confusion;
* NFC/NFD and key-order canonicalization collisions, float smuggling;
* forged carried consent, a hidden revocation, transition-log tampering, orphaned outcome receipts, a stolen invocation.

**Found and fixed during this evolution (a real bug in the new code):**
`test_revoke_vs_invoke_race_is_consistent` failed on the first run.
* *Cause:* on ALLOW, the use was committed, then the product ran, then the receipt was written in a second
  transaction. A concurrent revocation's receipt could therefore land before an earlier ALLOW in the hash chain.
* *Impact:* no execution after revocation, but **misordered evidence**.
* *Fix:* the signed decision receipt is now written in the same transaction as the decision. A separate outcome
  receipt, linked to the decision, follows execution.
* *Check:* re-run 5 times plus the full suite; all passed.

A second gap was found and closed before commit. A `POP_REPLAY` denial was not replayable, because nonce reuse was
database state rather than a `decide()` input. Nonce reuse is now an explicit, signed input.

Defense in depth was checked: a contract that allows `cat` still lets OpenShell refuse `/etc/shadow`, and MemVault
still quarantines an injection written under a contract.

## 3. Evidence

| Check | Result |
|---|---|
| Tests (from junit, this run) | 1,135 of 1,135 passed across the fabric's 2 files (985 cases) and the four product suites (150) |
| Invariants | INV-C01..C12 all PASS, each tied to named test cases (2 to 551 cases each) |
| Clean-room verifier | zero CAIN imports. 15 of 15 vectors behave as expected (3 valid, 12 tampered, each rejected for the right reason). ~610 differential cases agree with the runtime on decisions, fingerprints, risk scores and structure. A non-vacuity test requires ≥15 distinct decision paths |
| Hashes | sha256 commitments to the source (not the source itself, per the code-secret directive), plus a manifest of every bundle file |
| Signatures | the manifest is signed with an **ephemeral** Ed25519 key (integrity only) |
| Publisher attestation | **pending**. `publisher_attest.py` refuses while any *.py in the tree is uncommitted, and other sessions' files are uncommitted |
| Changelog | not edited: I agreed with the concurrent session to leave `CHANGELOG.md` alone. This report and the commit message record the evolution |

## 4. Performance

Measured on this host, which was shared with other sessions at load average about 7. Temp-dir SQLite WAL, 300 iterations.

| Operation | p50 ms | p95 ms | p99 ms | ops/s |
|---|---|---|---|---|
| canonicalize + fingerprint | 0.15 | 0.27 | 0.51 | 5,419 |
| draft (RIG snapshot + policy digest) | 1.04 | 1.51 | 1.94 | 890 |
| propose | 1.36 | 2.07 | 2.14 | 689 |
| validate + compile | 0.98 | 1.28 | 1.43 | 995 |
| authorize (RIG + issuer sig) | 1.52 | 2.00 | 2.29 | 629 |
| activate (consent verify) | 1.48 | 2.01 | 2.71 | 672 |
| `decide()` pure, incl. PoP verify | 0.37 | 0.55 | 0.66 | 2,516 |
| invoke end-to-end (decision + SCITT append + outcome) | 5.61 | 8.82 | 12.20 | 165 |
| replay | 1.24 | 1.86 | 3.26 | 733 |
| clean-room verify (no receipts) | 0.70 | 1.10 | 1.28 | 1,325 |
| clean-room verify (600 receipts) | 330 | 399 | 399 | 3 |
| diff | 0.18 | 0.28 | 0.40 | 5,091 |
| revoke | 1.01 | 1.52 | 3.52 | 873 |
| invoke, 8 threads | 20.0 | 146 | 543 | 129 |

Reading the numbers:
* The governance cost alone is sub-millisecond (`decide`).
* End-to-end cost is dominated by SQLite writes and the SCITT append, which rebuilds the RFC 9162 tree per append,
  O(n) in log size.
* Writers are serialized, so threads add queueing, not throughput.
* Verifying a long receipt history offline is O(receipts), because every receipt is replayed.

## 5. IP delta (before → after)

| Measure | Before | After |
|---|---|---|
| Engineering effort to reproduce Frontier 20 + shared layer | 1,370 / 1,940 / 3,300 h | 1,550 / 2,200 / 3,700 h |
| Cross-product bindings | 0 | 4 |
| Shared-layer invariants | 0 | 12 |
| Zero-import verifiers | 1 | 2 |
| Patent candidates for counsel | 2 | 6 |
| Technical asset value | $50k / $175k / $500k | **+$5k / +$15k / +$30k**. This barely changes, and that is the honest result |

**Hours.** This evolution was produced in one AI session of about 1.5 hours wall clock. The *human-equivalent* effort
to reproduce it is 180 / 260 / 400 senior hours:

| Part | Hours |
|---|---|
| Architecture | 24 |
| Implementation | 70 |
| Security | 40 |
| Tests | 60 |
| Verifier and verification | 40 |
| Documentation | about 20 (not counted as invention) |

Repeated test runs and generated boilerplate are not counted. Inherited engineering (the four products this builds
on) is 390 / 525 / 880 hours and is not part of the delta.

**Five-engineer rebuild of Frontier 20 + E1:** about 2–4 months for functional parity (see master audit §4). The
bottlenecks are the fail-open edge cases and consensus correctness, not this layer.

## 6. Final grades (self-assessed; no independent review)

| Area | Grade | Why |
|---|---|---|
| Technical depth | B | real semantics, lifecycle, replay and differential verification; known primitives |
| Architecture | B+ | clean injection, no new moat, extends moats 2 and 4, defense in depth kept |
| Security | B | 23 attack classes, 1 race found and fixed; host-attacker and single-key limits remain |
| Cryptography | B+ | standard Ed25519/SHA-256, domain separation, strict canonical form; no rotation or HSM |
| Distributed systems | C | single node, single issuer; quorum issuance is Evolution 6 |
| AI engineering | C | agent-runtime governance, not ML |
| Interoperability | C+ | proprietary JSON; IETF/AP2 mapping not yet done |
| Verification | A- | zero-import verifier, ~610 differential cases, replay, non-vacuity guard |
| Evidence | B+ | junit-derived claims, vectors, hashes; publisher countersignature pending |
| Performance | B- | sub-ms decisions; end-to-end and concurrency bounded by SQLite and SCITT |
| Reliability | B- | CAS transitions, atomic receipts, lazy expiry committed; not soak-tested |
| Enterprise readiness | C | no route, UI, customer docs or deployment |
| Developer experience | C | library only; SDK and routes are Evolution 2 |
| IP depth | B- | consent carry-forward and the decision/outcome receipt split are the distinctive parts |
| Reproduction difficulty | C+ | weeks for a senior engineer |
| Differentiation | C+ | close prior art (Mandato, AP2) |
| First-mover potential | C | only in the composition with quorum-certified decisions, which is not built yet (E6) |

"A+++" is not claimed. It remains an internal target only.

## 7. Next

Evolution 2 (in the 30-day window): mount the fabric behind tenant-bound routes and the `cainstudio` SDK, so the
day-7 four-product quickstart can show "agent → signed contract → sandboxed run → SCITT receipt → offline verify".
Deploying it needs the owner's go-ahead for a restart of blue and green.
