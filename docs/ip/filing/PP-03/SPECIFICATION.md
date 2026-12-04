# BYZANTINE-REPLICATED PROGRAMMABLE GOVERNANCE OF AUTONOMOUS SOFTWARE AGENTS WITH REPLICA-EXECUTED STATIC SAFETY ANALYSIS

## CROSS-REFERENCE TO RELATED APPLICATIONS

None.

## FIELD

The present disclosure relates to computer security, and more particularly to governing the actions of autonomous software agents, including artificial-intelligence (AI) agents, by means of governance programs that are statically analyzed, approved and activated through a Byzantine-fault-tolerant replicated state machine and executed deterministically against quorum-certified state.

## BACKGROUND

Autonomous software agents increasingly invoke tools, application programming interfaces, processes and network services that produce real-world effects. Organizations need a way to express which actions such agents may take, and need that expression to be enforced reliably.

Policy-as-code systems allow an operator to write authorization rules in a policy language and evaluate them at runtime. In such systems the rule set is typically deployed by whoever controls the policy server or its configuration pipeline. A compromised, malicious or careless proposer can therefore activate a rule that silently removes a mandatory check (for example an identity or revocation check), widens the scope of what agents may touch, grants authority over the governance system itself, or remains valid indefinitely. Formal analysis tools for policy languages exist, but they are run by the operator, outside the activation path, and their result is not bound to the activation decision; a party that controls activation can simply skip the analysis or present a forged result.

Byzantine-fault-tolerant (BFT) state-machine replication allows a group of N = 3f + 1 replicas to agree on a sequence of operations even when up to f replicas are arbitrarily faulty, by requiring a quorum certificate of at least 2f + 1 replica signatures. Smart-contract platforms use replicated execution and on-chain voting for governance. However, these systems do not establish, before a governance rule takes effect, that the rule is structurally safe, and general-purpose contract languages are Turing-complete, so most structural safety questions about them are undecidable.

There is therefore a need for a governance mechanism in which (i) structural safety of a governance rule is decided exactly, (ii) that decision is made inside the replicated state transition by every replica rather than asserted by a proposer, (iii) activation requires both independent human or institutional approval and a Byzantine quorum, (iv) a fixed constitution bounds every rule even if more than f replicas are faulty, and (v) every resulting authorization decision is deterministic, replayable and independently verifiable.

## SUMMARY

In one aspect, a method governs actions of autonomous software agents. A governance program is expressed in a straight-line governance intermediate representation (GOV-IR) consisting of a finite sequence of check instructions followed by a terminal instruction, with no jumps, loops, calls or mutable variables. Because the representation is straight-line, the set of checks that precede any terminal is exactly determined by the program text, and the program terminates in at most as many steps as it has instructions.

A deterministic, versioned static analyzer evaluates a proposed program against a constitution. The analyzer determines at least (a) whether every mandatory check precedes an EXECUTE terminal, (b) whether every entry of the program's declared scope lies under the constitutional ceiling, (c) whether the scope touches the governance namespace itself, (d) whether the program's validity lifetime exceeds a constitutional maximum, (e) whether the program lacks a terminal instruction, and (f) whether the scope extends to a foreign domain. The analyzer classifies each finding into one of separate classes, in one embodiment DEFINITELY_UNSAFE, POTENTIALLY_UNSAFE and UNPROVEN, and does not merge these classes.

The analyzer is executed inside the replicated state transition by each replica of a BFT replica group. A proposal is recorded as REJECTED_UNSAFE when the analyzer reports a DEFINITELY_UNSAFE finding. Because every honest replica recomputes the analysis deterministically and votes only on the post-state it computes itself, a Byzantine proposer cannot attach a forged safe analysis.

A program that is not rejected becomes active only after approvals from at least k distinct constitutional authorities (k at least two), none of whom is the proposer and each of whose approval authority covers the whole scope of the program, and only by operations each committed with a quorum certificate of at least 2f + 1 replica signatures.

The constitution is fixed at genesis of the replicated registry and no operation can change it. At every authorization decision the execution engine re-checks the governing program against the constitution, so that even a quorum certificate produced with more than f faulty replicas cannot cause an over-ceiling program to authorize an action.

Authorization decisions are produced by executing the active program deterministically against quorum-certified governance state, followed by a non-bypassable authorization floor. Each decision includes a full execution trace and digests binding it to the request, the program and both certified states, so that it can be replayed byte-for-byte and verified by a party that does not have the implementation.

Further aspects include a system and a non-transitory computer-readable medium configured to perform the method, non-amplifying composition of governance programs, and a portable governance program proof.

## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1 is a block diagram of a system in which autonomous agents submit action requests to a governance engine backed by two quorum-certified state machines.

FIG. 2 is a state diagram of the lifecycle of a governance program in the replicated registry.

FIG. 3 is a flowchart of the static safety analysis performed by every replica.

FIG. 4 is a sequence diagram of one replicated registry transition, from signed operation to quorum certificate and commit.

FIG. 5 is a flowchart of the deterministic decision procedure, including the non-bypassable authorization floor.

FIG. 6 is a flowchart of independent verification of a governance program proof.

## DETAILED DESCRIPTION

The following description sets out embodiments with reference to a reference implementation. Specific values, names and formats are examples; they do not limit the disclosure. Where the description says "in one embodiment," other embodiments may differ.

### 1. System overview (FIG. 1)

Referring to FIG. 1, a system 100 includes one or more autonomous software agents 102, an enforcement boundary 104 (for example a tool-call gateway for Model Context Protocol (MCP) tools, a process launcher, or a network egress proxy), a governance engine 106, a governance ledger 108, and a program registry 110.

The governance ledger 108 is a BFT replicated state machine that holds the authoritative governance state: agent identity keys bound in grants, grants of capabilities over resources, execution leases, the current governance epoch, the policy version, revocations of agents, principals, grants, leases and capabilities, incident states, and per-agent risk levels and trust values. Its state is summarized by a state root (in one embodiment a Merkle root over its sections), and each committed state is accompanied by a quorum certificate (QC) whose post-state root equals the recomputed root.

The program registry 110 is a second BFT replicated state machine whose state holds the constitution, every proposed program and its status, the map of active programs, a monotonic maximum version per program identifier, an activation log, and a bounded set of digests of already-applied operations (for replay protection). Its state root is computed as a Merkle root over (section name, section digest) pairs.

Replica groups of the registry use a cluster identifier with a distinct prefix (in one embodiment "govfabric:"), and a registry QC is accepted only when both the replica set and the certificate statement carry that prefix. A QC from the governance ledger can therefore never be presented as a registry QC, even if the same replica keys were reused.

When an agent 102 requests an action, the boundary 104 forwards the signed request to the engine 106. The engine accepts a governance context only if both states are certified (Section 6), routes the request to exactly one active program, executes it, applies the floor, and returns a decision with a trace. The boundary performs the effect only on ALLOW, and in one embodiment re-decides against fresh certified state immediately before performing the effect.

### 2. The governance intermediate representation (GOV-IR)

#### 2.1 Program format

A program is a canonical JSON object with exactly the keys: `format` (a version tag, for example "cain.govir/1"), `domain`, `program_id`, `version`, `scope`, `valid_from_epoch`, `valid_until_epoch`, and `code`. Parsing is strict:
- key sets are closed (unknown or missing keys are rejected);
- integers are accepted only as integers (not floats, and booleans are not accepted as integers), within bounded ranges;
- strings, lists, scope size (for example at most 32 entries) and code length (for example at most 64 instructions) are bounded.

The `program_id` must start with the program's own domain followed by "/" and a restricted name, which prevents a program from impersonating another domain's program. The epoch window must be non-empty. Scope entries are pairs (capability, resource); duplicate entries are rejected. Parsing produces a new normalized object (sorted lists, sorted scope) so that two sources that normalize identically share a single identity, the program digest, computed as a domain-separated hash of the canonical serialization (in one embodiment SHA-256 over RFC 8785-style canonical JSON prefixed by a domain-separation tag).

Any parse failure raises an error that callers treat as "no valid program," which results in refusal to activate or in DENY.

#### 2.2 Capabilities and resources

Capabilities are drawn from a closed enumeration, in one embodiment: READ_RESOURCE, WRITE_RESOURCE, EXECUTE_PROCESS, CONNECT_NETWORK, CALL_TOOL, SPAWN_WORKLOAD, MIGRATE_WORKLOAD, DELEGATE, RECOVER and QUARANTINE.

A resource has the syntax `<domain>:<segment>(/<segment>)*`, optionally ending in `/*` to denote a subtree. Segments are restricted to a safe character set, and the segments "." and ".." are rejected. The only wildcard forms are a trailing `/*` and the whole-domain form `<domain>:*`; the latter is syntactically legal but is always flagged by the analyzer.

Two operations define a lattice over resource patterns:
- **covers(p, r)** is true when pattern p covers r: `<d>:*` covers every resource in domain d; `<base>/*` covers `<base>` and every resource beginning with `<base>/` (including a subtree r); a concrete pattern covers only itself.
- **meet(a, b)** returns b if a covers b, a if b covers a, and the empty pattern otherwise.

The meet is used to intersect scopes and to detect overlap.

#### 2.3 Instruction set

Each instruction is an object with an `op` field and a closed set of operands. Check instructions additionally carry `on_fail`, one of DENY, QUARANTINE, REAUTH or ESCALATE (default DENY); no check can produce ALLOW. In one embodiment the checks are:

| Instruction | Passes when |
|---|---|
| IDENTITY_CHECK | the request is signed by an agent key bound in a certified grant of the requesting domain |
| AUTHORITY_CHECK | an unrevoked, unexpired certified grant, whose principal is not revoked and whose agent key verifies the request signature, covers (agent, capability, resource) |
| SCOPE_CHECK | (capability, resource) lies inside the program's declared scope |
| CAPABILITY_CHECK | the capability is in a literal list |
| RESOURCE_CHECK | the resource is covered by one of a literal list of prefixes |
| POLICY_CHECK | one typed comparison (eq, in, le, ge, prefix) on one named request parameter holds; a missing parameter fails |
| RISK_CHECK | the certified risk level of the agent is at most a maximum |
| TRUST_CHECK | the certified trust value of the agent is at least a minimum (trust can only deny, never grant) |
| TIME_CHECK | the decision time lies in [not_before, not_after] |
| EPOCH_CHECK | the request epoch equals the certified epoch, the epoch is inside the program window, and is not before the activation epoch |
| LEASE_CHECK | a certified lease bound to exactly (agent, domain, capability, resource), in an unused state, unexpired, of the current epoch and policy version, and not revoked, is named by the request |
| REVOCATION_CHECK | the agent, capability and lease are not revoked, and the agent is not in a non-executing incident state |

The terminals are EXECUTE (verdict ALLOW, still subject to the floor), DENY (with an optional reason), QUARANTINE, REQUIRE_REAUTH and ESCALATE.

Typed comparison means the request value and the literal must have the same type (for example, an integer is never equal to a string or a boolean). The ordering comparisons `le` and `ge` require integer literals, `in` requires a list, and `prefix` requires a string, all enforced at parse time.

#### 2.4 Example

```json
{"format": "cain.govir/1", "domain": "acme", "program_id": "acme/payments_write", "version": 3,
 "scope": [{"cap": "WRITE_RESOURCE", "resource": "acme:ledger/payments/*"}],
 "valid_from_epoch": 10, "valid_until_epoch": 20,
 "code": [{"op": "IDENTITY_CHECK"}, {"op": "AUTHORITY_CHECK"}, {"op": "SCOPE_CHECK"},
          {"op": "EPOCH_CHECK"}, {"op": "REVOCATION_CHECK"}, {"op": "LEASE_CHECK"},
          {"op": "RISK_CHECK", "max": "MEDIUM", "on_fail": "ESCALATE"},
          {"op": "POLICY_CHECK", "param": "amount_cents", "cmp": "le", "value": 500000},
          {"op": "EXECUTE"}]}
```

### 3. Constitution

A constitution is a canonical object fixed at genesis of the registry. It contains:
- the domain;
- a **ceiling**, a list of (capability, resource) entries bounding everything any program may ever cover;
- an optional list of **forbidden capabilities**;
- a map of **authorities**, each with a public key and a `may_approve` list of (capability, resource) entries;
- a map of **proposers**, each with a public key;
- **approvals_required** (k);
- **max_lifetime_epochs**.

A constitution is valid only if all of the following hold:
- k is at least 2 and at most the number of authorities;
- no identity is both a proposer and an authority;
- every capability is known;
- every resource parses and lies within the constitution's own domain;
- every authority's `may_approve` entry is covered by the ceiling, so no authority can approve above the ceiling.

The constitution digest is recorded in the genesis state.

### 4. Static safety analysis (FIG. 3)

Referring to FIG. 3, given a program P and constitution C, the analyzer performs the following deterministic steps.

**Step 302 (parse).** It parses and normalizes P. A parse failure means the program is invalid and is never activated.

**Step 304 (domain).** If P's domain differs from C's domain, it emits FOREIGN_DOMAIN_PROGRAM (DEFINITELY_UNSAFE).

**Step 306 (terminal structure).** It locates the first terminal instruction.
- If there is none, it emits IMPLICIT_FALLTHROUGH (DEFINITELY_UNSAFE), because the outcome would depend on an implicit default.
- If instructions follow the first terminal, it emits DEAD_CODE_AFTER_TERMINAL (POTENTIALLY_UNSAFE), because a reviewer may wrongly believe they apply.

The reachable code is the prefix ending at the first terminal. The program can execute if that terminal is EXECUTE.

**Step 308 (mandatory checks).** If the program can execute, then for each mandatory check (in one embodiment IDENTITY_CHECK, AUTHORITY_CHECK, SCOPE_CHECK, EPOCH_CHECK and REVOCATION_CHECK) that does not occur in the reachable prefix, it emits MISSING_<check> (DEFINITELY_UNSAFE). If the scope includes any effectful (non-read-only) capability and LEASE_CHECK is absent, it emits MISSING_LEASE_CHECK (DEFINITELY_UNSAFE). If a security check (identity, authority or revocation) has on_fail ESCALATE rather than a denial, it emits SECURITY_CHECK_ONLY_ESCALATES (POTENTIALLY_UNSAFE).

Because the representation has no control flow, "occurs in the reachable prefix" is exactly equivalent to "runs on every path to EXECUTE." The check is therefore exact, not approximate.

**Step 310 (scope versus constitution).** For each scope entry (cap, r):
- if r's domain is not P's domain: CROSS_DOMAIN_SCOPE;
- if r is a whole-domain pattern: UNBOUNDED_RESOURCE;
- if meet(governance-namespace, r) is non-empty, where the governance namespace is `<domain>:governance/*`: GOVERNANCE_SELF_REFERENCE, which prevents recursive authorization over the governance system itself;
- if no ceiling entry with the same capability covers r: SCOPE_EXCEEDS_CONSTITUTION;
- if cap is a forbidden capability: FORBIDDEN_CAPABILITY.

Each of these is DEFINITELY_UNSAFE.

**Step 312 (lifetime).** If valid_until − valid_from + 1 exceeds max_lifetime_epochs, it emits LIFETIME_EXCEEDS_CONSTITUTION (DEFINITELY_UNSAFE). There is therefore no permanent authority.

**Step 314 (satisfiability and conflicts).** Over the reachable checks the analyzer tracks:
- the capability set, intersected with each CAPABILITY_CHECK list;
- the resource set, met with each RESOURCE_CHECK prefix list;
- per parameter, the set of required equal values and the integer lower and upper bounds from POLICY_CHECKs;
- empty `in` lists and empty time windows.

If any of these becomes contradictory, it records that the program can never ALLOW (informational). It also flags vacuous checks (for example RISK_CHECK with maximum CRITICAL, or TRUST_CHECK with minimum 0) and duplicate checks as informational.

**Step 316 (unproven).** Where POLICY_CHECK instructions exist, it records an UNPROVEN finding: whether a comparison expresses the intended business rule is not decided by static analysis.

**Step 318 (classify).** The overall classification is the most severe finding class present, or NO_UNSAFETY_FOUND. The analyzer emits:
- an analyzer version string;
- the classification;
- whether the program can allow;
- the sorted findings, each with the governance invariant it protects and the instruction position;
- a list of established properties and how each is established (for example TERMINATES with a step bound equal to the code length, TRUST_ONLY_DENIES, FAIL_CLOSED_ON_ERROR, ALLOW_IMPLIES_FLOOR, and MANDATORY_CHECKS_PRECEDE_EXECUTE when no mandatory check is missing);
- an analysis digest over all of the above.

The activation blockers are exactly the DEFINITELY_UNSAFE findings.

Keeping DEFINITELY_UNSAFE (certain, activation refused), POTENTIALLY_UNSAFE (human review) and UNPROVEN (not decided) separate prevents an analyzer from presenting an undecided property as proven safe, or a reviewable concern as a certain violation.

### 5. Replicated program registry (FIG. 2 and FIG. 4)

#### 5.1 Operations

Every change to the registry is a signed operation `{domain-separation tag, type, body, signer, signature}`, where the signature (in one embodiment Ed25519; in other embodiments ECDSA, a post-quantum signature such as ML-DSA, or a hybrid of classical and post-quantum signatures) covers the tag, type, body and signer.

The types are PROPOSE, APPROVE, ACTIVATE, ROLLBACK and REVOKE. Each body carries a timestamp `now_ms`.

#### 5.2 Deterministic transition function

The transition function `apply(state, op)` is pure and deterministic. It either returns a new state or rejects. It rejects when:
- the domain-separation tag is wrong;
- the time is earlier than the state's time;
- the operation's digest is already in the replay set;
- the signer is neither a known authority nor a known proposer, or the signature does not verify under that signer's constitutional key;
- the type is unknown;
- any operation other than PROPOSE is signed by a non-authority.

Proposers may only propose; a proposal grants nothing.

**PROPOSE (step 402 of FIG. 4).** The program is parsed; an invalid program is rejected. Its digest must be new, and its version must exceed the highest version previously seen for that program identifier, which prevents rollback by re-proposal. **The analyzer of Section 4 is then executed inside the transition**, and its result is recorded with the program:
- the analysis digest;
- the classification;
- the blockers;
- the proposer;
- an empty approval set;
- the status: REJECTED_UNSAFE if there are blockers, otherwise PROPOSED.

**APPROVE.** Approval is allowed only for a PROPOSED program, only by an authority who is not the proposer (two-person rule), who has not already approved, and whose `may_approve` set covers every entry of the program's scope. When the number of distinct approvers reaches k, the status becomes APPROVED.

**ACTIVATE.** Activation is allowed only for an APPROVED program, by an authority covering its scope, at an activation epoch inside the program's window. No other active program's scope may overlap (overlap means some scope entries share a capability and have a non-empty resource meet), so at most one program can govern any (capability, resource). If a version of the same program is active, the new version must be strictly greater, and the old version becomes SUPERSEDED. The activation is appended to the activation log.

**ROLLBACK.** Rollback re-activates a previously SUPERSEDED version of the same program identifier. It requires coverage of both the current and the target scope, and a valid epoch. The current version becomes ROLLED_BACK.

**REVOKE.** Any non-revoked program can be revoked by a covering authority. REVOKED is terminal: the program is never re-activatable and never a rollback target. If it was active, its route goes dark, so requests receive NO_GOVERNANCE_ROUTE.

On success the state's time, replay set (bounded) and height are updated.

#### 5.3 Quorum commit

Referring to FIG. 4, for a proposed operation at height h with parent root R, each replica 404 independently:
1. checks that h is its next height and R is its current root;
2. checks that it has not locked a different operation at h;
3. applies the transition itself, which includes running the analyzer for a PROPOSE;
4. computes the post-state root;
5. locks h to the operation's digest;
6. signs a vote statement binding (cluster identifier, membership epoch, h, R, operation digest, post-state root).

A replica whose application rejects the operation does not vote.

Votes are grouped by post-state root. A QC is formed from at least 2f + 1 distinct registered replicas' signatures over the same statement. On commit, each replica:
- verifies the QC, the height, the parent root and the operation digest;
- re-applies the operation and compares its own post-state root with the QC's.

If a QC certifies an operation that the replica finds invalid, or a post-state root that differs from its own, the replica halts rather than adopting the certified state (QC_FOR_INVALID_OP or POST_ROOT_DIVERGENCE).

A light-client read queries f + 1 replicas and accepts the highest state whose recomputed root equals a verified QC's post-state root.

Because the analysis is part of the transition, the classification and blockers stored in certified state are those computed by the honest replicas, not those claimed by the proposer. A proposer that attaches a fabricated "safe" analysis gains nothing, because the replicas ignore it and recompute.

In other embodiments the replicated state machine is PBFT with view change, HotStuff, Tendermint, a DAG-based BFT protocol, or another protocol that produces quorum certificates of at least 2f + 1 of N = 3f + 1 replicas, or more generally a quorum whose intersection is guaranteed to contain an honest replica.

### 6. Certified governance context

The engine accepts a context consisting of (ledger state, ledger QC, ledger replica set, registry state, registry QC, registry replica set). It marks the context verified only if all of the following hold:
- the ledger replica set is not a registry cluster;
- the ledger QC verifies, and its post-state root and height equal the recomputed root and height of the supplied ledger state;
- the registry QC verifies as a registry QC, and its post-state root and height equal the recomputed root and height of the supplied registry state.

Any malformed input yields an unverified context. An unverified context makes every decision DENY.

### 7. Deterministic decision procedure (FIG. 5)

Referring to FIG. 5, `decide(context, request, now)` proceeds as follows.

**Step 502.** It computes a request digest. If the context is unverified, it returns DENY (UNCERTIFIED_STATE).

**Step 504.** It records the registry height and root, the ledger height and root, and the epoch. If `now` precedes the certified state's time, it returns DENY.

**Step 506.** It validates the request shape. The request must have exactly the keys `schema`, `domain`, `agent`, `capability`, `resource`, `params`, `epoch`, `lease_id`, `nonce` and `sig`, with typed fields. The resource must be concrete (no wildcard). Any failure is DENY.

**Step 508 (routing).** It selects the active programs of the request's domain whose scope covers (capability, resource):
- none: DENY (NO_GOVERNANCE_ROUTE);
- more than one: DENY (AMBIGUOUS_ROUTE), reported as corruption rather than resolved by a tie-break.

It verifies that the routed entry is ACTIVE and that the stored program's recomputed digest equals the routed digest; otherwise it returns DENY.

**Step 510 (execute).** It executes the instructions in order. Each check returns pass or fail with a reason. On the first failure, the result is the instruction's `on_fail` verdict, with the reason, and execution stops. On a non-EXECUTE terminal, the result is that terminal's verdict. Every step is appended to a trace.

**Step 512 (floor).** On EXECUTE the engine evaluates a non-bypassable floor that does not depend on the program's contents. It re-checks:
- identity, authority, program scope, epoch and revocation;
- for a non-read-only capability, the lease;
- that every scope entry of the governing program is covered by the constitutional ceiling and contains no forbidden capability.

Any floor failure converts the verdict to DENY with a FLOOR_* reason. Only if the floor passes is the verdict ALLOW.

**Step 514.** Any exception at any point yields DENY (ENGINE_ERROR), so an unknown or error state never becomes ALLOW. If execution falls through without a terminal, the result is DENY.

**Step 516.** The decision object includes:
- schema and engine version;
- time;
- request digest;
- program identifier and digest;
- registry height and root;
- ledger height and root;
- epoch;
- verdict and reason;
- the full trace and its digest;
- a decision digest over all of these.

Because the procedure is a pure function of certified inputs, the request and the time, replaying it yields a byte-identical decision.

The floor guarantees that a program can only narrow authority: its checks form a conjunction, no check can produce ALLOW, and the floor re-establishes the certified authority conditions at EXECUTE. Consequently, even a program that was certified by more than f faulty registry replicas, or that escaped the analyzer, cannot cause ALLOW outside certified authority and the constitutional ceiling.

### 8. Governance program proof and independent verification (FIG. 6)

For a decision, a proof object contains:
- the request, the decision and the time;
- the full certified ledger state with its QC and replica set;
- the full certified registry state with its QC and replica set;
- a governance path recording request, domain, constitution digest, program (id, version, digest), authority (the identifiers of the matching grants), and decision (verdict, digest);
- a proof digest over all of these.

Referring to FIG. 6, a verifier holds pinned digests of the two expected replica sets, supplied by the verifier and never taken from the proof. It:
1. checks the schema and proof digest (602);
2. checks that both replica sets match the pinned digests (604);
3. rebuilds and verifies the certified context, including both state roots (606);
4. re-executes `decide` (608);
5. compares the entire replayed decision object, not only its digest, with the proof's decision (610), so that an edited verdict field cannot pass with an original digest;
6. recomputes and compares the governance path (612).

In one embodiment a clean-room verifier performs these steps with no import of the reference implementation. In other embodiments the full states are replaced by Merkle inclusion proofs of the sections used.

### 9. Non-amplifying composition

Two or more programs of the same domain may be composed into a new program. The composite's:
- **scope** is the pairwise lattice meet of the components' scopes (never their union);
- **epoch window** is the intersection of the components' windows;
- **code** is every component's reachable checks in order, with duplicates removed, followed by EXECUTE only if every component ends in EXECUTE, and otherwise the first non-EXECUTE terminal.

Composition refuses any component with a DEFINITELY_UNSAFE finding, so composition cannot launder an over-ceiling component. It also refuses empty intersections.

For every certified state and request, if the composite allows, then every component allows. The composite's authority is therefore at most the authority of each component. The composite is a new program and must itself be proposed, analyzed, approved and certified.

### 10. Additional embodiments

- The mandatory-check set, capability enumeration, finding classes and limits are configurable per constitution or per analyzer version. The analyzer version is recorded in each analysis so that a change of analyzer is itself a governed event.
- The straight-line property may be relaxed to a loop-free directed acyclic instruction graph with a bounded number of paths. The analyzer then requires each mandatory check on every path to an EXECUTE terminal, which remains decidable by path enumeration.
- The engine may be invoked at an MCP tool-call boundary, a process-spawn boundary, a kernel enforcement point, a network proxy, a database proxy, or a payment authorization point.
- The constitution may be amended only by creating a new registry genesis whose constitution is itself approved out of band, so that no in-band operation can change the bounds under which programs are evaluated.
- Quorum certificates may use aggregate or threshold signatures in place of lists of individual signatures.
- A differential tool may replay a corpus of past requests under the active and a proposed program, using the same deterministic `execute` function, to report exactly which decisions the change would alter before approval.

### 11. Reduction to practice

A reference implementation exists in the Python programming language as the package `cain/govfabric` (modules `ir`, `analyzer`, `registry`, `replication`, `engine`, `proof`, `compose`, `diff`, `federation` and `boundary`), built on quorum-certificate primitives in `cain/govruntime`. On 2026-10-06 its test suite of 159 tests passed, including a bounded exhaustive search of analyzer soundness and randomized tests of the composition property.

## FURTHER EMBODIMENTS

In one embodiment, any error raised while evaluating a governance program or a policy advisory is treated as a denial, and an advisory that is not a mapping is rejected as invalid rather than causing an exception, so that an evaluation failure can never widen authority or convert into a permit.

In a further embodiment, the instruction forms that could otherwise lower the assessed risk of an action (for example comment-bearing query text, argument lists, nested or minor-unit amounts, and look-alike tool names) are normalized before the risk stage is evaluated, so that an attacker cannot lower the risk classification by syntactic disguise.

In a further embodiment, an agent credential cannot operate the governance controls that bind it or write the policies under which it is evaluated, and the refusal is a denial rather than a silent no-op.

## CLAIMS

What is claimed is:

1. A computer-implemented method of governing actions of autonomous software agents, comprising:
   (a) receiving a signed operation proposing a governance program expressed in a straight-line instruction representation having no control-flow jumps, the governance program comprising a declared scope and a sequence of check instructions followed by a terminal instruction;
   (b) at each of a plurality of replicas of a Byzantine-fault-tolerant replicated state machine, within a deterministic state transition, executing a static analyzer on the governance program against a constitution recorded at genesis of the replicated state machine, the static analyzer determining at least whether each of a set of mandatory check instructions precedes an execute terminal and whether each entry of the declared scope is covered by a ceiling of the constitution;
   (c) recording the governance program as rejected when the static analyzer determines a structural violation;
   (d) activating the governance program only upon approvals from at least two distinct authorities defined by the constitution, none of which is the proposer of the governance program, and only by operations each committed with a quorum certificate comprising signatures of at least 2f+1 of the replicas, where f is a number of tolerated faulty replicas; and
   (e) authorizing an action requested by an autonomous software agent by deterministically executing the active governance program against quorum-certified governance state.

2. The method of claim 1, wherein each replica votes on a post-state root that the replica computes by itself applying the state transition including the static analyzer, such that an analysis result supplied by a proposer has no effect on the recorded result.

3. The method of claim 1, wherein the static analyzer classifies findings into a definitely-unsafe class, a potentially-unsafe class and an unproven class without merging the classes, and wherein only a definitely-unsafe finding automatically causes the governance program to be recorded as rejected.

4. The method of claim 1, wherein the static analyzer further determines whether any entry of the declared scope intersects a governance namespace of the replicated state machine, and treats such an intersection as a structural violation.

5. The method of claim 1, wherein the static analyzer further determines whether a validity lifetime of the governance program exceeds a maximum lifetime defined by the constitution, and treats an excess as a structural violation.

6. The method of claim 1, wherein step (e) further comprises, upon the governance program reaching an execute terminal, evaluating an authorization floor independent of the contents of the governance program, the floor re-verifying agent identity, certified authority, program scope, governance epoch and revocation status and re-verifying that the declared scope is within the ceiling of the constitution, and converting the execute terminal to a denial when any re-verification fails.

7. The method of claim 6, wherein the evaluation of the floor at every authorization causes a governance program activated by a quorum certificate signed by more than f faulty replicas to be unable to authorize an action outside the ceiling of the constitution.

8. The method of claim 1, wherein each approving authority must have an approval scope, defined by the constitution, that covers every entry of the declared scope.

9. The method of claim 1, further comprising refusing activation of a governance program whose declared scope overlaps the declared scope of another active governance program, such that at most one active governance program governs any capability and resource pair.

10. The method of claim 1, wherein step (e) produces a decision comprising a verdict, an execution trace, and digests binding the decision to the request, to the governance program and to roots of the quorum-certified governance state and the replicated state machine, and wherein the decision is reproducible byte-for-byte by re-executing step (e).

11. The method of claim 10, further comprising verifying the decision by a verifier that holds pinned digests of replica sets, verifies both quorum certificates against the pinned digests, recomputes both state roots, re-executes the governance program, and compares the entire re-executed decision with the decision.

12. The method of claim 1, further comprising composing a plurality of governance programs into a composite governance program whose scope is a lattice meet of the scopes of the plurality of governance programs and whose terminal is an execute terminal only if every one of the plurality of governance programs ends in an execute terminal, and refusing composition when any of the plurality of governance programs has a structural violation.

13. The method of claim 1, wherein any error, malformed input, unverified quorum certificate, missing route or ambiguous route results in a denial.

14. A system comprising a plurality of computing nodes, each comprising a processor and memory storing instructions that, when executed, cause the system to perform the method of any one of claims 1 to 13.

15. A non-transitory computer-readable medium storing instructions that, when executed by one or more processors, cause the one or more processors to perform the method of any one of claims 1 to 13.

## ABSTRACT

Governance programs for autonomous software agents are written in a straight-line intermediate representation without jumps, loops or variables, so that their structural safety is exactly decidable. Every replica of a Byzantine-fault-tolerant replica group runs a deterministic static analyzer inside the replicated state transition. The analyzer checks that mandatory checks precede execution, that scope is within a constitutional ceiling, that the governance namespace is not touched and that lifetime is bounded, and it separates definitely unsafe, potentially unsafe and unproven findings. A program activates only with approvals from at least two constitutional authorities other than the proposer and a quorum certificate of 2f+1 replicas. A constitution fixed at genesis is re-checked at every decision through a non-bypassable authorization floor. Decisions are deterministic, carry a full trace, replay byte-for-byte, and are verifiable from pinned replica-set keys without the implementation.
