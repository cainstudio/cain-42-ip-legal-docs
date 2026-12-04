# IP Evolution 2 — Frontier Contract Enforcement: final report (2026-10-04)

The prompt asked for 19 separate reports. They are combined here as sections so that each fact is stated once. The
machine-readable artifacts are in the evidence bundle
(`clawx-site/evidence/evolution-2-frontier-contract-enforcement-2026-10-04/`). The baseline is in
`EVOLUTION_2_BASELINE_FORENSIC.md/.json`, and the patent and trade-secret notes are in their own files next to this one.

| Requested report | Section here or artifact |
|---|---|
| BASELINE_FORENSIC | EVOLUTION_2_BASELINE_FORENSIC.md / .json |
| IMPLEMENTATION, CONTRACT_INTEGRATION_MATRIX, CROSS_PRODUCT | §1, CAIN_FRONTIER20_CONTRACT_INTEGRATION.json, bundle CROSS_PRODUCT_TESTS.json |
| SECURITY, CRYPTOGRAPHY | §2, §3 |
| DISTRIBUTED_SYSTEMS, CHAOS | §4, bundle DISTRIBUTED/CONCURRENCY/CHAOS_TESTS.json |
| ENTERPRISE_READINESS | §5 |
| CLEANROOM, PERFORMANCE | §6, §7 |
| EVIDENCE, PUBLIC_TRUTH_AUDIT | §8 |
| IP_DELTA, REPRODUCTION_COST_DELTA, FIRST_MOVER_DELTA | §9 |
| PATENT_CANDIDATES, TRADE_SECRET_MAP | separate files |
| FINAL_GRADES | §10 |

## 1. What was built and where it runs

The contract runtime is described in ARCHITECTURE.md. It covers lifecycle, compiler and validator, receipts,
verifier, replay, revocation, diff, registry/store/index (SQLite per tenant), policy binding and attestation (the
root-chained key ring). The class names are the module's own. They were not renamed to the `CAINFrontierContract*`
names in the prompt, because renaming adds nothing.

- **E8 integration:** every allowed use is committed by E8. The binding digest sits inside the single-use E8 token
  and is recomputed from live state at commit. All 14 required deny cases are covered: no contract, invalid, expired,
  revoked, consumed, mutated action/authority/identity/resource/policy, wrong tenant, wrong path, stale epoch and
  replay. Sources: `test_governance_contract.py` (E1) and `test_contract_evolution2.py` (E2).
- **Frontier 20:** 4 products are integrated (RIG, OpenShell, MemVault, SCITT) and 16 are assessed but not
  integrated, as the owner's directive requires. Each of the 16 is classified as MEANINGFUL_LATER, ADVISORY_ONLY or
  NOT_APPLICABLE_YET. Five have no real substrate for a contract to govern.
- **Live since 2026-10-04 09:19Z** on blue (:8088), green (:8098), cainstudio.online, mcpgate.online and clawx.click.
  The full SDK flow was run against each of the 5 targets (bundle LIVE_DEPLOYMENT.json).

## 2. Security

- Three defects were found and fixed in this session (E2-F1 to E2-F3). Each has a regression test that fails before
  the fix and passes after.
- Earlier in the same evolution, the attack engine found and the previous session fixed two more: receipt
  drop/duplicate/reorder in exports, and replay inputs bound only partially.
- Laundering defenses are tested for 10 classes: authority, identity, delegation, model, policy, tenant, environment,
  evidence, proof and simulation. Consensus laundering is covered by `test_consensus_is_not_authority`.
- The generated attack engine ran 1500 mutants across 23 classes with 0 findings. Accepted mutants are confined to
  documented unsigned or derived fields.
- **Open:** the direct product routes are a second path (LIMITATIONS §5). The root key is online.

## 3. Cryptography

| Item | Detail |
|---|---|
| Signatures | Ed25519 via pyca/cryptography. The SDK has a pure-Python fallback with parity tests. |
| Hashing | SHA-256 |
| Canonical form | CJ1: sorted keys, NFC only, no floats, no duplicate keys, exact bytes |
| Domain separation | `CAIN/contract/v1/*`, with 0x1F separators |
| Signature purposes | section, fingerprint, issuer, subject, invoke, receipt, revocation, binding, export head, key certificate, key revocation, and the quorum authorize/use/revoke messages |
| Key chain | root → authority-key certificates with windows. Rotation leaves a 5 s grace for in-flight signatures (found by a concurrency test). A compromise revocation invalidates every signature by that key. |
| Negative tests | malformed and zeroed signatures; altered payload, metadata, timestamps, identities and key IDs; signature substitution; cross-context reuse; forged certificates; wrong root; rotation during active contracts. The CRYPTO_TESTS.json view lists them. |

What a signature proves is stated in the `cain_contract_keys` docstring and the bundle's SIGNATURES.json. Content
integrity is one claim. Publisher identity is a separate claim, made by the pinned publisher-key attestation.

## 4. Distributed systems

| Property | Evidence | Status |
|---|---|---|
| Use bound across processes (blue and green, real OS processes) | `test_blue_green_processes_share_use_bound_and_e8_registry` | PROVEN on one host |
| Out-of-order commit ordering | E2-F3 fix + 2 tests | FIXED |
| Concurrent consume / revoke / epoch / rotation | concurrency tests (18) | PASS |
| Crash/restart persistence (state, nonces, chains, E8 sequence) | restart tests | PASS |
| Byzantine quorum, N = 1, 3, 4, 7, 10, crash and Byzantine faults separately | quorum tests (in-process replicas, fault-injecting transport) | PASS. **Not deployed.** |
| Partition → reconciliation, duplicate delivery, lossy network, replica clock skew, equivocation proofs | quorum tests | PASS (in-process) |
| Cross-host replication of contract state | — | **NOT DONE** |

Grade reasoning: the real topology (two processes on one host) is now tested and a real race was fixed. The
replicated design exists only in-process. **C → C+.** No CAP or Byzantine guarantee is claimed for production.

## 5. Enterprise readiness

Improved:
- tenant-scoped authenticated API, live;
- operator separation;
- rate limiting through containment_gate;
- error hygiene (503 without internals);
- signed audit chain plus SCITT;
- an SDK module with local verification;
- a rolling deploy with a stated rollback path.

Still missing:
- an SDK release (still 0.5.0);
- contract docs on the developer site;
- per-tenant mandatory-contract mode;
- metrics and alerting for contract denials;
- backup of the tenant contract DBs beyond the host's existing backup jobs;
- HSM-held root.

**C → C+.**

## 6. Clean-room verification

`scripts/contract_verify_offline.py` has zero CAIN imports. It agrees with the expected verdict on all 14 vectors (2
valid, 12 tampered), and the differential tests against the runtime pass. What it does and does not prove is listed in
CLEANROOM_VERIFIER/RESULTS.json. The same author wrote it, so it is not independent in authorship.

## 7. Performance (this host, 4 vCPU, SQLite WAL)

| Operation | p50 | p99 |
|---|---|---|
| invoke through E8 (SCITT evidence product) | 25.5 ms | 39 ms |
| with an N=4 quorum USE certificate (in-process) | 35 ms | 50 ms |
| binding digest | 0.03 ms | — |
| live binding build | 1.6 ms | — |
| diff | 0.23 ms | — |
| verify, no receipts | 1.5 ms | — |
| verify, 400 receipts | 417 ms | — |
| 8 threads (8 contracts) | 88 ms | 1.34 s |

The 8-thread run reached 35.8 invokes/s. Live round trips through the public domains were 70–90 ms per invoke. No
security check was removed. Concurrency throughput is the main performance gap: the decision transaction serializes
per tenant DB.

## 8. Evidence and public truth

- **Bundle:** 30 files plus the clean-room directory. There is a manifest, an ephemeral build signature, and a
  publisher countersignature with the pinned long-lived key, made from a clean worktree at the committed HEAD so that
  other sessions' uncommitted code could not be described by it. PUBLISHER_SIGNATURE_STATUS = **SIGNED** (it was
  blocked in Evolution 1).
- **Mirrors:** both E1 and E2 are byte-identical on clawx.click/evidence and on cainstudio.online and mcpgate.online
  under /proof/bundle (MANIFEST sha256 compared live).
- **History:** Evolution 1's bundle is unchanged.
- **CHANGELOG:** one new entry. Another session's uncommitted entries for 42.87–42.89 stay uncommitted. They contain
  claims this session did not verify, such as "zk-STARK / Groth16" and "nanosecond flit drops"; the zkAgent rebuild
  is actually a Pedersen + CDS range proof, and CXL is range checks. The owner should review them before they are
  committed.
- The code-stays-secret guard (`check_public_ip_exposure.py`) reports clean. The bundle publishes only sha256
  commitments to source, plus the verifier.

## 9. IP delta, reproduction cost and first-mover position (estimates with assumptions, not valuations)

What Evolution 2 added that is hard to reproduce, and why:
1. **Decision-to-commit binding re-derived from live state inside a single-use commit token.** The idea is simple.
   Getting it right is not: it has to cover all 16 fields, survive the concurrency races found here (E2-F2 and E2-F3
   appeared only under load), and keep receipts verifiable through key rotation.
2. **Failure knowledge:** 5 real defects in this evolution, each with a regression test. The corpus of what goes
   wrong is the hard-to-copy part. The code volume is not.
3. **A verifier and runtime that agree under generated mutation**, with the unsigned-field analysis documented.

| Measure | Estimate |
|---|---|
| Engineering added | about 3.0k lines of runtime, router, SDK and scripts, and about 1.5k lines of tests (1426 cases in the relevant suites). Roughly 120–200 senior-engineer hours to reproduce with the specification in hand; about 2–3× that without the failure knowledge. |
| Replacement-cost delta | **+$25–60k**, at $150–250/h fully loaded for 150–250 h |
| Technical asset value delta | small and positive. It is now deployed and usable by pilots, which E1 was not. |
| Differentiation | moderate. The prior art is close (AP2 mandates, IETF transaction tokens and attenuating tokens, Mandato), so novelty risk stays HIGH. The differentiation is the integrated, evidence-carrying implementation, not the idea. |
| Company valuation | **not derivable** from this work. It depends on customers, revenue and team, none of which changed today. |
| Five-engineer reproduction hypothesis (Frontier 20 plus this layer in 2–4 months) | still plausible for the code. The evidence and failure history add perhaps 3–6 weeks for a team that wants the same assurance. |
| First-mover delta | none claimed. Potential opportunity: a deployed, offline-verifiable contract plus commit-binding plus SCITT receipt chain for agent tool calls. |

## 10. Final grades (evidence-based; previous self-assessment in brackets)

| Area | Grade | Basis |
|---|---|---|
| Integration / enforcement | **B** [F: not routed] | live at the E8 boundary for 4 products; contracts optional |
| Security | **B+** [B] | 3 fixes, laundering suite, generated attacks with 0 findings; second path + online root remain |
| Cryptography | **B+** [B+] | key chain, rotation and compromise added; root online, no HSM, self-asserted time |
| Distributed systems | **C+** [C] | multi-process proven on one host; replication not deployed |
| Enterprise readiness | **C+** [C] | live tenant API, SDK in repo; no release, docs, metrics or HSM |
| Verification / evidence | **A-** [A-] | clean-room 14/14, publisher-signed, mirrored on 3 sites |
| Performance | **B-** | p50 25 ms single-thread; concurrency bounded at ~36/s |

No A+++ is claimed. The two items that would move grades most are deploying the quorum across the cain-mr-02 hosts
(distributed systems) and an HSM-held root plus an SDK release (enterprise).

## Quality gates (§39 of the prompt)

PASS:
- E1 re-audited
- real execution path
- E8 verified
- SDK implemented
- API live
- Frontier 20 assessed
- laundering defenses
- crypto hardening
- replay, revocation and concurrency tests
- tenant tests
- chaos tests
- clean-room verifier
- performance measured
- publisher signature resolved
- bundle signed
- CHANGELOG
- 3 mirrors
- no history overwritten
- no stubs added
- no unexplained authority escalation
- no hash mismatches

PARTIAL:
- distributed hardening: the replicated design is not deployed;
- enterprise readiness;
- full regression: 1453 pass; the 2 failures in `test_public_sdk_is_thin` predate E2 and come from SDK 0.5.0's size
  and its optional cryptography import.
