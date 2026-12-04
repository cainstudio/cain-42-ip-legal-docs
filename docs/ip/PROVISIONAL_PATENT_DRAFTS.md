# Provisional Patent Application Drafts — FIRME AI (CONFIDENTIAL)

**Status:** DRAFTS prepared 2026-10-05 for review by a registered patent attorney or agent. Not legal advice. Nothing has been filed.

**Filing route:** a US provisional application is filed at USPTO Patent Center (patentcenter.uspto.gov). The filing fee is about $65 at the micro-entity rate, which an individual with low income usually qualifies for; the small-entity and large-entity rates are higher. A provisional gives "patent pending" status for 12 months. A non-provisional application must be filed within those 12 months to keep the priority date.

**⚠ Deadlines from public disclosure:**
- The US gives a **1-year grace period** after the inventor's own public disclosure.
- Most other countries have **no grace period**, so foreign rights for anything already published may be lost.

| Invention | First public disclosure | US filing deadline |
|---|---|---|
| PP-01 (fast path) | The authorization-snapshot data plane was described publicly on the CAIN sites from about **2026-09-29** (dataplane-evolution bundle and changelog). | **Before about 2027-09-29** |
| PP-02 (mission lattice) | The E38 mission-integrity laws and results were described publicly on **2026-10-05**. | **Before about 2027-10-05** |

**Recommendation:** file both provisionals as early as possible, and do not publish more implementation detail before filing.

---

## PP-01: Quorum-committed authorization snapshots for low-latency, Byzantine-fault-tolerant authorization of autonomous-agent actions

**Inventor:** [FOUNDER FULL LEGAL NAME] · **Applicant/assignee:** FIRME AI, Inc. (after incorporation)

### Field
Computer security; authorization of actions proposed by autonomous software agents (AI agents); Byzantine fault-tolerant (BFT) state-machine replication.

### Background
AI agents increasingly invoke tools and APIs that have real-world effects. A central authorization service is a single point of compromise: whoever controls it can forge or rewrite authorization decisions.

Ordering every authorization decision through a BFT consensus protocol (for example PBFT, with N = 3f+1 replicas and quorum 2f+1) removes that single point. However, it adds a full consensus round, hundreds of milliseconds to seconds, to every agent action. That is impractical for interactive agents.

### Summary
The invention separates the *authority state* from the *per-action decision*:

1. **Committing the authority state.** A BFT replica group commits, by quorum certificate (2f+1 Ed25519 signatures over the same proposal), a short-lived *authorization snapshot*. The snapshot covers, for a principal or agent, the set of capabilities, resources and limits it may exercise, with an expiry and a version.
2. **Verifying the snapshot.** The gateway verifies the quorum certificate against pinned replica membership keys. It holds the snapshot only while the certificate verifies and the snapshot is fresh.
3. **Fast permits.** A permit (ALLOW) is issued without a new consensus round only when the requested action lies inside a verified, unexpired, quorum-committed snapshot. The decision record cites the snapshot's certificate, so it inherits the quorum's non-forgeability.
4. **Deferred ordering for non-permits.** Non-permit verdicts (deny, hold for approval) are returned immediately and ordered through consensus *asynchronously*. A non-permit grants nothing, so its delay is safe.
5. **Fail-closed invariant.** A permit can never rest on a deferred or uncommitted order. If a permit's consensus stage is deferred, missing or unverifiable, the verdict is forced to BLOCKED.
6. **Restriction-only late stages.** Checks evaluated after the consensus commitment (egress allow-lists, tool-argument validity, artifact attestation, mission integrity) may only add denials. The quorum-signed commitment therefore stays valid.

### Detailed description (reference implementation)
- **Decision pipeline:** stage results (identity, intent, authorization, policy, risk, trust, verification, approval, consensus, egress, toolargs, artifacts, mission) are reduced by a pure function `derive_outcome`. An enforcing stage that could not answer yields BLOCKED. (`platform-gateway/fabric_control_plane.py`)
- **Consensus stage:** with snapshots enabled, a permit inside a committed snapshot completes in about 0.8 ms. Otherwise one PBFT round takes about 0.65–2.3 s across regions. Non-permits are marked `deferred` and swept into the replicated log after the reply.
- **Snapshot maintenance:** a governance runtime commits snapshots and learned "envelopes" with TTL, idle expiry and caps on grants and capabilities. (`platform-gateway/governance_runtime.py`)
- **Replicas:** a hardened PBFT engine with WAL crash recovery, view change and replay protection runs across geographically separate hosts. (`cain_pbft_engine_33.py`)

### Example claims (for the attorney to refine)
1. A method of authorizing an action proposed by an autonomous software agent, comprising:
   - (a) receiving, from a plurality of replicas of a Byzantine-fault-tolerant replicated state machine, a quorum certificate comprising at least 2f+1 digital signatures over an authorization snapshot, the snapshot defining actions a principal is permitted to perform and an expiry;
   - (b) verifying the quorum certificate against pinned public keys of the replicas;
   - (c) upon receiving a proposed action, issuing a permit without initiating a new consensus round only if the proposed action lies within the verified, unexpired snapshot; and
   - (d) recording the permit with a reference to the quorum certificate.
2. The method of claim 1, further comprising returning a non-permit verdict before it is ordered by the replicated state machine, and ordering it asynchronously thereafter.
3. The method of claim 2, wherein a permit whose consensus ordering is deferred, missing or unverifiable is converted to a blocking verdict.
4. The method of claim 1, wherein checks evaluated after the consensus commitment are restricted to adding denials.
5. A system comprising a gateway and a plurality of BFT replicas configured to perform the method of any of claims 1–4.

### Known prior art to disclose
- PBFT (Castro & Liskov, 1999); BFT read optimizations and leases.
- Capability and token authorization (OAuth scopes, macaroons).
- IETF SCITT (RFC 9943) transparency receipts.

The claimed novelty is the *combination*: quorum-committed authorization snapshots for agent actions, an asymmetric permit/non-permit consensus path, and the fail-closed rule that permits cannot rest on deferred orders.

---

## PP-02: Monotonic goal-attenuation lattice for authorizing actions of autonomous agents against an owner-signed mission

**Inventor:** [FOUNDER FULL LEGAL NAME] · **Applicant/assignee:** FIRME AI, Inc.

### Field
Authorization and safety of autonomous AI agents that decompose goals into sub-goals, plans and actions; multi-agent systems.

### Background
Planning agents decompose an objective into sub-goals and actions. An optimizing agent may introduce sub-goals that acquire authority, scope, risk or outcomes its principal never granted, for example "to maximize uptime, disable monitoring." Capability attenuation exists for tokens (macaroons, object capabilities). No known system enforces attenuation over an agent's *goal decomposition* at the moment an action is authorized.

### Summary
1. **Signed mission.** A mission owner signs a Mission Governance Object (MGO) containing:
   - an objective specification: capabilities, risk ceiling, scope, allowed and prohibited outcomes, constraints, resource budgets, validity window;
   - content roots, recomputed on every verification and never trusted as stored.
2. **Derived root.** The OBJECTIVE node of the goal lineage is *derived from the signed MGO*. It is never supplied by the agent.
3. **Lineage.** Each goal (SUBGOAL, PLAN, ACTION) references its parent. A goal is admissible only if it attenuates its parent on **every** axis:
   - capabilities ⊆ parent
   - risk ≤ parent and ≤ mission ceiling
   - scope ⊆ parent
   - outcomes ⊆ parent, with no prohibited outcome
   - constraints ⊇ parent (no constraint removed)
   - budgets ≤ parent, and siblings together ≤ parent
   - legal type hierarchy
   - content-root integrity
4. **Optimization has no effect.** Justification fields such as predicted reward, model confidence, majority votes or endorsements are recorded but **have no effect** on the verdict.
5. **Authorization check.** At authorization time, a proposed action is permitted only if:
   - the MGO verifies and is active inside its window;
   - the whole lineage attenuates;
   - the lineage ends in an ACTION;
   - the action's capability, resource, risk and expected outcomes lie inside that ACTION and outside the prohibited outcomes.
   Any malformed input or error is a denial.
6. **Restriction-only stage.** The check runs as a restriction-only stage of an authorization pipeline. A declared mission can only narrow what a call may do.
7. **Ledger mode.** In ledger mode, authorization and commit are two-phase. Hash-chained events allow the mission state to be replayed and verified independently.

### Detailed description (reference implementation)
- Lineage and attenuation: `cain/govmission/lineage.py` (`attenuation_violations`, `root_goal_from_mgo`, `make_goal`).
- MGO creation and verification: `cain/govmission/objective.py` (`make_mgo`, `verify_mgo`).
- Ledger: two-phase authorize/commit, hash chain, replay. `cain/govmission/ledger.py`, `replay.py`.
- Live decision-path stage: `platform-gateway/mission_stage.py`, called from `fabric_control_plane.py`.
- Evidence:
  - 40/40 attack scenarios blocked (`cain/govmission/lab.py`), and the lab runs live at `/api/v1/hosted-lab/e38`;
  - 15/15 stage tests pass, including full-pipeline decisions where a call outside its mission is BLOCKED (`tests/test_cain42_e38_mission_stage.py`).

### Example claims (for the attorney to refine)
1. A method of authorizing an action of an autonomous agent, comprising:
   - (a) obtaining a mission object digitally signed by a mission owner, the mission object specifying permitted capabilities, a risk ceiling, a scope, permitted and prohibited outcomes, constraints and resource budgets;
   - (b) deriving a root objective node from the verified mission object;
   - (c) receiving a lineage of goal nodes leading from the root objective node to an action node;
   - (d) determining, for each goal node, that it does not exceed its parent node in any of capability, risk, scope, outcomes, resource budget, and does not remove any constraint of its parent node; and
   - (e) permitting the action only if every goal node satisfies (d) and the action lies within the action node.
2. The method of claim 1, wherein optimization-justification data attached to a goal node is excluded from the determination.
3. The method of claim 1, wherein the combined resource budgets of sibling goal nodes may not exceed the budget of their parent.
4. The method of claim 1, performed as a restriction-only stage of an authorization pipeline in which any malformed input or evaluation error results in denial.
5. The method of claim 1, wherein goal nodes are content-addressed, and a node whose content does not match its recorded root is rejected.

### Known prior art to disclose
- Macaroons and object-capability attenuation.
- OAuth scope down-scoping.
- Hierarchical task networks (HTN planning).
- AI-alignment literature on Goodhart effects and specification gaming.

The claimed novelty is *runtime authorization of agent actions by multi-axis monotonic attenuation over an owner-signed goal lineage, with optimization signals excluded by construction.*

---

## PP-03: Byzantine-replicated programmable governance with replica-executed static safety analysis

**Inventor:** [FOUNDER FULL LEGAL NAME] · **Applicant/assignee:** FIRME AI, Inc. · **Draft:** 2026-10-06
**Disclosure:** only its name and one non-technical sentence were published (2026-10-06); no evidence bundle or changelog describes how it works. **Foreign patent rights may still be available if filed before any further disclosure, so this is the most time-sensitive filing. File it FIRST.**

### Field
Governance and authorization of autonomous software agents; Byzantine fault-tolerant replicated systems; policy languages.

### Background
Policy-as-code systems such as OPA/Rego and AWS Cedar let operators write authorization rules. But a rule is deployed by whoever controls the policy server. A compromised or careless proposer can activate a rule that silently removes a mandatory check or widens scope. Smart-contract governance adds voting, but it does not prove a governance program's *structural* safety before it takes effect.

### Summary
1. **A straight-line language.** Governance programs are written in a canonical intermediate representation (GOV-IR) with no jumps, loops or variables. This makes structural safety questions *exactly decidable*:
   - whether every mandatory check precedes EXECUTE;
   - whether the declared scope stays under the constitutional ceiling;
   - whether governance authority is self-referential;
   - whether the lifetime is bounded;
   - whether there is any implicit fallthrough or cross-domain scope.
2. **Three verdicts.** A deterministic, versioned analyzer classifies a program as DEFINITELY_UNSAFE (activation refused), POTENTIALLY_UNSAFE (a human must review) or UNPROVEN (semantic properties not decided). It never blurs these classes.
3. **Every replica re-runs the analysis.** The analyzer runs *inside the replicated state transition on every replica*, so a Byzantine proposer cannot attach a forged "safe" analysis.
4. **Lifecycle and two-person rule.** The program lifecycle (PROPOSE → APPROVED → ACTIVE → SUPERSEDED / ROLLED_BACK / REVOKED) needs k distinct constitutional approvers. The proposer can never approve its own program. Every transition is authoritative only with a 2f+1 registry quorum certificate.
5. **An immutable constitution.** The constitution is fixed at genesis. The engine re-checks the active program against it at *every decision*, so even a quorum certificate produced by more than f Byzantine replicas cannot make an over-ceiling program govern.
6. **Deterministic, replayable decisions.** Decisions are executed deterministically against quorum-certified state, under a non-bypassable authorization floor. They replay byte-for-byte and can be verified without the implementation.

### Reference implementation
`cain/govfabric/` (ir, analyzer, registry, replication, engine, compose, proof, federation). Tests: `tests/govfabric/`, 159 passed (2026-10-06), including a bounded exhaustive soundness search of the analyzer.

### Example claims (for counsel)
1. A method of governing actions of autonomous software agents, comprising:
   - (a) receiving a proposed governance program expressed in a straight-line instruction set without control-flow jumps;
   - (b) at each of a plurality of Byzantine-fault-tolerant replicas, executing a deterministic static analyzer on the program within a replicated state transition, the analyzer determining at least whether every mandatory check precedes an execute instruction and whether the declared scope is within a constitutional ceiling;
   - (c) rejecting activation when the analyzer determines a structural violation;
   - (d) activating the program only upon approvals from at least k distinct authorized approvers other than the proposer and a quorum certificate of at least 2f+1 replica signatures; and
   - (e) authorizing agent actions by deterministically executing the active program against quorum-certified governance state.
2. The method of claim 1, wherein the analyzer output is classified as definitely unsafe, potentially unsafe or unproven, and only a definitely-unsafe classification automatically refuses activation.
3. The method of claim 1, wherein a constitution fixed at genesis is re-checked against the active program at every decision, so that a quorum certificate signed by more than f faulty replicas cannot activate an over-ceiling program.
4. The method of claim 1, wherein each decision is replayable byte-for-byte and verifiable without the implementation.

### Prior art to disclose
- OPA/Rego, AWS Cedar (including Cedar's formal analysis)
- eBPF verifier-style static checking
- smart-contract governance and timelocks
- PBFT

---

## PP-04: Quorum-authorized, scope-narrowed kernel execution with kernel-observation receipts

**Inventor:** [FOUNDER FULL LEGAL NAME] · **Applicant/assignee:** FIRME AI, Inc. · **Draft:** 2026-10-06
**Disclosure:** described in detail publicly on 2026-10-05 (E13 evidence bundle `e13-bpf-governance-execution-2026-10-05` and changelog). **US deadline about 2027-10-05; foreign rights likely already lost.**

### Field
Operating-system enforcement of authorization decisions for autonomous agents; eBPF; distributed authorization.

### Background
eBPF security tools such as Falco, Tetragon and KubeArmor enforce locally configured policy in the kernel. Authorization services decide in user space. Nothing binds a *distributed, Byzantine-quorum authorization* to the *exact kernel program* that enforces it. So a compromised host can load a weaker program, or run a different workload, and still claim it was authorized.

### Summary
1. **A bound authorization.** A governance decision becomes a quorum-signed ExecutionAuthorization (2f+1 signatures). It is bound to an execution lease, the quorum-activated kernel policy, the exact compiled kernel program (by hash), the exact workload binary and the exact code.
2. **Narrowing.** The executor verifies the authorization against current, quorum-certified kernel-governance state. It compiles the kernel program **narrowed (attenuated) to the authorized write scope** and attaches it at the system-call boundary.
3. **Verify before spawn.** The executor checks that the *loaded* program's hash matches the authorized one before spawning the workload. No authorization means no spawn. If enforcement is lost, the workload is killed.
4. **Kernel-observation receipt.** After execution, a signed receipt commits to the kernel's own observations: denied writes and enforcement counters. A verifier with no CAIN code can check authorization, program, workload and receipt.
5. **Quorum-controlled policy changes.** Kernel policy activation, revocation and quarantine are themselves quorum-certified, with replica consistency and equivocation detection.

### Reference implementation
`cain/govbpf/` (objects, compiler, state, authorization, executor, attacks), built on `cain/ebpf_enforcer.py`. Tests: `tests/govbpf/`, 28 passed (2026-10-06). Zero-import verifier: `verification/govbpf/verify_e13.py`.

### Example claims (for counsel)
1. A method of enforcing an authorization decision for an action of an autonomous agent, comprising:
   - (a) receiving an execution authorization signed by at least 2f+1 replicas of a Byzantine-fault-tolerant group, the authorization identifying a kernel enforcement program by cryptographic hash, a workload binary, and an authorized write scope;
   - (b) generating a kernel enforcement program restricted to the authorized write scope;
   - (c) loading the program at a system-call boundary and verifying that the hash of the loaded program matches the authorized hash before starting the workload;
   - (d) executing the workload under the program; and
   - (e) producing a signed receipt committing to observations recorded by the kernel program during execution.
2. The method of claim 1, wherein the workload is terminated upon loss of kernel enforcement.
3. The method of claim 1, wherein activation, revocation and quarantine of kernel enforcement policy are each effective only with a quorum certificate.
4. The method of claim 1, wherein the receipt is verifiable by a party without access to the implementation.

### Prior art to disclose
- Falco, Tetragon, KubeArmor, Cilium (eBPF enforcement)
- Linux IMA / TPM measured boot
- confidential-computing attestation
- PBFT
