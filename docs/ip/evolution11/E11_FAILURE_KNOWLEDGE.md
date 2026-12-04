# CAIN-42 Evolution 11: Failure Knowledge

Each entry records a real failure found during E11, with its regression test. None is fabricated.

## E11-F1: SCITT evidence is not bound to a tenant

| Field | |
|---|---|
| Failure | The SCITT signed tree head covers `{log_id, tree_size, root_hash, timestamp, key_id}`. `log_id` is random per database. The auditor pack's `tenant_digest` is unsigned. Tenant B's valid pack, relabelled as tenant A's, passes `auditor_pack_verify.py`. |
| Root cause | The log was designed per deployment; tenancy was added around it, not into the signed data. |
| Subsystem | SCITT clearinghouse, auditor pack |
| Exploitability | An operator, or anyone handing an auditor a pack, can present one tenant's evidence as another's. The auditor cannot tell from signed data. |
| Detection | E11 baseline reading of `checkpoint_body`; demonstrated by `test_pack_substitution_across_tenants_is_detected` (the lone pack verifies). |
| Remediation | **Witnessed checkpoints** (`cain_external_trust.CheckpointPublisher`) sign the tenant digest, stream, sequence and previous digest around the exact SCITT tree head. The E11 auditor reports `VERIFIED_TENANT_BINDING` only when the pack's tree head is in a witnessed chain for that tenant. The SCITT format itself is unchanged. |
| Regression test | `tests/test_external_trust.py::test_pack_substitution_across_tenants_is_detected` |
| Recurrence risk | High for any new evidence stream: anything signed must name its tenant. |

## E11-F2: SDK 0.6.0 consented to terms it did not request

| Field | |
|---|---|
| Failure | `cainstudio.contracts.create()` signed the agent's consent after checking only that the fingerprint matched the returned body and that the agent ID was right. A server that widened the terms and **re-hashed** them got a valid consent signature. |
| Root cause | The tamper test only covered a server that did not recompute the fingerprint. |
| Subsystem | SDK `cainstudio/contracts.py` (Evolution 2 client, shipped in 0.6.0) |
| Exploitability | It needs a malicious or compromised server. Authority is still capped by RIG at authorize. The consent signature would attest to a wider contract than the agent asked for: more uses, a broader resource, no conditions, a longer window, no evidence requirement. |
| Detection | E11 Phase 17 SDK audit |
| Remediation | `_terms_differ()` compares action, resource, max_uses, ttl, conditions, pinned request, evidence, purpose and annotations before consenting. **Fixed in the repository; NOT released.** The 0.6.0 wheel on `/simple` still has the gap; 0.6.1 needs a release decision. |
| Regression test | `tests/test_sdk_contracts.py::test_sdk_refuses_a_self_consistent_wider_server_contract` (5 cases). Fail-before was confirmed: 5 failed with the check disabled, 5 pass with it. |
| Recurrence risk | Medium: any client that signs what a server returns. |

## E11-F3: fault-injection tests silently stopped injecting

| Field | |
|---|---|
| Failure | `tests/test_sdk_conformance.py` forged SCITT consistency proofs by patching the module function `consistency_proof`. Commit 1a204d6 moved proof generation to `SCITTClearinghouse._consistency_proof`, so the patch no longer reached the server. The "forged proof is detected" check then failed because nothing was forged. |
| Root cause | The test patched an implementation detail, not the seam the server uses. |
| Exploitability | none. The detection code is intact. The risk was a false sense of safety: a refactor that drops the check would no longer be caught. |
| Detection | E11 full regression run |
| Remediation | `_forge_consistency()` patches both the old function and the method actually used. |
| Regression test | `test_detects_a_forged_consistency_proof`, `test_cli_conform_exit_codes` (19/19) |

## E11-F4: a witness forgot a revocation when it refused the checkpoint that carried it (own defect, fixed before commit)

| Field | |
|---|---|
| Failure | The customer witness applied a new trust-root manifest inside the same transaction as the checkpoint. A checkpoint refused for KEY_REVOKED rolled back the manifest too, so the witness "forgot" the revocation. A replay with the old manifest was then accepted as current. |
| Remediation | Manifest updates commit on their own, before the checkpoint is judged. |
| Regression test | `test_witness_refuses_after_checkpoint_key_revocation` (the old manifest now gives MANIFEST_ROLLBACK) |

## E11-F5: a witness export could be truncated at the front (own defect, fixed before commit)

| Field | |
|---|---|
| Failure | Cosignatures were independent. Dropping the first entries of an export and relabelling sequences was not detected. |
| Remediation | Cosignatures are hash-chained (`witness_prev`). An export must start at the witness's first cosignature, and entry labels must match the signed sequence. |
| Regression test | `test_witness_export_tampering_is_detected` |

## Known limitation, recorded as knowledge (not a bug)

**A full host compromise is invisible to a lone pack.** An attacker with every key rebuilds the log and re-signs it.
`auditor_pack_verify.py` accepts it, which is correct given its inputs. Only a copy held elsewhere (the customer
witness) detects it, and only for history that witness saw before the compromise.
Test: `test_full_host_compromise_rewrite_is_invisible_to_a_lone_pack_but_caught_by_the_witness`.
