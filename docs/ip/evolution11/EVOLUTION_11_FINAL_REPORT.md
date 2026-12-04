# CAIN-42 Evolution 11: External Trust, Independent Verification and Continuous Assurance — Final Report

**Date:** 2026-10-04 · **Scope:** the 4-product contract fabric (RIG, OpenShell, MemVault, SCITT) and its evidence,
per the owner's 30-day directive.
**Authors:** session -78 built most of E11, then left without committing. A later session reran everything, fixed one
doc defect and finished this report and the results. Every number below comes from files in `results/` or from
the test manifest.

## 1. Executive summary

E11 does **not** make CAIN independently trusted. All trust roots are still on the operator's host. What E11 adds
is the machinery that lets someone other than the operator check CAIN's evidence, and it says exactly what that
person still has to trust:

- **Key purposes and roles.** There are 10 purposes, and each artifact type is bound to exactly one of them. A role
  separation table marks combinations as MAY, SHOULD_NOT or MUST_NOT. The key lifecycle has 7 states; revocation and
  compromise are sticky across manifest versions.
- **Trust-root manifests.** Each manifest is versioned, hash-chained and root-signed. A pin records how the root was
  obtained. A root fetched from the operator's own site is reported as `OPERATOR_CONTROLLED_TRUST_ROOT`.
- **Witnessed checkpoints.** These wrap SCITT's signed tree head with the tenant, stream, sequence, previous
  checkpoint and state roots. This fixes **E11-F1**: before E11, a pack could be relabelled as another tenant's.
- **A customer-held witness** (`scripts/customer_witness.py`, zero CAIN imports). It replicates checkpoints, cosigns
  them, and detects rollback, fork, gap, replay and front truncation.
- **One offline auditor command** (`scripts/e11_audit_verify_offline.py`, zero CAIN imports). It returns a
  multi-status `CAINAuditResult` and a 12-dimension assurance vector, never a bare PASS. It also does an
  audit-period delta.
- **A continuous-assurance state machine** fed by E10 verdicts, with expiry. REVOKED is terminal.
- **One real SDK defect found and fixed in the repository (E11-F2).** The fix is not released yet.

The most important result is the compromise analysis. An attacker holding every key on the host can rebuild the
log and re-sign it, and a lone auditor pack still verifies. A customer witness that saw earlier history reports
`FORK` (`results/COMPROMISE_DEMO.json`). Only a copy held somewhere the operator does not control detects a full
host compromise. E11 builds that copy, but **no customer runs one yet**.

## 2. Previous-state baseline

See `E11_TRUST_BOUNDARY_BASELINE.md`. In short:
- One operator controls the runtime, the log, every signing key, the database, deployment and publishing.
- The verifiers were already zero-import.
- The SCITT tree head did not name a tenant (F1).
- There was no signed key-lifecycle record for the notary, E10 or publisher keys.

## 3. Trust boundary map

| Role | Today's holder | E11 rule |
|---|---|---|
| Runtime, evidence producer, evidence signer, checkpoint signer | operator host | MAY share a holder; separate keys by purpose |
| Publisher | operator host (clean worktree, same machine) | SHOULD_NOT share the runtime host |
| Trust root | operator host (`/root`, outside the repo) | SHOULD_NOT be on the runtime host |
| Witness | **none deployed** | MUST_NOT be the runtime or the checkpoint signer |
| Auditor | **none engaged** | MUST_NOT be the runtime or the trust root |
| Verifier | anyone (zero-import tools) | — |

## 4. Key architecture

- `cain_external_trust.py`: `PURPOSES` (10), `ARTIFACT_PURPOSE` (one purpose per artifact type).
- Lifecycle: GENERATED, ACTIVE, ROTATING, REVOKED, EXPIRED, COMPROMISED, RETIRED. Only legal transitions are allowed.
- A signed artifact binds type, purpose, algorithm, key id, version, tenant, environment, time, validity, digest and
  signature, under the domain separator `CAIN/e11/v1/signed-artifact`.
- Historical policy:
  - A revoked key still verifies artifacts signed **before** its revocation, if the policy permits it.
  - A COMPROMISED key verifies nothing, not even history.
- Tests:
  - `test_signature_purpose_cannot_be_substituted`
  - `test_algorithm_confusion_is_refused`
  - `test_revoked_key_cannot_validate_a_new_protected_artifact_but_history_follows_policy`
  - `test_compromised_key_validates_nothing_even_historically`

## 5. External trust model

- Pins are labelled `EXTERNAL_CHANNEL` or `CAIN_PROVIDED`.
- The auditor reports `TRUST_ROOT_EXTERNALLY_PINNED`, `OPERATOR_CONTROLLED_TRUST_ROOT` or `TRUST_ROOT_UNVERIFIED`.
  It never reports "independent".
- A forged manifest that is self-consistent but not signed by the pinned root fails
  (`test_self_consistent_forged_manifest_fails_against_the_pinned_root`).
- A manifest rollback (older version, or a revocation that disappears) is refused.
- **Limitation:** the only public place to obtain the root is the operator's own three sites. An out-of-band channel
  (an email from the customer's security contact, a signed letter, a customer-held copy) is a process, not code.

## 6. Auditor workflow

1. The customer exports a pack (`POST /fabric/scitt/auditor-pack`, live since 72ee3df).
2. The customer obtains the trust root out of band.
3. The auditor runs `e11_audit_verify_offline.py`. It needs no CAIN runtime, server, credentials, database, network
   or CAIN imports. `test_auditor_runs_with_the_repo_blocked` runs it with the repository blocked from import.

Example results:
- `results/AUDIT_RESULT_NO_EXTERNAL_INPUTS.json`: the pack alone. It gives TRUST_ROOT_UNVERIFIED, tenant binding
  NOT_VERIFIED and external corroboration NOT_VERIFIED.
- `results/AUDIT_RESULT_FULL.json`: with a pinned root, witnessed checkpoints and a witness export. It gives
  VERIFIED_TENANT_BINDING and corroboration PARTIALLY_VERIFIED.
- `results/AUDIT_RESULT_OPERATOR_PROVIDED_ROOT.json`.

## 7. Evidence provenance

The chain is: event → SCITT receipt → SCITT tree head → witnessed checkpoint → (witness cosignature) → auditor
pack → CAINAuditResult. Contract exports carry their own fingerprints and signatures.

Every audit result carries:
- `NOT_VERIFIED_EVENT_TRUTH`
- `"grants_authority": false`
- the statement "integrity and consistency of recorded evidence under the stated trust roots; it does not prove
  that recorded events happened, and it is not a certification".

## 8. Multi-witness model

`corroboration()` counts k-of-n valid cosignatures over a checkpoint digest. Agreement raises
`external_corroboration` and nothing else. **E11-003** (witness agreement cannot grant authority) is checked
structurally: no E11 object is an input to `decide()`.

## 9. Customer witness

`customer_witness.py` supports init, observe, export and verify-export. It keeps an append-only SQLite store; the
`test_witness_store_is_append_only` triggers enforce this. It checks:
- manifest pin and anti-rollback
- checkpoint purpose and key state
- tenant digest
- SCITT tree head under the pinned notary keys
- sequence and previous digest (GAP / FORK / DUPLICATE / ROLLBACK)
- RFC 9162 consistency proofs
- timestamp monotonicity

Cosignatures are hash-chained (F5). Manifest updates commit before a checkpoint is judged (F4).

## 10. Checkpoint architecture

`CheckpointPublisher` binds:
- tenant digest, stream, sequence, previous checkpoint digest
- the exact SCITT tree head
- contract-state root and revocation-state root (`NOT_PROVIDED` when absent)
- signer, trust domain, algorithm version

It refuses to checkpoint a shrunken log (`test_publisher_refuses_to_checkpoint_a_shrunken_log`).
**External timestamping or third-party anchoring: NOT IMPLEMENTED.**

## 11. Governance attestation

E10 attestations (fingerprints for agent, authority, contract, package, policy, runtime and dependencies) already
bind to receipts in the live contract path (7a75b62). E11 consumes E10 verdicts in the assurance machine. **E10
attestations are not yet inside the auditor pack**; the delta reports `attestations_stale: NOT_IN_PACK`.

## 12. Continuous assurance

`AssuranceRecord` has the states UNASSESSED, ASSESSED, VERIFIED, STALE, DRIFTED, REVALIDATION_REQUIRED, REVOKED,
QUARANTINED, UNKNOWN and FAILED. Rules:
- Expiry is applied on every read.
- E10 CONTINUE renews; REVERIFY_REQUIRED goes to STALE and then REVALIDATION_REQUIRED; CONTAIN goes to QUARANTINED;
  UNKNOWN goes to UNKNOWN.
- REVOKED is terminal. A new lifecycle is a new record that `supersedes` the old one.
- `current()` is an input a policy may require. It never authorizes.
- **Not wired into a live route.**

## 13. Database compromise analysis

| Attacker can modify | Detected by | Without an outside copy |
|---|---|---|
| a SCITT row (no re-signing) | receipt inclusion fails (`test_database_row_edit_breaks_receipts`) | yes |
| a contract or RIG row | E10-final `cain_store_integrity` | yes, unless the MAC key was read |
| a generated pack | pack verifier, 8 mutation classes (`test_malicious_pack_mutations_are_detected`) | yes |
| the whole log, re-signed with real keys | **customer witness only** (FORK) | **no** |
| a truncated log, re-signed | customer witness (ROLLBACK) | **no** |
| published key files | a pin obtained out of band | **no** |

## 14. Runtime compromise analysis

A compromised runtime holds the notary, checkpoint, contract and E10 keys, because they are all on one host. It can:
- sign any future evidence
- re-sign the past

What a witness that observed earlier checkpoints still constrains is history **before** the compromise. Future
evidence from a compromised runtime is indistinguishable from honest evidence. **This is a fundamental limitation**
until keys move to hardware or a separate host.

## 15. Cross-tenant results

- F1 is fixed for audits that include witnessed checkpoints (`test_pack_substitution_across_tenants_is_detected`).
- A wrong tenant or a wrong root gives FAILED (`test_wrong_trust_root_and_wrong_tenant`).
- **A lone pack still cannot detect relabelling.** The SCITT format is unchanged, and the pack's `tenant_digest` is
  still unsigned.

## 16. Clean-room verification

- `test_e11_tools_import_nothing_from_cain` checks the AST imports of `e11_audit_verify_offline.py`,
  `customer_witness.py`, `auditor_pack_verify.py` and `scitt_verify_offline.py`.
- `test_auditor_runs_with_the_repo_blocked` checks it at runtime.
- **Not done:** a second, independently structured verification path, as Phase 13 asked.

## 17. Adversarial results

The adversarial tests cover:
- 8 pack mutations: deleted, duplicated, reordered, altered receipt, altered checkpoint, timestamp, signature
  substitution, injected event
- witness: gap, replay, missing proof, wrong tenant, wrong-purpose key, post-revocation, export tampering, front
  truncation
- trust roots: wrong root, forged manifest, manifest rollback
- keys: algorithm confusion, purpose substitution, expired, wrong tenant, wrong environment

All are detected deterministically.

## 18. Performance

Measured on the shared 4-vCPU host at load average around 20–25 (`results/BENCHMARK.json`). Do not extrapolate.

| Operation | p50 | p95 | p99 |
|---|---|---|---|
| manifest verify | 0.26 ms | 0.53 ms | 1.37 ms |
| key-rotation validation | 0.28 ms | 0.63 ms | 0.81 ms |
| checkpoint publish | 1.8 ms | 2.5–2.7 ms | — |
| witness observe with consistency proof | 2.6 ms | 4.5 ms | — |
| evidence register | 2.0 ms | 5.0 ms | 7.7 ms |
| auditor-pack verify, 100 statements | 38 ms | — | — |
| auditor-pack verify, 1000 statements | 284 ms | — | — |
| full E11 audit, 100 statements | 64 ms | — | — |
| 4 concurrent auditors, 100 statements | 292 ms wall | — | — |
| 4 concurrent auditors, 1000 statements | 1475 ms wall | — | — |

## 19. Full regression results

The E11 and SDK files pass 170/170. The 4-product governance regression (34 files, one at a time) is recorded in
`E11_TEST_MANIFEST.json` and in §19a, appended after the run.

## 20–21. Bugs discovered and fixed

See `E11_FAILURE_KNOWLEDGE.md`.

| Bug | Status |
|---|---|
| F1: tenant not in signed SCITT data | fixed for witnessed audits |
| F2: SDK consented to wider re-hashed server terms | fixed in the repository, **not released** (0.6.0 on `/simple` still has it) |
| F3: fault-injection tests stopped injecting after 1a204d6 | fixed |
| F4, F5: own defects | fixed before commit |
| claim-guard hit on a "root-c…" wording in the baseline doc | reworded |

## 22. Known limitations

- Every key and trust root is on the operator host.
- No HSM or KMS.
- No customer witness is deployed.
- No external timestamp or anchor.
- The E11 library is not routed: no API endpoint serves manifests, witnessed checkpoints or assurance records.
  The CLI is `scripts/cain_audit.py`.
- E10 attestations are not in the auditor pack.
- There is no second verifier path.
- The SDK fix is unreleased.

## 23. UNKNOWN

- Whether published public keys were ever substituted.
- Key custody beyond file permissions.
- Event truth of any recorded statement.
- Whether any customer will run a witness.

## 24. Public claim matrix

| Claim | Status |
|---|---|
| Auditor packs verify offline with zero CAIN imports | VERIFIED (tests + live kit since 72ee3df) |
| Witnessed checkpoints bind tenant, sequence and previous checkpoint | TESTED, not deployed |
| Customer witness detects a full-host rewrite of history it saw | TESTED on a scratch tenant (DEMONSTRATED) |
| Independent trust root | **NOT IMPLEMENTED**: OPERATOR-CONTROLLED TRUST ROOT |
| An audit or verification by an outside party | **NONE has happened** |
| Event truth | NOT VERIFIED (by design) |

## 25. Pilot readiness

The $2,500 pilot can add one concrete step: during the setup call, the customer installs `customer_witness.py` on
their own machine and pins the root from that call. Each weekly auditor pack is then audited with their witness
export.

This needs a route or job that emits witnessed checkpoints for the pilot tenant. **NOT BUILT.** It is the smallest
next step that turns E11 into a customer outcome.

## 26. Commercial surface

**CAIN Governance Assurance:**

| Component | Status |
|---|---|
| auditor pack | IMPLEMENTED, live |
| offline E11 audit | IMPLEMENTED, CLI |
| customer witness | IMPLEMENTED, not run by a customer |
| trust-root management | IMPLEMENTED, library + CLI |
| audit delta | IMPLEMENTED |
| Studio, MCPGate and ClawX surfaces | PLANNED |

## 27. Reproduction cost

E11 is about 570 library lines plus about 1.1k lines of zero-import tools and about 700 test lines. A competent
engineer who knows RFC 9162 and Ed25519 could rebuild the mechanism in **3–6 engineer-weeks** (≈ $25k–$60k loaded).
The harder-to-copy part is the compromise analysis and the precise statement of what is and is not proven, and
that is published, so it is not a moat. The moat only appears if customers run witnesses and their history
accumulates.

## 28. IP development analysis

Candidates to raise with counsel (no legal conclusion here):
- tenant-binding witnessed checkpoints around an unmodified SCITT tree head
- purpose-bound signed artifacts with sticky revocation across manifest versions
- a multi-status audit result that structurally cannot express "PASS"

Prior art is heavy: Certificate Transparency witnesses, Sigstore and TUF. Expect the value to come from
integration, not novelty.

## 29. E12 recommended architecture

E12 was built in parallel; see `docs/ip/evolution12/`. Its recommendation to bind conformance results to an E11
trust root and accept customer-signed results remains open.

For E11 itself, the next steps in order are:
1. Emit witnessed checkpoints per tenant from the live gateway (needs a deploy).
2. Put E10 attestations in the auditor pack.
3. Release SDK 0.6.1 with F2.
4. Move the publisher and trust-root keys off the runtime host.

## Acceptance gates

| # | Gate | Status |
|---|---|---|
| 1 | Trust boundaries documented | PASS |
| 2 | Integrity distinguished from truth | PASS |
| 3 | Self-attestation distinguished from independent verification | PASS |
| 4 | Key purposes separated | PASS |
| 5 | Trust-root substitution detected | PASS |
| 6 | Revocation enforced | PASS |
| 7 | Historical semantics documented | PASS |
| 8 | Offline pack verification | PASS |
| 9 | Zero-import verifier | PASS |
| 10 | Fingerprints independently checked | **PARTIAL**: E10's own verifier, not inside the E11 audit |
| 11 | Stale attestation cannot authorize | PASS, via E10 in the live path |
| 12 | Revocation cannot be undone by rollback | PASS |
| 13 | Cross-tenant isolation | **PARTIAL**: needs witnessed checkpoints |
| 14 | Database compromise tested | PASS |
| 15 | Mutations detected | PASS |
| 16 | Full regression | see §19a |
| 17 | No unresolved security-critical issue | **F2 unreleased** (medium; RIG still caps authority) |
| 18 | Public evidence matches implementation | bundle publish pending |
| 19 | Claim labels | PASS |
| 20 | No false audit claims | PASS |

## 19a. Full 4-product governance regression (run 2026-10-04, after commit)

34 test files were run one at a time, each in its own scratch data directory. Result: **2,572 tests, 3 failures,
0 errors, 1 skipped.**

| Failure | Cause | Status |
|---|---|---|
| `test_external_trust::test_e11_and_e12_documents_pass_the_claim_guard` | two phrases in this report | fixed in this commit (65/65) |
| `test_public_sdk_is_thin::test_sdk_imports_only_stdlib_itself_and_optional_langchain` | `sdk/python/src/cainstudio/_ed25519.py` imports `cryptography` | **pre-existing, not E11**; the test's thin-SDK rule and the shipped SDK disagree; owner decision |
| `test_public_sdk_is_thin::test_sdk_is_small` | SDK is 4,301 lines against a 2,000 limit (E11-F2 added 23) | **pre-existing** (≈4,280 before E11) |

Gate 16 is therefore **NOT fully met**: 2 pre-existing SDK-shape failures remain open.
