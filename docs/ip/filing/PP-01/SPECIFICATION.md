# QUORUM-COMMITTED AUTHORIZATION SNAPSHOTS FOR LOW-LATENCY BYZANTINE-FAULT-TOLERANT AUTHORIZATION OF AUTONOMOUS-AGENT ACTIONS

## CROSS-REFERENCE TO RELATED APPLICATIONS

None.

## FIELD

The present disclosure relates to computer security and distributed systems. More particularly, it relates to authorizing actions proposed by autonomous software agents, including artificial-intelligence (AI) agents, using a Byzantine-fault-tolerant (BFT) replica group without incurring a consensus round on every permitted action.

## BACKGROUND

Autonomous software agents invoke tools, application programming interfaces and services whose effects are real: payments, data deletion, deployments and messages. A central authorization service that decides whether each action may proceed is a single point of compromise. Whoever controls it can forge, alter or erase authorization decisions.

Ordering every decision through a BFT state-machine-replication protocol, such as PBFT with N = 3f + 1 replicas and quorum certificates of 2f + 1 signatures, removes that single point. However, it adds a full consensus round to every action. In one measured deployment across geographically separate hosts, the consensus stage took about 0.65 seconds to 6 seconds per decision. That is too slow for interactive agents, which may issue many tool calls per task. The replica group is, moreover, agreeing again to something it agreed to moments earlier.

Known optimizations of BFT systems, such as read leases or read-only optimizations, speed up reads of replicated state. They do not provide an authorization decision for a new action that remains bound to a quorum commitment, that tightens immediately on revocation, and that never converts a failure into a permit. Token-based authorization (for example scoped bearer tokens or macaroons) avoids per-call coordination but relies on a single issuer, whose compromise defeats it.

## KNOWN PRIOR ART

Byzantine-fault-tolerant and commit-time authorization for autonomous agents is an active area:
"Verifiable Agentic Infrastructure: Proof-Derived Authorization" (arXiv:2605.15228), SAGA-BFT
(arXiv:2605.12364), and "Temporary Authority, Permanent Effects: Commit-Time Authorization"
(arXiv:2607.10487) each address BFT or commit-time authorization for agents. The novelty of the present
disclosure is narrow: committing the authority state ahead of time and deciding locally against the
snapshot, deferring only non-permits, and never allowing a deferred order to back a permit.

## SUMMARY

The present disclosure separates the authority state, which a BFT replica group commits ahead of time, from the per-action decision, which a gateway makes locally.

In one aspect, a control plane builds an **authorization snapshot** for a (tenant, principal, agent). The snapshot contains an explicit list of capabilities without wildcards, an identity fingerprint of the principal's stored record, a capability epoch, the tenant's revocation epoch, and an issue time and expiry. The control plane orders a commitment to the snapshot's hash through the BFT replica group. The gateway verifies the resulting quorum certificate itself, against pinned replica membership keys and over the digest of the exact ordering request, and only then publishes the snapshot to a local store.

For each proposed action, the gateway evaluates all non-consensus stages live (for example policy, tool rules, kill switch, authorization, trust and risk). Only when those stages yield a preliminary permit does the gateway attempt the **fast path**. The fast path makes a deterministic, bounded set of checks against the published snapshot:
- integrity of the snapshot hash;
- presence of a quorum commit;
- clock sanity and expiry;
- tenant, principal and agent binding;
- a durable revocation epoch read from shared storage;
- the identity fingerprint recomputed from current state;
- capability coverage of the exact (service, path).

On a hit, the consensus stage is satisfied by citing the snapshot's quorum certificate, and a commitment to the decision is queued for a **quorum-committed Merkle anchor**. On any miss, the gateway falls back to an ordinary per-action consensus round. A miss is therefore never a permit and never a denial.

In further aspects:
- non-permit verdicts are returned before their consensus ordering and ordered asynchronously afterward, while a permit may never rest on a deferred order;
- checks after the consensus stage may only add denials;
- revocation is local and immediate, while widening authority requires a quorum;
- a reconciler converges published snapshots to the desired grants;
- an agent's envelope may be learned from previously quorum-committed permits, within caps.

## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1 is a block diagram of a system with a gateway, a governance control plane, a snapshot store and a BFT replica group.

FIG. 2 is a flowchart of committing and publishing an authorization snapshot.

FIG. 3 is a flowchart of the fast-path authorization check.

FIG. 4 is a flowchart of the decision pipeline with an asymmetric consensus stage.

FIG. 5 is a flowchart of anchoring decision commitments and verifying a fast-path decision.

FIG. 6 is a flowchart of reconciliation and revocation.

## DETAILED DESCRIPTION

The following describes embodiments with reference to a reference implementation. Names, values and formats are examples and do not limit the disclosure.

### 1. System (FIG. 1)

A system 100 includes:
- autonomous agents 102 that submit proposed actions, each identifying a tenant, a principal (the agent's owning identity), an agent identifier, an optional service and a path;
- a gateway 104 that runs a decision pipeline;
- a governance control plane 106;
- a snapshot store 108 backed by a durable shared database;
- a BFT replica group 110 of N = 3f + 1 replicas.

In one embodiment the replica group runs PBFT with Ed25519 replica signatures, write-ahead-log crash recovery, view change and replay protection, across hosts in different regions. In other embodiments it runs another BFT protocol (for example HotStuff, Tendermint or a DAG-based protocol), uses post-quantum or hybrid signatures, or uses threshold signatures.

The gateway pins the replica membership: the set of replica public keys and the quorum size are taken from a deploy record held by the gateway, never from a response.

### 2. Authorization snapshot

A snapshot is an immutable record containing:
- `tenant_id`, `principal_id`, `agent_id`;
- `capabilities`: a sorted, de-duplicated list of (service, path) pairs. A path ending in "/" grants that subtree, and any other path grants exactly itself. The character "*" is refused, unclean paths (for example containing traversal segments) are refused, and the list is bounded (for example at most 256 entries) and non-empty. An empty service string denotes calls that name no service and matches only such calls;
- `identity_fingerprint`: a hash over the principal's stored identity record at issue time (identifier, tenant, kind, key fingerprint, public key, status and revocation time). Any change to that record, such as key rotation, revocation or a status change, changes the fingerprint;
- `capability_epoch`: the generation of the underlying grant;
- `revocation_epoch`: the tenant's revocation epoch at issue time;
- `issued_at`, `expires_at`: the window, bounded below and above (for example a default of 120 seconds and a hard cap of 900 seconds);
- `cluster_id`, `grant_id`, `schema`.

The snapshot hash is SHA-256 over the canonical JSON serialization of the record.

Policy, trust and risk are deliberately not included in the snapshot. Those stages run live on every action, so a snapshot cannot freeze a permissive policy or a high trust value.

### 3. Committing and publishing (FIG. 2)

**Step 202.** A grant is created by an owner, or learned (Section 9). It is stored with its tenant, principal, agent, capabilities, time-to-live, generation and status. Issuing a grant for an unknown principal is refused.

**Step 204.** The control plane builds a snapshot from the grant, the current identity fingerprint and the current revocation epoch.

**Step 206.** It builds an ordering operation that contains only the snapshot hash and non-identifying governance fields (schema, revocation epoch, capability epoch, expiry), with a request identifier derived from the hash. Because committed operations may be publicly readable, tenant, principal, agent and capabilities are not disclosed.

**Step 208.** It orders the operation through the replica group, with a timeout. A circuit breaker opens after repeated failures. While it is open no new authority is issued, though existing snapshots keep working until they expire.

**Step 210.** It accepts the result only if the replica group reports a commit and the quorum certificate verifies. The gateway re-verifies the certificate offline against the pinned membership, checking:
- that the certificate's proposal digest equals the digest of exactly the ordering request (client identifier, request identifier and operation);
- that at least 2f + 1 distinct pinned replicas signed;
- that the certificate hash matches.

**Step 212.** It records a commit object (snapshot hash, sequence number, view, certificate hash, signers, request identifier, operation, certificate). It then publishes the snapshot to the store. Publishing re-verifies the certificate, persists the snapshot and commit, and atomically swaps an immutable in-memory map (copy-on-write), so that readers never observe a half-applied change.

On restart, persisted snapshots are re-loaded only if their certificates verify again. Several gateway worker processes may share the store. One of them is elected leader through a lease row in the shared database to run the control loop, and the others refresh from the database.

### 4. Fast-path check (FIG. 3)

Given a proposed action (tenant, principal, agent, service, path), the fast path performs the following in order. Any exception is treated as a miss.

1. **302** Clean the path. An unclean path is a miss.
2. **304** Look up the published snapshot for (tenant, principal, agent). If there is none, it is a miss.
3. **306** Recompute the snapshot hash and compare it with the published hash and with the commit's hash. A mismatch is a miss (corrupted).
4. **308** Require a certificate hash and a sequence of at least 1; otherwise it is a miss (not quorum-committed).
5. **310** If the current time is earlier than the issue time by more than an allowed skew, it is a miss (clock anomaly). If the current time is at or after the expiry, it is a miss (expired).
6. **312** Require the tenant, principal and agent to equal the request's. Otherwise it is a miss.
7. **314** Read the tenant's revocation epoch from the durable shared database, not from process memory. If the snapshot's revocation epoch is lower, it is a miss (revoked). Because the value is read from shared storage, a revocation made through any worker takes effect in every worker on the next call.
8. **316** Recompute the principal's identity fingerprint from the current stored record. A mismatch is a miss (stale identity).
9. **318** Require some capability with the same service whose path equals the request path, or is a subtree prefix of it. Otherwise it is a miss.
10. **320** Authorized: return the published snapshot and the elapsed time.

The check involves one shared-database read for the revocation epoch and one for the fingerprint, and no network access. In one deployment it completed in about 0.8 milliseconds at the median, compared with about 2.3 seconds for a per-action consensus round.

### 5. Decision pipeline with asymmetric consensus (FIG. 4)

**402.** The gateway evaluates the ordered stages before consensus, for example identity, intent, authorization, policy, risk, trust, verification and approval. A pure function reduces stage results to a preliminary verdict:
- an enforcing stage that denied yields BLOCKED;
- an enforcing stage that could not answer (unavailable) also yields BLOCKED, because an unanswered check is not permission;
- an enforcing approval hold yields REQUIRE_APPROVAL;
- otherwise the verdict is ALLOWED, or a degraded or shadow variant for non-enforcing stages.

**404.** If the preliminary verdict is ALLOWED, the gateway attempts the fast path (Section 4). On a hit it:
- queues a commitment to the decision (Section 7);
- records the consensus stage as passed, citing the snapshot hash, cluster, sequence, certificate hash, signers, expiry and revocation epoch, together with locations from which the snapshot certificate and the anchor proof can be fetched.

If the evidence queue is full (backpressure), the hit is treated as a miss.

**406.** On a miss, or for a non-fast-path decision, the gateway orders a commitment to the decision through the replica group. The commitment is a canonical digest over the decision identifier, tenant, principal, agent, service, path, every stage before consensus and the preliminary verdict. The gateway verifies the certificate itself.

**408.** If the preliminary verdict is a non-permit (BLOCKED or REQUIRE_APPROVAL), the gateway may mark the consensus stage "deferred":
- it returns the verdict to the caller immediately;
- it orders the same commitment after the reply;
- it records the result in an append-only table, where a row moves from pending to ordered or failed and never back.

A non-permit authorizes no execution, so returning it before ordering is safe. Under backpressure (too many pending orders), the decision instead waits for its round.

**410.** A permit can never rest on a deferred, missing or unverifiable consensus order. If a permit's consensus stage is deferred, the verdict is forced to BLOCKED (fail closed).

**412.** Stages after consensus, for example egress allow-lists, tool-argument validity, artifact attestation and mission integrity, may only add denials. The quorum-signed commitment over the stages before consensus therefore remains valid for the final verdict.

### 6. Revocation and tightening

Tightening is local and immediate; widening needs a quorum. Revoking a grant does three things:
- it marks the grant revoked;
- it increments the tenant's revocation epoch in the shared database before returning, so every snapshot issued under an older epoch stops matching on the next call;
- it drops the published snapshot locally.

A change to the principal's identity record changes its fingerprint, and the snapshot stops matching. Issuing or renewing a snapshot always requires a new verified commit.

The trade-off is stated explicitly. While the replica group is unreachable, a snapshot committed before the outage continues to authorize exactly its capabilities until it expires, whereas the per-action path would refuse. The time-to-live bounds this window. During an outage no new snapshot can be issued or renewed, and decisions without a live snapshot fall back to the per-action round, which denies.

### 7. Quorum-committed evidence anchor (FIG. 5)

Each fast-path decision's commitment is queued as a leaf `(decision identifier, commitment, snapshot hash)`. The queue is bounded, and a full queue turns hits into misses.

Periodically the leader takes a batch of leaves (for example up to 2048), computes an RFC 6962 Merkle tree root over them, and orders an anchor operation containing only the root and batch size. On a verified commit it records:
- the root, size, sequence and certificate hash;
- the leaf index of each decision.

A verifier of a fast-path decision:
1. **502** recomputes the commitment from the stored decision record and compares it;
2. **504** obtains the decision's leaf index and the RFC 6962 audit path, and verifies inclusion in the anchored root;
3. **506** fetches and verifies the anchor's quorum certificate, against the pinned membership, over the exact anchor ordering request;
4. **508** fetches and verifies the snapshot's quorum certificate over the exact snapshot ordering request.

The decision is reported as anchored only if all four succeed. A pending anchor is reported as not anchored.

The permit is thus bound to two quorum commitments: the authority (the snapshot) and the evidence (the anchor).

### 8. Reconciliation (FIG. 6)

The leader periodically compares the **desired** set (active grants) with the **actual** set (published snapshots), keyed by (tenant, principal, agent). It:
- **602** records a drift event for any difference;
- **604** drops snapshots that are no longer granted (tightening, local);
- **606** commits, through the quorum, the snapshots that are missing, whose capabilities or generation changed, whose identity fingerprint changed, whose revocation epoch is stale, or whose window is half elapsed (renewal);
- **608** drops any non-renewal item whose commit fails, so stale authority is withdrawn rather than left in place;
- **610** reports CONVERGED when a hash of the actual set equals a hash of the desired set, and DIVERGED otherwise.

The loop survives internal faults with bounded exponential backoff. While it is failing, the fast path continues to miss safely.

### 9. Learned envelopes

In one embodiment, after a decision is ALLOWED through a per-action quorum commit, the (service, path) of that action may be added to a learned grant for the agent. This happens only:
- for an active agent principal;
- for a concrete path (not a subtree);
- if no owner-managed grant exists (an owner grant takes precedence, and an owner revocation is never overridden by learning);
- within caps on the number of learned grants and of capabilities per grant.

Learned grants have a time-to-live. Learned grants unused for an idle period lapse (status "expired" rather than "revoked", so as not to bump the revocation epoch), and the reconciler drops their snapshots. Learning never affects the decision that triggered it, and its errors are swallowed.

In another embodiment, an owner explicitly grants an agent a fast-path envelope over named tools through an administrative interface.

### 10. Additional embodiments

- The snapshot may bind further restriction-only attributes, such as argument constraints, rate limits or budgets, which the fast path checks in addition.
- Multiple replica groups may serve different tenants. The snapshot names its cluster, and verification uses that cluster's pinned membership.
- The anchor may use a different authenticated data structure, such as a Merkle mountain range or a verkle tree.
- The gateway may be an MCP tool gateway, an API gateway, a service-mesh sidecar or an in-process library.

### 11. Reduction to practice

The reference implementation is in Python: `platform-gateway/governance_snapshot.py` (snapshot, store, fast path, control plane, reconciler, anchor), `platform-gateway/governance_runtime.py` (integration, offline certificate verification, learned envelopes, fast-path decision verification) and `platform-gateway/fabric_control_plane.py` (pipeline, deferred non-permit ordering, fail-closed rule). It runs in production with the feature enabled (since 2026-10-02) in front of two four-replica PBFT clusters across Atlanta, Los Angeles, Miami and San Jose.

Two measurements have been recorded:
- in a live run against one cluster, fast-path authorization took about 0.8 ms at the median, against about 2.3 s for per-call consensus;
- with an owner grant in place, a hosted decision round trip took a median of 134 ms, including a fresh TLS connection per call.

## FURTHER EMBODIMENTS

In one embodiment, an authorization envelope granted with a finite idle lifetime is retired by a process that, upon retiring the envelope, advances the tenant's durable revocation epoch before any further authorization attempt is served. Advancing the epoch causes every gateway of the tenant, including a gateway that has not yet run a reconciliation pass, to treat every previously published snapshot of that tenant as stale. A retired envelope therefore cannot continue to authorize from a cached snapshot for the remainder of the snapshot's own validity window; the epoch advance closes the interval in which a published snapshot outlives the grant it represents.

In a further embodiment, a grant revoked during an in-flight reconciliation is prevented from being published and adopted by follower replicas by re-validating the grant's liveness under the store lock at publish time and comparing the snapshot's revocation epoch against the durable epoch.

In a further embodiment, a grant whose validity is unlimited is represented with a sentinel and the snapshot's expiry is bounded by a configured maximum, so that no snapshot is published without a finite validity window.

## CLAIMS

What is claimed is:

1. A computer-implemented method of authorizing actions proposed by autonomous software agents, comprising:
   (a) generating an authorization snapshot identifying a principal, an agent, an explicit set of permitted capabilities, an identity fingerprint computed over a stored identity record of the principal, a revocation epoch, and an expiry;
   (b) ordering, through a Byzantine-fault-tolerant replica group, an operation comprising a cryptographic hash of the authorization snapshot, and obtaining a quorum certificate comprising signatures of at least 2f+1 replicas;
   (c) verifying, at a gateway, the quorum certificate against pinned public keys of the replicas and over a digest of the ordered operation, and publishing the authorization snapshot only upon successful verification;
   (d) upon receiving a proposed action, evaluating one or more non-consensus authorization stages and, only when the evaluation yields a preliminary permit, determining without initiating a consensus round whether the published authorization snapshot covers the proposed action, the determining comprising at least: verifying the hash, verifying the expiry, comparing the revocation epoch of the snapshot with a current revocation epoch read from shared durable storage, recomputing the identity fingerprint from the current stored identity record and comparing it with the fingerprint of the snapshot, and verifying that a permitted capability covers the proposed action;
   (e) when the snapshot covers the proposed action, issuing a permit that references the quorum certificate; and
   (f) when the snapshot does not cover the proposed action or any error occurs, ordering a commitment to the decision through the replica group before any permit is issued.

2. The method of claim 1, further comprising queueing a commitment to each permit issued under step (e), computing a Merkle tree root over a batch of queued commitments, ordering the root through the replica group to obtain a further quorum certificate, and treating a permit as anchored only when its commitment is proven included in a root having a verified quorum certificate.

3. The method of claim 1, further comprising returning a non-permit verdict before the commitment to it is ordered by the replica group, and ordering that commitment after returning, wherein a permit whose consensus ordering is deferred, missing or unverifiable is converted to a blocking verdict.

4. The method of claim 1, wherein authorization stages evaluated after the consensus stage are restricted to adding denials.

5. The method of claim 1, wherein revoking a grant increments the current revocation epoch in the shared durable storage before the revocation completes, such that every snapshot issued under an earlier revocation epoch ceases to cover any action on the next request in every process sharing the storage.

6. The method of claim 1, wherein the operation ordered in step (b) excludes identifiers of the principal, the agent and the capabilities.

7. The method of claim 1, wherein policy, trust and risk are excluded from the authorization snapshot and evaluated on every proposed action.

8. The method of claim 1, further comprising periodically comparing a desired set of grants with the set of published snapshots, withdrawing locally any published snapshot no longer granted, and re-committing through the replica group any snapshot whose capabilities, identity fingerprint or revocation epoch changed or whose validity window is partly elapsed.

9. The method of claim 1, further comprising, after a proposed action is permitted under step (f), adding the capability of that action to a learned grant of the agent subject to an upper bound, wherein an owner-managed grant or owner revocation for the agent prevents the adding.

10. The method of claim 1, wherein the permitted capabilities are explicit service and path pairs without wildcards, a path ending in a separator denoting a subtree.

11. A system comprising a gateway and a plurality of Byzantine-fault-tolerant replicas, each comprising a processor and memory storing instructions that, when executed, cause the system to perform the method of any one of claims 1 to 10.

12. A non-transitory computer-readable medium storing instructions that, when executed by one or more processors, cause the one or more processors to perform the method of any one of claims 1 to 10.

## ABSTRACT

A Byzantine-fault-tolerant replica group commits, by quorum certificate, a short-lived authorization snapshot for an autonomous agent. The snapshot lists explicit capabilities and binds an identity fingerprint, a revocation epoch and an expiry. A gateway verifies the certificate against pinned replica keys and publishes the snapshot. For each proposed action the gateway evaluates policy, trust and risk live. Only for a preliminary permit does it check, locally and without a consensus round, that the snapshot is intact, unexpired, unrevoked against a durable epoch, bound to the current identity and covering the exact action. A hit permits the action with a reference to the certificate and queues a decision commitment for a quorum-committed Merkle anchor. Any miss falls back to a per-action consensus round. Non-permits may be ordered after the reply, but a permit never rests on a deferred order.
