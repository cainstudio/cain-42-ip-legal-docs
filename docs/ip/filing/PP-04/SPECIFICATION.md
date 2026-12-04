# QUORUM-AUTHORIZED, SCOPE-NARROWED KERNEL EXECUTION WITH KERNEL-OBSERVATION RECEIPTS

## CROSS-REFERENCE TO RELATED APPLICATIONS

None.

## FIELD

The present disclosure relates to operating-system enforcement of authorization decisions for autonomous software agents, including artificial-intelligence (AI) agents. More particularly, it relates to binding a Byzantine-quorum authorization to the exact kernel enforcement program, workload binary and code that execute under it, and to producing receipts of what the kernel observed.

## BACKGROUND

Autonomous agents increasingly execute code and processes that touch files, networks and other programs. Kernel-level security tools based on the extended Berkeley Packet Filter (eBPF) or Linux security modules enforce locally configured policies at system-call boundaries. Authorization services, separately, decide in user space whether an action may proceed.

Nothing binds a distributed authorization decision to the exact kernel program that enforces it. A compromised or misconfigured host can therefore:
- load a weaker kernel program than the one that was authorized;
- run a different workload binary or different code;
- widen the scope of what the workload may write;
- reuse an authorization;
- claim afterwards that execution was authorized and enforced.

Measured-boot and remote-attestation systems attest what software was loaded on a host, but they do not bind a per-action authorization from a fault-tolerant quorum to the kernel program, the workload and a receipt of the kernel's own observations during that action.

## KNOWN PRIOR ART

Cumulative ("salami") accumulation and its defense are known: the Cloud Security Alliance research note
"Salami Slicing: Cumulative Trust Exploitation in LLMs" (2026) and arXiv:2604.11309 propose Cumulative
Query Auditing. Single-use capability tokens and delegation-chain attenuation are specified in the OAuth
attenuating-agent-token drafts. The novelty of the present disclosure is therefore narrow: the cumulative
window aggregates **per-tool-call resource and economic budgets under a quorum-committed decision** rather
than prompt text; it is **keyed on the principal so a caller-chosen trajectory identifier cannot reset it**;
and it is **charged atomically under the commit lock** together with the decision it bounds.

## SUMMARY

A group of governance replicas, fixed at genesis, holds a small consensus-relevant **kernel-governance state**: tenant, epoch, the active kernel policy with the hash of its compiled program, revocations, and quarantined agents. Every change to that state requires a quorum certificate of at least a threshold of distinct replica signatures over a body that binds the previous governance root and the next epoch. A node never activates a policy because another node sent it. It recompiles the policy itself and checks that the program hash matches.

A governance decision to let an agent execute becomes an **ExecutionAuthorization**, signed by a quorum, that binds:
- an execution lease and its digest;
- the governance epoch and root;
- the active policy hash and compiled program hash;
- the workload's process scope and binary hash;
- the exact code hash;
- an authorized write scope, normalized to directory prefixes;
- a single-use nonce;
- a validity window no longer than the lease.

An executor verifies the authorization against the current governance state. Any later revocation or quarantine changes the governance root and therefore invalidates outstanding authorizations. The executor then:
1. compiles the active policy **narrowed (attenuated) to the authorized write scope**, which must lie within the policy;
2. attaches the resulting kernel program at the system-call boundary;
3. checks that the program file **actually loaded** hashes to the expected program;
4. consumes the nonce;
5. runs the exact authorized code under the authorized binary;
6. kills the workload if enforcement is lost;
7. collects the kernel's own observations (for example denied writes and enforcement counters).

It produces a signed **EnforcementReceipt** that commits to the authorization, the programs, the code, the result and a Merkle root of the observations. Receipts are hash-chained. Without a valid authorization, no process is spawned. Kernel observations are evidence only and never feed back into authorization.

## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1 is a block diagram of governance replicas, an authorizer, an executor with a kernel enforcement point, and a verifier.

FIG. 2 is a flowchart of quorum-certified activation of a kernel policy.

FIG. 3 is a flowchart of issuing an ExecutionAuthorization.

FIG. 4 is a flowchart of verifying an ExecutionAuthorization against current kernel-governance state.

FIG. 5 is a flowchart of governed execution under an attenuated kernel program.

FIG. 6 is a flowchart of receipts, observation roots and replica consistency.

## DETAILED DESCRIPTION

The following describes embodiments with reference to a reference implementation. Names, values and formats are examples only.

### 1. System (FIG. 1)

A system 100 includes:
- governance replicas 102, for example N = 4 replicas with a threshold of 3, tolerating f = 1 faulty replica;
- an authorizer 104 that turns governance decisions into ExecutionAuthorizations;
- an executor 106 on a host with a kernel enforcement point 108;
- a verifier 110.

In one embodiment the enforcement point uses kernel probes on system-call entry points with an override of the return value (for example kprobe with `bpf_override_return`), scoped to threads of the workload process by a "sticky" thread scope keyed on the workload's process name. In other embodiments it uses BPF Linux-security-module hooks, seccomp filters, or another in-kernel enforcement mechanism whose program can be hashed.

The executor refuses to run on a host that lacks the required kernel facilities, reporting UNSUPPORTED rather than running unenforced.

### 2. Kernel policy and deterministic compilation

A canonical kernel policy contains:
- schema, tenant and governance epoch;
- the enforcement mode;
- the workload's process scope (command name);
- write prefixes, execute prefixes and allowed network destinations;
- a version.

The policy hash is a domain-separated digest of the canonical policy.

A compiler deterministically turns the policy into kernel program text: identical policies give byte-identical text. It emits an artifact containing:
- the policy hash and the policy;
- the epoch;
- the compiler version;
- the hash of the enforcer source that generated the text, so that a compiler change is a visible artifact change;
- the enforcement mechanism;
- the program text and its SHA-256 hash;
- `grants_authority = false`.

Unsupported policies are rejected, never silently downgraded.

### 3. Kernel-governance state and quorum-certified changes (FIG. 2)

**Genesis.** Genesis fixes the tenant, the replica public keys and the threshold. The initial state has epoch 0, no active policy, empty revocation sets (authorization, lease, agent), an empty quarantine list, a set of used nonces and an empty history.

**Governance root.** The governance root is a Merkle root over these sections:
- tenant;
- epoch;
- replica set and threshold;
- the active policy hash and program hash;
- revocations;
- quarantine;
- the digests of the certificates in the history.

Consumed nonces are local replay state and are excluded, so consuming one nonce does not invalidate other outstanding authorizations.

**Quorum certificates.** A quorum certificate is a body together with signatures, in one embodiment Ed25519, over a domain-separated encoding of the body. It is valid only if at least a threshold of **distinct** genesis replicas produce valid signatures. Duplicate signers and unknown signers are not counted.

**Activation (FIG. 2).**
1. **202** A proposer builds an activation body: tenant, previous root, new epoch (current + 1), policy hash, program hash and compiler version.
2. **204** Replicas validate the body and sign it.
3. **206** At each node, activation checks:
   - the certificate is valid;
   - the tenant matches;
   - the new epoch is exactly the next epoch (no skip, no rollback);
   - the previous root equals the node's current root (no stale or forked proposal);
   - the policy's epoch and tenant match.
4. **208** The node **recompiles the policy itself** and requires its own policy hash and program hash to equal the certified ones.
5. **210** Only then does it atomically swap in the active policy, advance the epoch and append the certificate digest to the history. Any failure leaves the state unchanged.

**Revocation, quarantine and release.** These use a separate certificate type, bound to the tenant, the current epoch and the previous root. Supported kinds are authorization, lease and agent revocation, quarantine and release. A revoked agent cannot be released, and duplicate revocations are rejected. Each applied change alters the governance root.

**Replay.** The state can be rebuilt from genesis and the certified event log.

### 4. ExecutionAuthorization (FIG. 3)

**Issuing.**
1. **302** The authorizer builds a body containing:
   - schema, an authorization identifier and the decision ALLOW;
   - the tenant;
   - the execution lease (agent, tenant, resource, epoch, issue and expiry times) and its digest;
   - the governance epoch and root;
   - the active policy hash and program hash;
   - the workload process scope and binary SHA-256;
   - the write scope, normalized to a sorted set of directory prefixes;
   - the code SHA-256;
   - a nonce;
   - the issue time, and an expiry equal to the lesser of the issue time plus a time-to-live and the lease expiry.
2. **304** A quorum of governance replicas signs the body.

The authorization is the only path from a governance decision to governed execution. A policy, a compiled program, a kernel observation or a receipt is never accepted in its place.

**Verifying (FIG. 4).** The executor verifies against the **current** state. Any exception is a denial, and each check yields a named denial code:
- **402** Schema; quorum validity against the genesis replicas and threshold; decision ALLOW.
- **404** Tenant, for both the body and the lease. The lease digest matches the lease. The epoch, for both the body and the lease, equals the current epoch.
- **406** An active policy exists. The policy hash and program hash equal the active ones. The governance root equals the current root, so any revocation or quarantine issued after the authorization invalidates it.
- **408** The authorization and lease are not revoked. The agent is not revoked or quarantined. If the caller asserts an agent identity, it must match the lease.
- **410** The nonce is unused. The current time lies inside the authorization window and the lease window, and the authorization does not outlive the lease.
- **412** The workload process scope matches the policy. The binary hash about to execute equals the authorized binary hash (otherwise PROCESS_SUBSTITUTED). The code hash equals the authorized code hash (otherwise CODE_MUTATED).
- **414** The write scope is non-empty, and each entry lies within the policy's write prefixes (otherwise SCOPE_AMPLIFIED). The lease's resource lies within the write scope, so that authority for resource A is never authority for resource B.

### 5. Governed execution (FIG. 5)

1. **502** Refuse on an unsupported host or if there is no active policy, producing a signed denial receipt with `spawned = false`.
2. **504** Install the workload binary under the scoped process name, and compute its hash.
3. **506** Verify the authorization (Section 4). On failure, produce a denial receipt and spawn nothing.
4. **508** Build the **attenuated policy**: the active policy with its write prefixes replaced by the authorization's write scope. Each entry must lie within the active policy; otherwise compilation is refused. Compile it into the enforced program.
5. **510** Attach the enforced program at the system-call boundary, with a program tag derived from the attenuated policy's hash.
6. **512** Read the program file that was actually loaded and compute its hash. If it differs from the compiled artifact's hash, refuse (LOADED_PROGRAM_MISMATCH) before spawning.
7. **514** Record the nonce as consumed **before** execution.
8. **516** Run the exact code under the authorized binary with a timeout. A watchdog kills the workload if the enforcer is lost during the run.
9. **518** After the enforcer has stopped and its event stream has been drained to its end, collect the kernel's events, for example denied write attempts with system call, process identifier, verdict and path. Also collect enforcement telemetry, including kernel denial counters and reported lost events, so that loss of observations is stated rather than implied.

### 6. Receipts and consistency (FIG. 6)

**Observations.** Each kernel event is normalized into an observation that records:
- an identifier;
- the system call, process identifier, verdict and detail;
- the policy hash, program hash, epoch and authorization identifier.

The observation root is a Merkle root over the observations.

**EnforcementReceipt.** The receipt body includes:
- the executor and the authorization identifier and digest;
- the decision (EXECUTED or DENY), the reason and whether a process was spawned;
- the code hash and the governance epoch and root;
- the active program hash, the enforced (attenuated) program hash, the enforced policy hash and the loaded program hash;
- the return code and the output hash;
- whether the workload was killed for loss of enforcement;
- the observation root and count, observation status and scope, the kernel denial count and the reported lost events;
- the run time and timestamp.

The body also carries a sequence number and the digest of the previous receipt, which forms a hash chain. Deleting or reordering any receipt is therefore detectable. The executor signs the body.

**Replica reports.** Replicas may sign reports of (tenant, epoch, root), optionally including the executor's receipt-chain head and count. A consistency function determines which replicas agree on which root at an epoch:
- a replica that reports two roots is an equivocator and is excluded;
- forged reports are rejected;
- divergent replicas are identified;
- the result is AGREED only if exactly one root has at least the threshold of supporters. Disagreement yields NO_QUORUM and never authorization.

**Independent verification.** A verifier holding the genesis replica keys can check, without the implementation:
- the authorization's quorum;
- the binding of program, policy, binary and code hashes;
- the receipt's signature and chain;
- the observation root.

Kernel observations are data in the receipt. They never feed back into authorization.

### 7. Additional embodiments

- The replicas may be the replicas of a production Byzantine-fault-tolerant consensus cluster (for example PBFT, HotStuff or Tendermint), with the kernel-governance state as part of the replicated state.
- The loaded-program check may use a kernel-provided program tag or digest instead of hashing a program file.
- Hardware attestation (for example a TPM quote or a confidential-computing report) may be added to the receipt to attest the executor host and the enforcer.
- The attenuated scope may cover network destinations, executable paths or system calls in addition to write prefixes.
- The workload may be a container, a microVM, a WebAssembly module or an interpreter process.

### 8. Reduction to practice

The reference implementation is in Python, in `cain/govbpf/`:
- `objects`, `compiler`, `state`, `authorization`, `executor`, `evidence` and `attacks`;
- built on `cain/ebpf_enforcer.py`, which generates bpftrace kprobe programs with `bpf_override_return`.

A zero-import verifier is at `verification/govbpf/verify_e13.py`.

Test results on 2026-10-06:
- 28 tests in `tests/govbpf` were run. A timing-sensitive live kernel burst test failed once in a full run and passed on re-run.
- An attack lab blocked 29 of 29 attacks: replay, sub-threshold, duplicate-signer and outsider quorums, body tampering, policy and program substitution, stale epoch, revocation, quarantine, expiry, scope amplification, cross-resource use, process and code substitution, identity substitution, wrong tenant, observation or program presented as authorization, unauthorized activation, policy-hash lies, epoch skip, activation replay, stale revocations, release of a revoked agent, equivocation and forged replica reports.

In the reference implementation the replicas are key holders in one process. They are not yet the production consensus clusters.

## FURTHER EMBODIMENTS

In one embodiment, the single-use nonce of an execution authorization is consumed atomically at the enforcement boundary itself, before the downstream tool is invoked, in a process-wide store bounded by the authorization's expiry. Presenting the same authorization twice within its validity window is refused with a replay indication even though the signature remains valid.

In a further embodiment, an execution authorization is bound to the exact action and resource of the delegated scope at each link of a delegation chain, so that a child authorization that names a different action than its parent is refused even when the child's scope list is a subset of the parent's scope.

In a further embodiment, the authorization decision record is bound to a populated evidence receipt (an evidence identifier, the decision, the action hash, the trajectory identifier and the issue time) that is included in the sealed cryptographic commitment and in the Merkle root of the decision, so that the evidence stage commits to a non-empty receipt rather than to the digest of an empty object.

In a further embodiment, trust state, trajectory commitments and consumed nonces are persisted to durable storage and reloaded when the runtime restarts, so that a restart neither resets the trust state of a principal nor re-opens the replay window of a previously consumed authorization.

In a further embodiment, a temporal trust update is asymmetric: a positive recovery is capped at a first bound and scaled by a recovery pace, while a negative event is bounded by a larger second bound, and a diagnostic reports whether the recovery was clamped at the cap.

## CLAIMS

What is claimed is:

1. A computer-implemented method of enforcing an authorization decision for an action of an autonomous software agent, comprising:
   (a) receiving an execution authorization comprising signatures of at least a threshold number of distinct replicas of a fault-tolerant replica group, the execution authorization identifying, by cryptographic hash, a kernel enforcement program, a workload binary and code to be executed, and identifying an authorized write scope;
   (b) verifying the execution authorization against current replicated kernel-governance state;
   (c) generating a kernel enforcement program restricted to the authorized write scope, the authorized write scope lying within an active kernel policy;
   (d) loading the generated program at a system-call boundary of an operating-system kernel and verifying that a hash of the program as loaded matches an expected hash before starting the workload;
   (e) executing the code under the workload binary while the program is enforced, wherein no workload is started if any of steps (b) to (d) fails; and
   (f) producing a signed receipt committing to the execution authorization, the hash of the loaded program and observations recorded by the kernel enforcement program during execution.

2. The method of claim 1, wherein the kernel-governance state has a governance root computed over at least an epoch, the active policy, revocations and quarantined agents, the execution authorization binds the governance root, and step (b) rejects the execution authorization when the bound governance root differs from the current governance root.

3. The method of claim 1, wherein activating a kernel policy requires a quorum certificate over a body binding a previous governance root and a next epoch, and each node recompiles the policy and compares its own program hash with the certified program hash before activating.

4. The method of claim 1, wherein step (b) comprises verifying that a hash of the workload binary about to execute and a hash of the code about to execute equal those identified in the execution authorization.

5. The method of claim 1, wherein the execution authorization binds an execution lease identifying a resource, and step (b) rejects the execution authorization unless the resource lies within the authorized write scope.

6. The method of claim 1, wherein a single-use nonce of the execution authorization is recorded as consumed before the code is executed.

7. The method of claim 1, wherein the workload is terminated upon loss of kernel enforcement during execution.

8. The method of claim 1, wherein receipts are hash-chained, each receipt committing to a digest of its predecessor, and the observations are committed as a Merkle root.

9. The method of claim 1, wherein the observations recorded by the kernel are excluded from any authorization decision.

10. The method of claim 1, further comprising collecting signed reports of governance roots from the replicas, excluding any replica that reports two different roots for the same epoch, and determining agreement only when a single root is reported by at least the threshold number of non-excluded replicas.

11. A system comprising one or more processors and memory storing instructions that, when executed, cause the system to perform the method of any one of claims 1 to 10.

12. A non-transitory computer-readable medium storing instructions that, when executed by one or more processors, cause the one or more processors to perform the method of any one of claims 1 to 10.

## ABSTRACT

A quorum of governance replicas holds a small kernel-governance state: epoch, active kernel policy and program hash, revocations and quarantine. Each change is quorum-certified, bound to the previous root and recompiled by every node before activation. An execution authorization signed by the quorum binds a lease, the governance root, the policy and program hashes, the workload binary, the exact code, an authorized write scope and a single-use nonce. An executor verifies it against current state, compiles the active policy narrowed to the authorized scope, and attaches it at the system-call boundary. It checks the loaded program's hash before spawning, runs the exact code, and kills it if enforcement is lost. It then signs a hash-chained receipt committing to the authorization, programs, result and a Merkle root of the kernel's own observations. Without a valid authorization nothing is spawned.
