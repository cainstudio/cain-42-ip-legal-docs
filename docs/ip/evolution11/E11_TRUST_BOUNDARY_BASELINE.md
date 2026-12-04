# CAIN-42 Evolution 11: Trust Boundary Baseline (before E11)

**Date:** 2026-10-04 · **Session:** -78 · **Scope:** the 4-product contract fabric and its evidence: SCITT log,
contract receipts, auditor pack, E10 attestations, publisher bundles. Method: read the code and the key paths. Prior
reports were not relied on.

## 1. Who does what (all on one operator host)

| Question | Answer (measured) |
|---|---|
| Who **generates** evidence? | The gateway process: `cain_scitt_clearinghouse` (statements), `cain_governance_contract` (decision/execution receipts), E10 `cain_attestation_runtime` (attestations) |
| Who **signs** evidence? | The same process. SCITT notary key (`CAIN_HMAC_KEY_DIR/scitt_notary_ed25519.pem`), contract key ring (`key_dir()/contract_keys/`, root `/root/.cain-contract-root/root_ed25519.pem`), E8 key per tenant dir, E10 attestation key (`key_dir()/e10_attestation/`) |
| Who **stores** evidence? | The same host: per-tenant SQLite under `/app/data` |
| Who **verifies**? | Anyone, offline. `auditor_pack_verify.py`, `scitt_verify_offline.py` and `contract_verify_offline.py` import no CAIN code. They are published at `/proof/bundle/auditor-kit/`. |
| Who **controls keys**? | The operator (root on the host). Domain separation keeps purposes apart in software; nothing separates them from the host (E10 `KEY_SEPARATION.md`). |
| Who controls the **runtime, checkpoints, database, deployment**? | The operator, on the same VPS. Blue/green gateways share `/app/data`. |
| Who **publishes** bundles? | The operator, by hand, from a clean worktree, with `/root/.cain-publisher/publisher_ed25519.pem`. The public key is published on the same three sites it signs for. |

## 2. What an external auditor can verify today

- Every receipt in a pack is in ONE signed SCITT tree head (RFC 9162 inclusion), and the receipts are contiguous.
- The log only grew between two tree heads, **if** the auditor kept the earlier one (consistency proof).
- Contract exports: canonical form, fingerprints, issuer and subject signatures, receipts, replayed decisions.
- That the pack was not edited after export.

## 3. What the auditor still has to trust

| Trust assumption | Why |
|---|---|
| The keys in the pack are the operator's real keys | They are carried in the pack itself (SELF_ASSERTED) unless pinned. The only place to pin them from is the operator's own sites. |
| The log the auditor saw is the log | A host compromise can rebuild the whole log and re-sign it with the real notary key. Without an earlier checkpoint held by someone else, a rewrite is invisible (§5). |
| The pack belongs to the tenant it says | **E11-F1:** a SCITT tree head signs `{log_id, tree_size, root_hash, timestamp, key_id}`. `log_id` is random per database. The pack's `tenant_digest` is **unsigned**. Nothing cryptographic ties a log to a tenant. |
| The recorded events happened | Never established. Integrity is not truth. |
| Key revocation history | No signed key-lifecycle record exists for the SCITT notary, E10 or publisher keys. The contract key ring has root-signed rotation and revocation. |

## 4. UNKNOWN

- Whether any customer keeps earlier checkpoints: no customer witness exists.
- Key custody beyond file permissions: no HSM, KMS or escrow.
- Whether published public keys were ever substituted. There is no out-of-band channel to compare against.

## 5. Compromise model at baseline

| Attacker can modify | Detected by | Without an outside copy |
|---|---|---|
| a SCITT row (no re-signing) | receipt inclusion fails | yes |
| a contract row | E10-final `cain_store_integrity` (MAC chain) | yes, unless the MAC key was read |
| a generated pack in transit | pack verifier | yes |
| the whole log, re-signed with the real notary key | **nothing** | **no** |
| a truncated log, re-signed | **nothing** | **no** |
| the published key files | **nothing** | **no** |

E11 targets the bottom three rows. The fix cannot be "more signatures from the same host". It must put a copy and
a key somewhere the operator does not control.
