# Prior-art search (2026-10-07) — honest result

> Internal search, not a professional patentability or freedom-to-operate opinion. It exists to keep the
> PP-01..PP-04 claims *narrow enough to survive* and to test the register's "prior art" discount. It
> **does not raise** the valuation; it constrains it.

## Result in one line

The strongest CAIN inventions are **more crowded than the register assumed**. The broad claims are
anticipated by recent, directly on-point work. Only narrow, mission/execution-specific combinations
remain plausibly defensible. This **supports** the existing −53% prior-art discount rather than reducing it.

## What the search found, per invention

### IP-005 — monotonic goal/authority attenuation lattice (register's "strongest candidate")
Directly anticipated as a *general* mechanism:
- **IETF `draft-pidlisnyi-aps` (Agent Passport System, Mar 2026)** — authority modeled as a **product
  lattice** with **monotonic narrowing** across seven dimensions (scope, spend, depth, time, reputation,
  values, reversibility), cascade revocation, and a signed intent/evaluation/receipt chain.
- **IETF `draft-asor-wimse-agent-delegation-chain` (Sep 2026)** and **`draft-niyikiza-oauth-attenuating-agent-tokens`**
  — offline-verifiable monotonic attenuation with parent-hash binding and child expiry ≤ parent.
- **ChainCaps, arXiv:2605.26542 (ICML 2026)** — monotonic capability attenuation through tool composition.

**Consequence:** a broad "goal attenuation lattice / authority cannot be amplified" claim is very likely
anticipated. What remains *not* clearly anticipated is the CAIN-specific combination: attenuation is
checked against an **owner-signed mission objective** (MGO), with **sibling-allocation accounting**,
**retired-goal release for re-planning**, and **re-derivation of the predicate at every decision**. The
provisional (PP-02) should be narrowed to exactly that.

### IP-006 — cumulative sliding-window ("salami") defense
Directly anticipated as a mechanism class:
- **CSA, "Salami Slicing: Cumulative Trust Exploitation in LLMs" (Apr 2026)** and **arXiv:2604.11309** —
  cumulative multi-turn accumulation, with **Cumulative Query Auditing (CQA)** as the defense.
- **Salami Attack / collusive memory poisoning (2026)** — the same class in the agent/memory setting.

**Consequence:** a generic "cumulative window detects sub-threshold salami" claim is anticipated. What
remains specific to CAIN is that the window aggregates **per-tool-call resource/economic budgets under a
quorum-committed decision** (not prompt text), is **keyed on (tenant, principal) so it cannot be reset
by a caller-chosen trajectory id**, and is **charged atomically under the commit lock**. PP-04 should
claim that, not the generic idea.

### IP-001 — quorum-committed authorization snapshot
Crowded category, narrow mechanism:
- **"Verifiable Agentic Infrastructure: Proof-Derived Authorization" (arXiv:2605.15228)**,
  **SAGA-BFT (arXiv:2605.12364)**, and **"Temporary Authority, Permanent Effects: Commit-Time
  Authorization" (arXiv:2607.10487)** cover BFT-governed / commit-time authorization for agents.

**Consequence:** the *category* is not novel. The specific "commit the authority state ahead of time,
decide locally against the snapshot, defer only non-permits, never let a deferred order back a permit"
combination remains a narrow engineering claim. PP-01 already reads narrowly; keep it that way.

## What this means for value (honest)

- This search **does not increase** the IP value. If anything it confirms the register's prior-art
  discount and argues for **narrowing** the four provisionals before filing.
- The $1M ceiling is unchanged and still requires filing + a paying customer; filing overbroad claims
  would waste the fee and risk rejection.
- Action taken: the prior-art references above are recorded here and should be cited in the PP
  BACKGROUND sections (duty of candor) before filing. The claims should emphasize the narrow
  combinations in bold above.

## Reproduce
Queries run 2026-10-07: "agent goal attenuation lattice parent authority", "Byzantine fault tolerant
quorum-committed authorization snapshot AI agent", "cumulative sliding window salami attack defense
agent budget". Sources: IETF datatracker/archive, arXiv, CSA Labs.
