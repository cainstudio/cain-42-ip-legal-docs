# NUMBERED, SINGLE-USE AUTHORIZATION RECEIPTS WITH A SHARED NONCE LEDGER AND TIME-BOXED REVOCATION LIFT

## CROSS-REFERENCE TO RELATED APPLICATIONS

None. This draft is related to the applicant's concurrently prepared applications concerning quorum-committed authorization snapshots, monotonic goal attenuation, Byzantine-replicated governance, quorum-authorized kernel execution, and a governed shared-memory fabric, but does not claim priority to them.

## FIELD

The present disclosure relates to computer security, and more particularly to authorization receipts for actions proposed by autonomous software agents, to single-use capability tokens whose replay is prevented across independent processes, and to the governed recovery of a revoked principal through a threshold-signed, epoch-bound, time-boxed and quota-limited lift.

## BACKGROUND

An authorization service can record a decision, but a record is not a permission. A resource that is asked to perform a consequential action needs a way to know that a specific decision authorized this specific action, exactly once, within a short window, and that the authorization has not been replayed, forged, or silently widened. Audit logs and signed decision records establish what was decided; they do not prevent a second use of the same decision.

Capability tokens and bearer tokens can be made short-lived and single-use by recording a nonce. In a single process this is straightforward. In a deployment with several independent worker processes, a per-process cache is not a replay defense: each process sees its own cache and the same token can be spent once per process. A shared database can close the gap, but a naive read-then-write is racy, and a token whose principal has been revoked may still be spent before the revocation view propagates.

A kill switch is only useful if it can be undone safely. A permanent revocation is operationally dangerous: a false positive can stop a mission, a customer, or an entire fleet. A break-glass path that is unbounded, unapproved, or unrecorded is worse than no path. What is needed is a recovery primitive in which two distinct external approvers can lift a live revocation for a bounded time, for one epoch, under a signed policy and a quota, with every lift recorded in an append-only, policy-bound ledger, and with the lift refused entirely if an independent anchor cannot commit it.

There is therefore a need for (i) a numbered receipt that is bound to a signed decision record and is redeemable exactly once, (ii) a cross-process single-use capability token with a shared nonce ledger and a per-call revocation check, and (iii) a time-boxed, threshold-signed, quota-limited and policy-bound revocation lift that fails closed.

## SUMMARY

In one aspect, a method issues an authorization receipt for a recorded decision. A decision record is canonicalized and a record hash is computed. A predicate determines whether the record authorizes an action. The predicate is true only when the verdict is exactly ALLOWED, the decision is not blocked, the decision is enforcing, no stage of the decision records a deny, hold, error or unavailable result, and the record is signed. A receipt body is formed comprising a receipt identifier, a globally monotonic receipt number, a human-readable label derived from the number, a decision identifier, a tenant identifier, the verdict, an authorization flag set from the predicate, the record hash, an issue time, an expiry time and a signing-key identifier. The body is signed with a private key of the deployment, and the receipt is returned.

In another aspect, a resource redeems the receipt. Redemption verifies the signature against a pinned public key, verifies that the receipt is bound to the decision and record presented, verifies that the receipt is inside its validity window, verifies that the authorization flag is true, and verifies that the receipt's resource matches the resource being performed. Redemption then inserts the receipt identifier into a single-use table under a uniqueness constraint. A first insert returns ACCEPTED; a duplicate insert returns REPLAYED; a non-authorizing receipt returns NOT_ALLOWED; an expired receipt returns EXPIRED; a mismatched binding returns MISMATCH. The insertion is atomic, so two concurrent redeemers cannot both succeed.

In another aspect, a capability token is issued for a principal, a capability, a resource and a context digest. The token comprises an issue time, an expiry time, a nonce and a signature. The token is consumed by an issuer that maintains, or connects to, a shared nonce store. Consumption performs an atomic insert of the nonce into the shared store; exactly one process wins, and every other process receives a replay refusal. When the issuer is configured with the shared store, the nonce claim and the token verification are performed against the same store, so independent worker processes share one replay domain.

In another aspect, a revocation epoch is maintained for each principal in the shared store. A per-call check reads the current epoch before the token is consumed. A revoked principal's token is refused before the nonce claim, so a token minted before the revocation cannot be spent after it. The check is opt-in and fail-closed when the store is unavailable.

In another aspect, a revocation lift is governed. A lift request identifies a principal, the live revocation epoch, a not-after time, two or more distinct approvers, a nonce, a reason and a ticket. The method verifies that the request is signed by each approver, that the approvers are distinct, that the not-after time does not exceed a configured maximum, that the principal is currently revoked at exactly the identified epoch, that the lift is the first lift for that epoch, that a lifetime quota and a rolling-window quota are not exceeded, and that a signed policy authorizes the lift. The policy is signed by a policy administrator that is distinct from the lift approvers. A successful lift is recorded as an entry in an append-only, hash-chained ledger, the entry binding the policy hash. The lift is accepted only after an independent anchor commits the entry or its batch; an unreachable, unauthenticated or non-accepted anchor refuses the lift and writes no ledger row.

In another aspect, a policy administrator is rotated by a statement signed by both the outgoing and the incoming administrator. A policy signed by a rotated-out administrator is refused. A lift signed by a principal that has been rotated out is refused.

In another aspect, multiple lift entries are committed to one anchor in a batch. A batch Merkle root is computed over the entry commitments, one anchor call commits the root, and each entry stores its inclusion proof. A crash between the anchor and the ledger write is recovered by reclaiming the batch under a lease with the same batch identifier and the same commitments, so the Merkle root is unchanged.

Further aspects include a system and a non-transitory computer-readable medium configured to perform the method.

## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1 is a block diagram of a decision service, a receipt issuer, a resource redeemer and a single-use redemption table.

FIG. 2 is a flow diagram of the authorization predicate and the receipt body.

FIG. 3 is a sequence diagram of a first redemption and a replay refusal.

FIG. 4 is a block diagram of a capability issuer, a shared nonce store and independent worker processes.

FIG. 5 is a flow diagram of the per-call revocation epoch check.

FIG. 6 is a flow diagram of a threshold-signed, epoch-bound, time-boxed, quota-limited lift.

FIG. 7 is a block diagram of the policy administrator and the append-only policy-bound lift ledger.

FIG. 8 is a sequence diagram of batched anchoring with per-entry inclusion proofs.

## DETAILED DESCRIPTION

The following description sets out embodiments with reference to a reference implementation. Specific values, names and formats are examples and do not limit the disclosure.

### 1. Receipt issuance (FIGS. 1–2)

A decision service 102 records a decision. The decision comprises at least a decision identifier, a tenant, a verdict, a set of stage results, and a signature. The stages include identity, intent, authority, policy, risk, trust, verification, approval, consensus, egress, tool arguments, artifacts and mission. Each stage result is one of allow, deny, hold, error, unavailable or not-applicable.

A receipt issuer 104 canonicalizes the decision record. In one embodiment canonicalization is RFC 8785-style JSON with sorted keys and no insignificant whitespace. The issuer computes a record hash over the canonical bytes with a domain-separation tag.

An authorization predicate 106 returns true only when all of the following hold: the verdict is exactly ALLOWED; the decision is not blocked; the decision is enforcing; no stage records deny, hold, error or unavailable; and the record signature verifies. A decision that is ALLOWED but whose consensus stage is deferred is not authorizing.

The issuer forms a receipt body. In one embodiment the body comprises: `schema`, `seal_id`, `seal_number`, `seal_label`, `decision_id`, `tenant`, `verdict`, `authorizes`, `record_hash`, `stages`, `issued_at`, `expires_at`, `key_id`, and a scope note. The `seal_number` is drawn from a global monotonic sequence shared by all decisions of the deployment. The `seal_label` is derived from the number, for example `OMEGA-000000123`. Gaps in the sequence are numbers assigned to other decisions; the sequence is not per-tenant.

The issuer signs the canonical body with an Ed25519 private key. The signature and the key identifier are returned with the body. The receipt is also stored, or is reconstructible from the decision record, so an auditor can verify it later.

The validity window is short. In one embodiment the default is 30 seconds and the maximum is 3600 seconds, configurable by an environment variable. The window is part of the signed body, so a verifier cannot extend it.

### 2. Redemption (FIG. 3)

A resource 108 that wants "no receipt, no action" calls a redemption function with the receipt, the decision record, the pinned public keys, a resource identifier and a redemption store.

Redemption performs, in order:
1. Parse and schema-check the receipt.
2. Verify the signature against the pinned key identified by `key_id`.
3. Verify the receipt's `record_hash` equals the hash of the presented decision record.
4. Verify the receipt's `decision_id` and `tenant` match the presented record.
5. Verify the current time is within `[issued_at, expires_at]`.
6. Verify `authorizes` is true.
7. Verify the resource identifier matches the receipt's scope.
8. Insert `seal_id` into a redemption table with a primary-key or unique constraint.

The insert is the single-use point. A first insert returns ACCEPTED. A duplicate-key error returns REPLAYED. A failure at any earlier step returns a typed refusal and no insert. In one embodiment the table is `omega_seal_redemptions(seal_id PRIMARY KEY, decision_id, tenant, resource, redeemed_at)`.

A non-authorizing receipt is a signed NO. It may be stored for audit, but it can never be redeemed. This lets every decision carry a receipt without turning a denial into a permission.

### 3. Cross-process single-use capability (FIG. 4)

A capability issuer 110 issues a token for a principal, a capability, a resource and a context digest. The token comprises at least `schema`, `principal`, `capability`, `resource`, `context_digest`, `issued_at`, `expires_at`, `nonce` and `signature`.

The issuer is configured with a shared nonce store. In one embodiment the store is a SQLite database in WAL mode with a table `jit_nonces(nonce PRIMARY KEY, expires_at, consumed_at)`. Consumption performs `INSERT OR IGNORE` in a transaction. Exactly one process inserts; every other process observes the existing row and returns a replay refusal. The shared store is the replay domain, not the process.

The issuer may be run with no shared store for a single-process deployment. In that case the in-process cache is used, and the implementation states that the replay guarantee is process-local. The shared-store mode is the claimed cross-process mode.

The token is short-lived. In one embodiment the default TTL is 30 seconds. The token is bound to the context digest, so a token minted for one action cannot be used for another.

### 4. Per-call revocation epoch (FIG. 5)

A revocation epoch is maintained for each principal in the shared store. The epoch is a monotonically increasing value written when the principal is revoked. A per-call check reads the epoch before the token is consumed. If the principal is revoked at the current epoch, the token is refused with a typed reason before the nonce claim. The check is performed on every call, not only at token issuance.

When the check is enabled and the shared store is unavailable, the call fails closed. The implementation does not treat an unavailable revocation store as "not revoked".

The revocation is permanent for the epoch. The ledger records the revocation as an event, and a later lift does not erase the event; it creates a time-boxed exception as described in Section 5.

### 5. Governed lift (FIG. 6)

A lift request comprises at least: principal, revocation epoch, not-after time, approvers, nonce, reason, ticket, and a policy hash. The request is canonicalized and each approver signs it.

The issuer verifies:
- the number of distinct approvers is at least two;
- no approver is the principal and no approver is the policy administrator;
- each signature verifies against the approver's registered key;
- the not-after time is in the future and does not exceed a configured maximum (in one embodiment 300 seconds);
- the principal is currently revoked at exactly the identified epoch;
- no prior lift exists for that epoch;
- the principal's lifetime lift count is below a configured lifetime cap;
- the principal's lift count in a rolling window is below a configured window cap;
- a policy is present, is signed by the policy administrator, is inside its own validity window, names the approvers, and permits the requested window and quotas.

A successful lift writes an entry to an append-only ledger. The entry comprises the principal, the epoch, the approvers, the not-after time, the reason, the ticket, the policy hash, the previous entry hash, and an entry hash. The entry hash is computed over the canonical entry and the previous hash. The policy hash is bound into the entry, so a later policy change cannot be applied retroactively to an earlier lift.

The lift is accepted only after an independent anchor commits the entry or a batch containing it. The anchor returns a receipt. The issuer verifies the receipt, binds the entry hash to the receipt digest, and only then returns success. An unreachable anchor, a non-accepted verdict, or a digest mismatch refuses the lift and writes no ledger row. The lift is therefore not a local exception; it is an externally committed exception.

### 6. Policy administration and rotation (FIG. 7)

The policy is a canonical object comprising at least: lifts per epoch, lifetime cap, rolling-window cap, window duration, maximum window, minimum approvers, approver keys, policy administrator key, issued-at and not-after. The policy is signed by the policy administrator and by the required approvers.

The policy administrator is a key distinct from the lift approvers. A policy that is signed only by the approvers, or only by the administrator, is refused. A policy signed by an administrator whose key has been rotated out is refused.

A rotation statement names the outgoing administrator and the incoming administrator and is signed by both. The issuer verifies the chain of rotations from a pinned root administrator. A rotation with one signature, a wrong signer, a broken chain or a replay is refused.

### 7. Batched anchoring (FIG. 8)

A batch of lift entries is formed. Each entry contributes a commitment. A Merkle root is computed over the commitments. One anchor call commits the root. Each entry stores its inclusion proof against the root. A verifier recomputes the proof to the root and verifies the anchor receipt.

A batch is claimed under a lease. If the leader dies before writing the entry rows, another process reclaims the batch with the same batch identifier and the same commitments. The Merkle root is therefore unchanged, and the reclaim does not create a second commitment.

A receipt store records every anchor attempt, including the digest, the batch, the attempt number and the receipt. A duplicate submission is visible as two attempts for the same digest. The method does not claim that the anchor deduplicates; it claims that a duplicate is the same commitment and is recorded.

### 8. Fail-closed behavior

Every failure path refuses. A malformed receipt, an unknown key, a bad signature, an expired window, a mismatched record, a non-authorizing verdict, a replay, a revoked principal, an unavailable nonce store, an unavailable revocation store, an untrusted policy, a quota exhaustion, an unreachable anchor and a digest mismatch all produce a typed refusal and no effect.

### 9. Reference implementation and evidence

The reference implementation comprises `platform-gateway/cain_omega_seal.py` (issue, verify, redeem, numbered labels, single-use redemption), `cain/jit_capability.py` (shared nonce store, per-call revocation epoch, lift v1/v2, quotas, policy admin rotation, ledger, batch gate), `cain/jit_batch_queue.py` and `cain/jit_receipt_store.py` (leased batch queue and receipt store), and the E-series evidence: E343-G (governed identification exact 24/24; 0 duplicate permits; 0 post-fence reads), E344-P (a cached quarantine view allowed 135 post-fence reads in 3/8 cells — the disclosed negative), E345-R (immediate cross-process revocation: 8/8 revoked, 0 post-fence reads), E346-L (two-approver, 300-second, epoch-bound lift; 24/24 signatures), E350-G (one lift per epoch; hash-chained ledger; 16/16 signatures), E352-Q (lifetime and window quotas; 64 revocation events; 48 lifts; 48/48 signatures), E353-P (signed policy; tampered/one-approver/expired/missing policy refused), E354-P (separate policy-admin key; v2 policy-bound ledger), E357-A (anchor-before-accept; unreachable anchor refuses with 0 rows), E358-C (end-to-end contract), E362-B/E368-B/E373-D/E374-L/E377-R (batched anchoring, inclusion proofs, leased crash recovery, receipt store), and E402-R (cross-host epoch rotation).

## EXAMPLE CLAIMS

1. A method of authorizing an action of an autonomous agent, comprising:
   - (a) obtaining a decision record comprising a decision identifier, a tenant, a verdict, a plurality of stage results and a signature;
   - (b) computing a record hash over a canonical serialization of the decision record;
   - (c) determining an authorization flag that is true only when the verdict is ALLOWED, the decision is not blocked, the decision is enforcing, no stage result is deny, hold, error or unavailable, and the signature verifies;
   - (d) forming a receipt comprising a receipt identifier, a globally monotonic receipt number, a label derived from the number, the decision identifier, the tenant, the verdict, the authorization flag, the record hash, an issue time, an expiry time and a key identifier;
   - (e) signing the receipt with a private key of a deployment; and
   - (f) returning the signed receipt.

2. The method of claim 1, further comprising redeeming the receipt at a resource by verifying the signature against a pinned public key, verifying the record hash against a presented decision record, verifying the current time is within the issue and expiry times, verifying the authorization flag is true, and inserting the receipt identifier into a single-use table under a uniqueness constraint.

3. The method of claim 2, wherein a first insertion returns an acceptance, a duplicate insertion returns a replay refusal, a false authorization flag returns a not-allowed refusal, an expired receipt returns an expiry refusal, and a mismatched record returns a binding refusal.

4. The method of claim 1, wherein the receipt number is drawn from a global sequence shared by a plurality of decisions and tenants, and a gap in the sequence identifies a number assigned to another decision.

5. The method of claim 1, further comprising issuing a capability token comprising a principal, a capability, a resource, a context digest, an issue time, an expiry time, a nonce and a signature, and consuming the token by an atomic insertion of the nonce into a shared nonce store, wherein exactly one of a plurality of independent processes obtains the insertion and each other process receives a replay refusal.

6. The method of claim 5, further comprising maintaining a revocation epoch for the principal in the shared store and checking the epoch on every call before the nonce insertion, wherein a revoked principal's token is refused before the nonce claim.

7. The method of claim 6, wherein the epoch check fails closed when the shared store is unavailable.

8. The method of claim 6, further comprising receiving a lift request identifying the principal, the epoch, a not-after time, two or more distinct approvers, a nonce, a reason and a ticket; verifying that each approver signed the request, that the approvers are distinct, that the not-after time does not exceed a configured maximum, that the principal is revoked at exactly the epoch, that no prior lift exists for the epoch, that a lifetime quota and a rolling-window quota are not exceeded, and that a signed policy authorizes the lift.

9. The method of claim 8, wherein the policy is signed by a policy administrator distinct from the approvers, and a policy signed by a rotated-out administrator is refused.

10. The method of claim 8, further comprising writing a lift entry to an append-only hash-chained ledger, the entry binding a policy hash and a previous entry hash, and accepting the lift only after an independent anchor commits the entry or a batch containing the entry and returns a receipt whose digest matches the entry.

11. The method of claim 10, wherein an unreachable anchor, a non-accepted verdict or a digest mismatch refuses the lift and writes no ledger row.

12. The method of claim 10, further comprising batching a plurality of lift entries, computing a Merkle root over their commitments, committing the root in one anchor call, and storing a per-entry inclusion proof.

13. The method of claim 12, further comprising reclaiming a batch under a lease after a leader failure with the same batch identifier and the same commitments, so the Merkle root is unchanged.

14. A system comprising one or more processors and memory storing instructions that, when executed, cause the system to perform the method of any of claims 1–13.

15. A non-transitory computer-readable medium storing instructions that, when executed, cause a computer to perform the method of any of claims 1–13.

## ABSTRACT

A numbered, single-use authorization receipt is bound to a signed decision record. The receipt authorizes only an unqualified ALLOWED verdict with no blocking, deny, hold, error or unavailable stage, and is redeemable exactly once within a short window. A capability token is consumed through a shared nonce store so independent processes share one replay domain, and a per-call revocation epoch refuses a revoked principal before the nonce claim. A revocation lift requires two distinct external approvers, is bound to the exact epoch, is time-boxed, is limited by per-epoch, lifetime and rolling-window quotas, is signed by a policy administrator distinct from the approvers, is recorded in an append-only policy-bound ledger, and is accepted only after an independent anchor commits it. Every failure path refuses.

## KNOWN PRIOR ART TO DISCLOSE

- JSON Web Tokens and `jti` replay prevention; OAuth 2.0 token revocation and introspection.
- Macaroons, object capabilities, biscuit tokens and attenuating credentials.
- Short-lived credentials, nonce caches and distributed replay caches.
- Transparency receipts and signed audit logs (RFC 6962, SCITT, Sigstore/Rekor).
- Break-glass access, two-person approval, multi-signature authorization and privileged-access management.
- Kill switches, quarantine and revocation propagation in distributed systems.
- Byzantine-fault-tolerant consensus and quorum certificates (PBFT, 2f+1).

The claimed novelty is the combination of a numbered, single-use decision receipt, a cross-process shared nonce ledger with a per-call revocation epoch, and a threshold-signed, epoch-bound, time-boxed, quota-limited, policy-bound and externally anchored revocation lift, with fail-closed behavior on every path.

---

**Filing note (not part of the specification):** inventor and assignee fields are placeholders to be completed by counsel. The reference implementation and evidence are identified for enablement; no customer, third-party audit or certification is claimed. This draft is not legal advice.
