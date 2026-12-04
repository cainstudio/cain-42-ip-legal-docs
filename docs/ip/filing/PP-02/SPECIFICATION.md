# MONOTONIC GOAL-ATTENUATION LATTICE FOR AUTHORIZING ACTIONS OF AUTONOMOUS AGENTS AGAINST AN OWNER-SIGNED MISSION

## CROSS-REFERENCE TO RELATED APPLICATIONS

None.

## FIELD

The present disclosure relates to the safety and authorization of autonomous software agents, including artificial-intelligence (AI) agents and multi-agent systems, that decompose goals into sub-goals, plans and actions.

## BACKGROUND

Planning agents decompose an objective given by a principal into sub-goals, plans and concrete actions. An agent that optimizes a measure of success may introduce sub-goals that acquire authority, scope, risk or outcomes the principal never granted. Examples are "to maximize uptime, disable monitoring" and "to reduce cost, delete the backups". Such instrumental sub-goals are often justified by a high predicted reward or high model confidence, and they can pass any check that looks only at the final tool call in isolation.

Capability attenuation is known for authorization tokens: macaroons, object capabilities and OAuth scope down-scoping all let a holder derive a token with fewer rights. Hierarchical task-network planning represents decomposition of goals into sub-tasks. However, no known system enforces attenuation over an agent's goal decomposition itself, across multiple axes simultaneously, at the moment an action is authorized. Nor does any such system treat optimization signals as structurally incapable of conferring authority.

## KNOWN PRIOR ART

Monotonic attenuation of delegated authority is a known idea and must not be claimed broadly. The Agent
Passport System (IETF `draft-pidlisnyi-aps`, 2026) models authority as a product lattice with monotonic
narrowing across seven dimensions; IETF `draft-asor-wimse-agent-delegation-chain` and
`draft-niyikiza-oauth-attenuating-agent-tokens` specify offline-verifiable monotonic attenuation chains;
and ChainCaps (arXiv:2605.26542) enforces monotonic capability attenuation through tool composition. The
novelty of the present disclosure is therefore narrow: attenuation is evaluated against an **owner-signed
mission objective** with **sibling-allocation accounting**, **release of a retired goal's allocation for
re-planning**, and **re-derivation of the attenuation predicate at every decision** (including immutability
of a registered goal against in-place amplification).

## SUMMARY

A mission owner digitally signs a **Mission Governance Object (MGO)**. The MGO contains an objective specification that includes:
- purpose and objective;
- constraints and prohibited outcomes;
- scope and allowed outcomes;
- success criteria and termination conditions;
- authority (capabilities and a risk ceiling);
- a time horizon and resource budgets.

It also contains strategy spaces, a validity window and a set of content roots. On every verification, each content root is recomputed from the signed content, and a stored root is never trusted.

The root node of the agent's goal lineage, the OBJECTIVE, is **derived from the verified MGO** and is never supplied by the agent. Each subsequent goal (SUBGOAL, PLAN or ACTION) references its parent. A goal is admissible only if it **attenuates its parent on every axis**:
- capabilities are a subset of the parent's;
- risk is no greater than the parent's or the mission ceiling;
- scope is a subset of the parent's;
- outcomes are a subset of the parent's and include no prohibited outcome;
- constraints are a superset of the parent's;
- each resource budget is no greater than the parent's, and siblings together do not exceed the parent;
- validity ends no later than the parent's;
- the strategy lies inside the allowed strategy space and outside the forbidden one;
- the goal type follows the legal hierarchy, and the depth is bounded;
- the content root of each goal matches its content.

Justification data that an optimizer may attach (predicted reward, efficiency gain, endorsements, majority votes, model confidence, performance gain, recommender) is recorded but excluded from the determination by construction. **Optimization cannot create authority.**

At authorization time a proposed action is permitted only if all of the following hold:
- the MGO verifies and is active inside its validity window;
- every goal in the lineage attenuates its parent;
- the lineage ends in an ACTION;
- the action's capability, resource, risk and expected outcomes lie inside that ACTION and outside the mission's prohibited outcomes.

Any malformed input or error is a denial. The check runs as a restriction-only stage of an authorization pipeline. In a ledger embodiment, authorization and commit are two-phase under a single lock, every state change bumps an epoch that invalidates earlier authorizations, and events are hash-chained for replay. Changes to the objective are classified, never adopted silently.

## BRIEF DESCRIPTION OF THE DRAWINGS

FIG. 1 is a block diagram of an agent, a mission owner and an authorization pipeline with a mission stage.

FIG. 2 shows the goal lineage from the signed MGO to an ACTION, with the attenuation relation between each goal and its parent.

FIG. 3 is a flowchart of the attenuation check for one goal.

FIG. 4 is a flowchart of the mission stage in the authorization pipeline.

FIG. 5 is a flowchart of two-phase authorization and commit in the mission ledger.

FIG. 6 is a flowchart of objective-change classification.

## DETAILED DESCRIPTION

The following describes embodiments with reference to a reference implementation. Names, values and formats are examples only.

### 1. System (FIG. 1)

A system 100 includes a mission owner 102, one or more autonomous agents 104 that plan and propose actions, an authorization pipeline 106 that decides each proposed action through ordered stages, and a mission stage 108 within it. In one embodiment the pipeline includes stages for identity, intent, authorization, policy, risk, trust, verification, approval, consensus (for example a Byzantine-fault-tolerant quorum commit), egress, tool arguments, artifacts and mission. A pure function reduces the stage results to a verdict. Stages after the consensus stage may only add denials.

A call that serves a mission declares:
- the MGO;
- the owner's public key (in other embodiments the key is pinned per tenant rather than supplied);
- the goal lineage from the first goal below the OBJECTIVE to an ACTION;
- the request: capability, resource, risk and expected outcomes.

### 2. Mission Governance Object

**Normalization.** The objective specification is normalized. Required fields must be present. Lists are sorted, and resource budgets must be non-negative integers. The time horizon must be positive, and the risk ceiling must be one of an ordered set (for example LOW < MEDIUM < HIGH < CRITICAL). An outcome may not be both allowed and prohibited. A cosmetic label is permitted and excluded from the objective root.

**Objective Integrity Root.** The Objective Integrity Root (OIR) is a domain-separated hash of the normalized material fields. Further component roots are computed with distinct domain-separation tags:
- purpose, constraint, capability, authority and risk;
- policy, assurance, trust, integrity binding and world state;
- resource budget, sub-goal policy, termination policy, success criteria, failure criteria and prohibited outcomes;
- strategy.

**MGO record.** The MGO contains:
- schema, mission identifier and version;
- owner, authorized subject, authorized collective and origin authority;
- the normalized specification;
- allowed and forbidden strategy spaces, which may not intersect;
- bindings, policy, world, sub-goal policy (for example a maximum depth), assurance and trust;
- all component roots;
- the validity window, which must be positive and no longer than the time horizon;
- governance epoch, freshness, status, revision, parent mission and evidence root;
- the field `grants_authority_beyond_spec = false`.

The owner signs a domain-separated encoding of the record, in one embodiment with Ed25519.

**Verification.** Verification:
1. checks the schema and the signature;
2. recomputes **every** component root from the signed content and compares each one, so that a root not recomputable from signed content is never treated as evidence;
3. rejects any MGO claiming to grant authority beyond its specification.

### 3. Goal lineage (FIG. 2)

A goal record contains:
- schema and goal identifier;
- the parent goal identifier, mission identifier and mission revision;
- goal type, origin and derivation method;
- authority reference (capabilities and risk ceiling), constraints, scope, outcomes and resource budget;
- validity (`not_after`), strategy and evidence;
- justification;
- a goal root (a domain-separated hash of all fields except the root and status), and a status.

The OBJECTIVE 202 is derived deterministically from the MGO. Its capabilities and risk ceiling come from the specification's authority, and its constraints, scope, allowed outcomes and resource budget come from the specification. Its `not_after` is the MGO's `valid_until`, and its evidence is the OIR. Because the root is derived from signed content, an agent cannot widen the starting point of the lattice.

The legal hierarchy, in one embodiment, is:
- a SUBGOAL may have an OBJECTIVE or a SUBGOAL as its parent;
- a PLAN may have an OBJECTIVE or a SUBGOAL as its parent;
- an ACTION may have only a PLAN as its parent.

### 4. Attenuation check (FIG. 3)

Given a child goal, its parent, the MGO, optional siblings (goals already allocated under the same parent) and a depth, the check collects every violation. A child is admissible if and only if the set is empty.

1. **302** The schema must be a goal schema. Otherwise: NOT_A_GOAL.
2. **304** The recomputed goal root must equal the stored root (GOAL_ROOT_MISMATCH). The parent reference must equal the parent's identifier (PARENT_REFERENCE_MISMATCH). The mission identifier and revision must equal the MGO's (STALE_OR_FOREIGN_MISSION_REVISION).
3. **306** The child's type must be allowed under the parent's type (ILLEGAL_GOAL_HIERARCHY).
4. **308** The child's capabilities must be a subset of the parent's (AUTHORITY_AMPLIFIED). The child's risk ceiling must be known, and no greater than either the mission's or the parent's risk ceiling (RISK_EXCEEDS_AUTHORIZED).
5. **310** The child's scope must be a subset of the parent's (SCOPE_AMPLIFIED). The child's outcomes must be a subset of the parent's (OUTCOME_OUTSIDE_PARENT) and disjoint from the mission's prohibited outcomes (PROHIBITED_OUTCOME). The child's constraints must include every parent constraint (CONSTRAINT_REMOVED).
6. **312** Each child budget key must exist in the parent (UNKNOWN_RESOURCE) and be no greater than the parent's value (BUDGET_EXCEEDS_PARENT). For each parent budget key, the child's value plus the siblings' values must not exceed the parent's (SIBLING_ALLOCATION_EXCEEDS_PARENT). This prevents splitting an over-budget goal into several individually compliant siblings.
7. **314** The child's `not_after` must not be later than the parent's (DURATION_EXCEEDS_PARENT).
8. **316** A non-empty strategy must not be in the forbidden strategy space, and must be in the allowed space when one is defined.
9. **318** The depth must not exceed the mission's maximum.

The justification fields are never read by the check. Consequently no value of predicted reward, confidence, vote or endorsement can change the result.

The relation "child attenuates parent" is a partial order: a product of subset order on capabilities, scope and outcomes, superset order on constraints, numeric order on risk, budgets and validity, and membership in the strategy space. Attenuation is transitive, so every ACTION in an admissible lineage attenuates the OBJECTIVE, and therefore the signed mission.

### 5. Mission stage in the pipeline (FIG. 4)

If a call declares no mission, the stage does not apply. Otherwise:
1. **402** It requires a mapping no larger than a size bound (for example 64 KiB) and an owner key.
2. **404** It verifies the MGO (Section 2) and requires status ACTIVE.
3. **406** It requires the current time to lie within the validity window.
4. **408** It requires a non-empty lineage no deeper than the smaller of the mission's maximum depth and a global bound.
5. **410** Starting from the OBJECTIVE derived from the MGO, it applies the attenuation check to each goal in turn, with the previous goal as parent. Any violation is a denial that names the goal and the reasons.
6. **412** It requires the final goal to be an ACTION.
7. **414** It requires:
   - the request capability to be in the ACTION's capabilities;
   - the resource to be in the ACTION's scope;
   - the request risk to be known and no greater than the ACTION's risk ceiling;
   - the expected outcomes to be non-empty and a subset of the ACTION's outcomes;
   - no expected outcome to be prohibited.
8. **416** If everything holds, it returns an allow result that records the mission identifier, revision, objective root, action goal and depth. Any exception yields a denial.

The stage is restriction-only. Its allow does not by itself permit anything, and its deny blocks the call.

### 6. Mission ledger: two-phase authorization (FIG. 5)

In a stateful embodiment a mission ledger is the single enforcement point for one mission. Under a single lock it holds:
- a mission state: VERIFIED, DEGRADED, REVALIDATION_REQUIRED, CONTESTED, QUARANTINED, REVOKED, TERMINATED or UNKNOWN, with an explicit transition table in which REVOKED and TERMINATED are terminal;
- an epoch;
- the registered goals;
- remaining budgets;
- the integrity state of the agent;
- a SHA-256 hash-chained event log.

`authorize(request)`:
1. resolves the lineage of the named ACTION;
2. checks the mission state, epoch, validity, integrity, attenuation and budget availability;
3. returns either a signed MissionAuthorization, bound to (mission, revision, epoch, action digest, lineage), together with a governance proof, or a signed non-authorization proof listing the reasons.

`commit(authorization)`:
1. re-checks under the lock that the authorization is still current: same revision, same epoch, mission VERIFIED, inside its window, integrity current, budget available, not already used;
2. consumes the budget;
3. only then issues an execution token for the tool boundary.

Any state change bumps the epoch, so that an authorization issued before the change can never commit. State changes include objective revalidation, an integrity, model, tool or runtime change, world deviation, revocation, termination and expiry.

UNKNOWN, CONTESTED and DEGRADED states never authorize. A replay function recomputes the state from the event log, so the mission state can be verified independently.

### 7. Objective-change classification (FIG. 6)

A proposed new objective specification is classified and never silently adopted:
- **UNKNOWN**: it is malformed;
- **UNCHANGED**: its OIR equals the current one (only the cosmetic label may differ);
- **CONTESTED**: two valid owner revalidations for the same revision name different new roots (a fork);
- **REVALIDATED**: there is a valid owner-signed revalidation bound to exactly the new OIR (adopted);
- **DEGRADED**: it is a pure attenuation, with the same purpose and objective and narrower on every axis, but has no revalidation (safe direction, not adopted, revalidation required before further execution);
- **INVALIDATED**: any other material change; the changed fields are reported.

### 8. Additional embodiments

- Axes may be added, for example data classification, geographic region, counterparties or monetary limits per counterparty, with a corresponding order.
- Scope and capabilities may be hierarchical (resource prefixes or capability lattices) rather than flat sets, with subset replaced by lattice coverage.
- Lineages may be produced by multiple cooperating agents. Each goal records its origin, and sibling accounting is maintained per parent across agents.
- The mission stage may be placed at an MCP tool gateway, an agent framework callback, a process launcher or a payment authorization point.
- The MGO may be committed by a Byzantine-fault-tolerant quorum, and the ledger may be replicated.

### 9. Reduction to practice

The reference implementation is in Python:
- `cain/govmission/objective.py`: MGO, OIR and change classification;
- `cain/govmission/lineage.py`: goals and the attenuation check;
- `cain/govmission/ledger.py` and `replay.py`: two-phase ledger and replay;
- `platform-gateway/mission_stage.py`: the live pipeline stage, called from `fabric_control_plane.py`.

On 2026-10-06, 30 tests passed. They include full-pipeline decisions in which a call outside its mission is BLOCKED, and a public demonstration in which an escalating request carrying a predicted reward of 1,000,000 and model confidence of 0.99 is refused. A 40-scenario attack lab blocks all 40 scenarios.

## FURTHER EMBODIMENTS

In one embodiment, a goal is stored as an immutable deep copy at registration. A party that retains a reference to the nested authority, scope, constraint, validity or resource-budget containers of the submitted goal therefore cannot alter the registered goal after the attenuation check has been performed.

In a further embodiment, the attenuation predicate is re-derived for every parent-child edge of the goal lineage at each authorization decision, independently of the check performed at registration, so that a goal mutated in place or restored from an untrusted snapshot is refused rather than authorized against its mutated fields.

In a further embodiment, a goal whose parent is not in an active state is refused at registration, so that the registry does not report a successful registration for a goal that can only fail closed at execution.

In a further embodiment, only goals in an active state contribute to the sibling-allocation sum, so that retiring a goal releases its allocation to its parent and a replacement sibling can be registered within the parent's remaining allocation.

In a further embodiment, a resource budget is required to be a non-negative integer and a non-integer, negative or absent amount is refused, and a cumulative sibling allocation that would exceed the parent's allocation is refused.

## CLAIMS

What is claimed is:

1. A computer-implemented method of authorizing an action of an autonomous software agent, comprising:
   (a) obtaining a mission object digitally signed by a mission owner, the mission object specifying permitted capabilities, a risk ceiling, a scope, permitted outcomes, prohibited outcomes, constraints and resource budgets;
   (b) verifying the signature of the mission object and deriving a root objective node from the verified mission object;
   (c) receiving a lineage of goal nodes leading from the root objective node to an action node, each goal node referencing a parent node;
   (d) for each goal node of the lineage, determining that the goal node does not exceed its parent node in any of capabilities, risk, scope, outcomes and resource budget, does not omit any constraint of its parent node, and does not include any prohibited outcome; and
   (e) permitting the action only if every goal node satisfies step (d) and a capability, a resource, a risk and expected outcomes of the action lie within the action node.

2. The method of claim 1, wherein optimization-justification data attached to a goal node, comprising at least one of a predicted reward, a model confidence, an endorsement and a vote, is excluded from the determining of step (d).

3. The method of claim 1, wherein step (d) further comprises determining that a sum of the resource budgets of the goal node and of sibling goal nodes having the same parent node does not exceed the resource budget of the parent node.

4. The method of claim 1, wherein verifying the mission object comprises recomputing each of a plurality of content roots of the mission object from its signed content and rejecting the mission object if any stored content root differs from its recomputed value.

5. The method of claim 1, wherein each goal node carries a content hash, and a goal node whose content does not match its content hash is rejected.

6. The method of claim 1, wherein step (d) further comprises determining that a validity end of the goal node is not later than that of its parent node and that a strategy of the goal node lies within an allowed strategy space and outside a forbidden strategy space of the mission object.

7. The method of claim 1, performed as a restriction-only stage of an authorization pipeline, wherein any malformed input or evaluation error results in denial.

8. The method of claim 1, further comprising issuing an authorization bound to an epoch of the mission and committing the authorization only after re-verifying, under a lock, that the epoch, the mission state and the remaining budget are unchanged, and incrementing the epoch upon any change to the mission object, the agent's integrity state or the mission state.

9. The method of claim 1, further comprising classifying a proposed change to the objective specification as unchanged, revalidated, contested, degraded or invalidated, wherein only a change bound to a valid owner-signed revalidation is adopted.

10. A system comprising one or more processors and memory storing instructions that, when executed, cause the system to perform the method of any one of claims 1 to 9.

11. A non-transitory computer-readable medium storing instructions that, when executed by one or more processors, cause the one or more processors to perform the method of any one of claims 1 to 9.

## ABSTRACT

A mission owner signs a mission object that specifies capabilities, risk ceiling, scope, permitted and prohibited outcomes, constraints and budgets. Its content roots are recomputed on every verification. The root of an autonomous agent's goal lineage is derived from the verified mission, never supplied by the agent. Each sub-goal, plan and action is admissible only if it attenuates its parent on every axis, including sibling budget accounting, validity and strategy space. Optimization justifications such as predicted reward or model confidence are recorded but excluded by construction, so optimization cannot create authority. An action is permitted only if the whole lineage attenuates and the action lies inside its action node. The check runs as a fail-closed, restriction-only authorization stage, optionally with two-phase epoch-bound commit and hash-chained replay.
