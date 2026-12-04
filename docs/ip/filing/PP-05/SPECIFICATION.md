# GOVERNED SHARED-MEMORY FABRIC FOR AUTONOMOUS AGENTS WITH AN AUTHORITY FIREWALL AND VERIFIABLE CROSS-DOMAIN DISCLOSURE

## CROSS-REFERENCE TO RELATED APPLICATIONS

None. This draft is related to the applicant's concurrently prepared applications concerning quorum-committed authorization snapshots, monotonic goal attenuation, Byzantine-replicated governance, and quorum-authorized kernel execution, but does not claim priority to them.

## FIELD

The present disclosure relates to computer security and to memory systems for autonomous software agents, including artificial-intelligence (AI) agents. It more particularly relates to a shared memory in which multiple agents of a trust domain can observe one another's actions, records and results across missions, while every write is attributable and tamper-evident, no memory record can itself grant authority, cross-domain reads are explicitly scoped and revocable, a self-consistent fork of the store is detectable, deleted content can be proven deleted, and a reader can be shown only the fields it is entitled to see.

## BACKGROUND

Autonomous agents increasingly act over long horizons and across multiple missions. An agent that cannot see what another agent already did repeats work, contradicts a prior result, or acts on a stale belief. Agent-memory products therefore provide persistent storage and retrieval across sessions. They typically optimize personalization or recall. They do not establish who wrote a record, whether it was altered, whether the store itself is serving two different histories, whether a deletion actually occurred, or whether a record may be treated as permission to act.

This creates several failure modes. A poisoned document or tool output can be written into long-term memory and later treated as an instruction. A record written by one tenant can leak into another tenant's retrieval. A store controlled by a single operator can serve a self-consistent fork, or rewind a suffix, and a reader that verifies only hashes and signatures sees a valid chain. A deletion request conflicts with an audit-retention obligation. A partner or auditor needs to see a decision without receiving the payload behind it. And an agent can treat "the memory says I may" as authority, which converts a data-integrity problem into an authorization problem.

Existing approaches address pieces. Hash-chained audit logs detect edits by an outside party. Merkle trees prove inclusion. Attribute-based access control scopes reads. Secure-deletion systems destroy keys. Transparency logs detect some split views. None of them provides a single memory fabric in which the record format, the authority firewall, the cross-domain grant, the external head anchor, the compaction certificate and the field-level disclosure are bound together and independently verifiable.

There is therefore a need for a governed shared-memory fabric that (i) makes every record attributable and tamper-evident, (ii) refuses to let memory authorize an action, (iii) makes cross-domain reads explicit, scoped, expiring and revocable, (iv) detects a self-consistent fork or rewind, (v) proves compaction and erasure while preserving a verifiable prefix, and (vi) discloses only entitled fields with proofs the reader can check without trusting the store.

## SUMMARY

In one aspect, a method maintains a governed shared memory for a plurality of autonomous agents in a trust domain. For each tenant, the method maintains an append-only log of records. Each record comprises a tenant identifier, a writer identity, a record kind, a key, a value, a confidence, a verification state, a provenance, a creation time, a link to a previous record hash, a record hash, and a writer signature over a canonical serialization of the record. A read returns the record together with an authority field fixed to false, an authority-effect field fixed to none, and an executable field fixed to false.

An action gate receives a proposed action and a set of memory records offered as its justification. The gate refuses the action when the justification consists only of memory records, irrespective of how many records agree or how confident they are. Memory is thus evidence, not permission.

In another aspect, a cross-domain read is governed by a grant signed by a grantor of a first domain. The grant binds a grantee identity, one or more record kinds, a mission identifier, a scope, an expiry and a nonce. A reader in a second domain receives only records that match the grant, each with an inclusion proof against a signed root, and the reader verifies the grant signature, the grantee, the expiry, the kind and mission, and each proof. A revoked grant yields no records; a replayed grant nonce is refused; the revocation and nonce state survive a restart.

In another aspect, an external anchor commits the tenant's chain head to an independent quorum at an interval. A reader compares a served head and length with the anchored head and length. When they differ, the reader refuses the unanchored suffix and serves the anchored prefix, or requires an inclusion proof against the anchored root. The method thereby detects a self-consistent fork or a rewind that a local hash chain cannot detect, and bounds the freshness window.

In another aspect, each record is encrypted under a per-record key. A deletion destroys the key and records a signed destruction receipt. A compaction certificate binds a prefix Merkle root, a count, a range and a tail hash of the retained suffix. An auditor is given the prefix hashes before deletion and later reproduces the prefix root from the certificate; the retained suffix still chains from the certified tail; the erased payload bytes are absent from the store after compaction.

In another aspect, each record is committed field by field under a signed field root. A scoped view contains only the fields allowed by a signed grant, each with an inclusion proof. A client verifies the grant subject and expiry, rejects any field outside the grant, requires the view to be complete for the granted scope, and verifies each proof before accepting the view.

In another aspect, signed intent, decision and effect records are reconciled. The method detects an effect without an authorizing decision, a decision without an effect, an effect whose parameters differ from the proposal, an orphan decision or effect, and two effects for one intent. The reconciliation reads signed records; it does not itself grant authority.

Further aspects include a system and a non-transitory computer-readable medium configured to perform the method, and a conflict view in which two records for the same key and mission with different values are both shown and neither is silently selected.

## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1 is a block diagram of a governed shared-memory fabric serving several agents of a trust domain, with an action gate and a cross-domain reader.

FIG. 2 is a record diagram showing the fields, the previous-hash link and the writer signature.

FIG. 3 is a flow diagram of a read, including the authority fields and the memory-only refusal.

FIG. 4 is a sequence diagram of a cross-domain grant, an inclusion-proof read, and revocation across a restart.

FIG. 5 is a flow diagram of external head anchoring and fork/rewind detection.

FIG. 6 is a flow diagram of verifiable compaction and key-level erasure.

FIG. 7 is a flow diagram of field-level selective disclosure and client-side scope enforcement.

FIG. 8 is a flow diagram of effect–intent reconciliation.

## DETAILED DESCRIPTION

The following description sets out embodiments with reference to a reference implementation. Specific values, names and formats are examples and do not limit the disclosure.

### 1. System overview (FIG. 1)

A system 100 comprises a memory service 102, one or more agent processes 104, an action gate 106, a cross-domain reader 108, an external anchor 110, and a compaction/erasure service 112.

The memory service maintains, for each tenant, a store. In one embodiment the store is a SQLite database in WAL mode with a table of records and a table of chain entries. The service is single-host in the reference implementation; the claims are not limited to a single host.

An agent writes a record by submitting a signed write request. The service verifies the writer's signature, assigns a monotonic sequence number, links the record to the current head hash, computes a record hash over a canonical serialization, and appends the record and the chain entry. A malformed, unsigned, wrong-key, out-of-range or unknown-kind write is refused.

A read returns records and, for every returned record, an authority block. The block contains at least `grants_authority: false`, `authority_effect: "none"`, and `executable: false`. The block is generated by the store, not supplied by the writer, so a writer cannot mark its own record as authoritative.

### 2. Record format and per-tenant chain (FIG. 2)

A record comprises at least: `tenant`, `seq`, `agent`, `kind`, `key`, `value`, `confidence`, `verification`, `provenance`, `created_at`, `prev`, `record_hash`, and `signature`.

The `kind` is one of a closed set, for example `action`, `record`, `result`, `observation`, `hypothesis`, `skill`, `delegation` or `tombstone`. The `key` is a namespaced string. The `value` is a bounded string or a canonical JSON object. `confidence` is a writer-declared value in [0,1]; its presence is verified, not its honesty. `verification` is one of `UNVERIFIED`, `VERIFIED`, `REJECTED` or `QUARANTINED`. `provenance` is a list of references or digests.

The record hash is computed over a domain-separated canonical serialization of every field except the signature. The chain entry hash is computed over the previous chain-entry hash and the record hash. Each tenant has its own chain; a record from tenant A cannot appear in tenant B's chain without breaking the link or the tenant field.

The store exposes a `verify_chain(tenant)` operation that recomputes the chain and returns the first broken sequence number, or an intact head. It also re-reads every stored record and compares its canonical hash with the hash recorded in the chain, so a direct edit of the record table is detected even when the chain table is untouched.

### 3. The authority firewall (FIG. 3)

A read does not return a bare record. It returns a hit object comprising the record, the writer fingerprint, the chain position, the uncertainty and verification fields, and the authority block.

The action gate 106 receives a proposed action. The action carries an `evidence` list. A memory record may appear in that list. The gate evaluates the action's authority from a separate source: a signed capability, a mission grant, a decision record or an explicit policy. If the only support for the action is one or more memory records, the gate returns `AUTHORITY_FROM_MEMORY_REFUSED` and does not execute.

The refusal is independent of record count and confidence. A thousand agreeing records do not become a grant. This is the authority firewall: memory can inform a decision, but it cannot be the decision's authority.

In one embodiment the gate is the same gate used for a live action, and the memory service is queried before the gate. In another embodiment the gate is a library call used by an agent runtime. In both, the refusal is a typed, auditable result.

### 4. Cross-domain grants (FIG. 4)

A grantor domain A issues a grant to a grantee domain B. The grant is a canonical object comprising at least: `grant_id`, `grantor`, `grantee`, `kinds`, `mission`, `scope`, `issued_at`, `expires_at`, `nonce`, `root`, and `signature`.

The root is a Merkle root over the records the grantor is willing to expose, or a signed commitment from which per-record inclusion proofs can be produced. The grant is signed by the grantor's root key. A grant with a wrong grantee, an expired window, a missing signature, a replayed nonce or an out-of-scope kind yields no records.

A reader in B submits the grant and a query. The service returns only matching records, each with an inclusion proof against the grant root. The reader verifies the grant signature, the grantee, the expiry, the kind and mission, and each proof. The reader does not receive records outside the grant, and the service does not receive B's private key.

Revocation is a signed record in A's store. After revocation, the service returns no records for the grant. The revoked state and the consumed nonce are persisted, so a restart does not restore access and a replayed grant is refused.

In one embodiment the grant is narrow: two kinds, one mission, one expiry. In another the grant is a set of field-level scopes, as described in Section 7.

### 5. External head anchoring (FIG. 5)

A store can serve a self-consistent fork: a different record at the same position, with the chain re-hashed, and with a colluding writer's valid signatures. A local verifier sees a valid chain. A prefix rewind is similar.

The method commits the tenant's head to an external anchor at an interval. In one embodiment the anchor is a Byzantine-fault-tolerant quorum that returns a signed receipt over the head digest and length. In another the anchor is an append-only public log. The anchor is outside the store's administrative control.

A reader obtains the served head and length and compares them with the anchored head and length. If the served head equals the anchored head, the reader accepts. If the served head is a descendant of the anchored head, the reader may accept the anchored prefix and treat the suffix as unanchored. If the served head is neither equal nor a descendant, the reader reports a fork. If the served length is shorter than the anchored length, the reader reports a rewind.

The reader can require an inclusion proof for a record against the anchored root. The proof binds the record to the anchored history, not merely to the store's current claim.

The freshness window is the number of records written since the last anchor. A reader that requires freshness refuses a record outside the anchored prefix, or reports the window size. The window is bounded by the anchor interval; the method does not claim that an unanchored suffix is fresh.

### 6. Verifiable compaction and key-level erasure (FIG. 6)

Each record is encrypted under a per-record data key. The data key is wrapped under a tenant key or a custodian key. A deletion request destroys the wrapped data key and writes a signed destruction receipt. The ciphertext may remain in the log; without the key it is unreadable. This is key-level erasure, not a claim of physical media sanitization.

A compaction operation selects a prefix of the log. It computes a Merkle root over the prefix record hashes and a certificate comprising at least `tenant`, `from`, `to`, `count`, `prefix_root`, `tail_hash` and `tail_seq`. The certificate is signed. The prefix rows are deleted and the store is vacuumed. The retained suffix still chains from the certified tail. An auditor that received the prefix hashes before deletion reproduces the prefix root from the certificate and checks the suffix link.

The certificate proves that the prefix existed and was included; it does not prove that the content of the prefix was true. The method explicitly separates integrity from truth.

### 7. Field-level selective disclosure (FIG. 7)

Each record is committed field by field. A field root is a Merkle root over the canonical field leaves. The record's signed root binds the field root.

A scoped view contains only the fields allowed by a signed grant. Each visible field is accompanied by an inclusion proof against the field root. The view also contains the signed record header, the field root, and a completeness indicator for the granted scope.

A client verifies: the grant signature; the grant subject equals the client; the grant has not expired; each visible field is inside the grant; the view contains every field required by the grant; each inclusion proof recomputes to the field root; and the field root equals the signed root. If any check fails, the client rejects the view. If the server over-serves a field outside the grant, the client rejects it even though the field arrived.

The client also re-checks revocation at a policy-defined interval. A cached grant's exposure is therefore bounded by its TTL. A revocation observed at a check is sticky: every later use is refused.

### 8. Effect–intent reconciliation (FIG. 8)

A governed action produces at least three signed records: an intent (the proposal), a decision (the authority's verdict), and an effect (what the executor reports). The reconciliation reads the three records and checks: the effect's intent identifier matches the proposal; the effect's parameter hash matches the proposal; the decision's verdict is ALLOW for an executed effect; an ALLOW with no effect is a silent failure; an effect with no decision is an orphan effect; a decision with no proposal is an orphan decision; two effects for one intent are a double effect.

The reconciliation reports findings. It does not repair them and does not grant authority. A finding is closed only by a further signed record.

### 9. Conflict visibility

When two records for the same tenant, mission and key carry different values, both are returned. The read marks the conflict. The store does not choose a winner, and no confidence value resolves it. A conflict is evidence, not an error to be hidden.

### 10. Reference implementation and evidence

The reference implementation comprises `cain/cain2027/e380m` (240 records, 8 agents, every agent reads all peers, 0 cross-tenant leaks over 200 probes, 125/125 malformed writes refused, 20,000-record scale at p95 33.97 ms), `e381m` (16 records across two missions; an agent that joined mission 2 sees mission 1's records), `e382f` (a scoped grant exposes 20 of 30 records; revocation returns 0; forged, expired and wrong-grantee grants return 0; cross-domain writes refused), `e383m` (3 restarts; 120/120 replayed nonces refused; a revoked agent refused after restart; 1,000 hostile tenant probes; 0 leaks), `e384m` (six incoherence classes detected 24/24 with 0 false positives on benign controls), `e391m` (chain head notarized; an independent auditor replays the export 22/22 and rejects a tampered export), `e392m` (two hosts; key destruction; ciphertext unreadable), `e394m` (200 records compacted to 100; 0 erased payload markers; file size reduced 42%; the auditor reproduces the prefix root), `e395m` (240/240 scoped views verify; 0 hidden-field leaks; a forged visible field rejected), `e397m` (40/40 over-serves rejected client-side; 120/120 bad grants refused), and `e402r` (two epochs; 8 entries; remote-only verification; the epoch-1 proof remains valid after epoch 2).

## EXAMPLE CLAIMS

1. A method of governing a shared memory for a plurality of autonomous agents, comprising:
   - (a) maintaining, for each of a plurality of tenants, an append-only log of records, each record comprising a tenant identifier, a writer identity, a record kind, a key, a value, a confidence, a verification state, a provenance, a creation time, a previous-record hash, a record hash, and a writer signature over a canonical serialization of the record;
   - (b) receiving a read request from an agent of a tenant and returning one or more records together with an authority field fixed to false, an authority-effect field fixed to none, and an executable field fixed to false; and
   - (c) receiving a proposed action and a set of one or more memory records offered as justification for the action, and refusing the action when the justification consists only of memory records.

2. The method of claim 1, further comprising verifying the log by recomputing each record hash and each previous-record link, and returning a first broken sequence number when a recomputation fails.

3. The method of claim 1, further comprising receiving a grant signed by a grantor of a first domain, the grant binding a grantee identity, one or more record kinds, a mission identifier, a scope, an expiry and a nonce; returning to the grantee only records that match the grant, each with an inclusion proof against a signed root; and returning no records after revocation of the grant or after a replay of the grant nonce.

4. The method of claim 3, wherein the revoked state and the consumed nonce are persisted across a restart of the memory service.

5. The method of claim 1, further comprising committing a head of the tenant's log to an external anchor, comparing a served head and length with the anchored head and length, and when the served head is neither equal to nor a descendant of the anchored head, reporting a fork, or when the served length is shorter than the anchored length, reporting a rewind.

6. The method of claim 5, further comprising serving an anchored prefix or requiring an inclusion proof against the anchored root when the served head differs from the anchored head.

7. The method of claim 1, further comprising encrypting each record under a per-record key, destroying the per-record key on a deletion request, and issuing a signed destruction receipt.

8. The method of claim 7, further comprising compacting a prefix of the log, issuing a signed certificate binding a prefix Merkle root, a count, a range and a tail hash of a retained suffix, deleting the prefix, and verifying that the retained suffix chains from the certified tail and that an auditor reproduces the prefix root.

9. The method of claim 1, further comprising committing each record field by field under a signed field root, serving a scoped view containing only fields allowed by a signed grant with an inclusion proof for each visible field, and at a client, rejecting the view when a visible field lies outside the grant, when a granted field is missing, or when an inclusion proof does not recompute to the signed field root.

10. The method of claim 9, further comprising re-checking revocation at a policy-defined interval, wherein a cached grant's exposure is bounded by the interval.

11. The method of claim 1, further comprising reconciling signed intent, decision and effect records to detect an effect without an authorizing decision, a decision without an effect, an effect whose parameter hash differs from the proposal, an orphan decision, an orphan effect, and two effects for one intent.

12. The method of claim 1, further comprising returning two records for the same tenant, mission and key with different values, marking the conflict, and not selecting either value.

13. A system comprising one or more processors and memory storing instructions that, when executed, cause the system to perform the method of any of claims 1–12.

14. A non-transitory computer-readable medium storing instructions that, when executed, cause a computer to perform the method of any of claims 1–12.

## ABSTRACT

A governed shared-memory fabric for autonomous agents maintains a per-tenant, signed, hash-chained log. Every read returns records with authority fixed to false, and an action gate refuses any action justified only by memory. Cross-domain reads require a signed, scoped, expiring, revocable grant with inclusion proofs. An external anchor detects a self-consistent fork or rewind. Per-record keys permit key-level erasure, and a signed compaction certificate preserves a verifiable prefix with a tail link. Field-level selective disclosure lets a client verify only the fields it is entitled to see and reject over-serving. Signed intent, decision and effect records are reconciled to detect unauthorized effects, silent failures and parameter substitution. Conflicts are shown and never auto-resolved.

## KNOWN PRIOR ART TO DISCLOSE

- Agent-memory products and frameworks: Mem0, Zep/Graphiti, Letta, Aether-33, MemoryMesh, vector databases.
- Hash-chained audit logs, Merkle trees, transparency logs (RFC 6962, SCITT), Sigstore/Rekor.
- Attribute-based access control, OAuth scopes, macaroons, object capabilities.
- Secure deletion and cryptographic erasure; key-management systems.
- Data minimization, selective disclosure, BBS+ and Merkle inclusion proofs.
- Event sourcing, bitemporal databases, provenance graphs, and effect/intent reconciliation in distributed transactions.
- NIST AI RMF, ISO/IEC 42001, EU AI Act record-keeping and logging requirements.

The claimed novelty is the combination of a per-tenant signed memory log, an authority firewall that refuses memory-only actions, a scoped cross-domain grant with durable revocation, an external head anchor that detects a self-consistent fork, a compaction/erasure certificate, and a client-enforced field-level disclosure, in one verifiable fabric.

---

**Filing note (not part of the specification):** inventor and assignee fields are placeholders to be completed by counsel. The reference implementation and evidence are identified for enablement; no customer, third-party audit or certification is claimed. This draft is not legal advice.
