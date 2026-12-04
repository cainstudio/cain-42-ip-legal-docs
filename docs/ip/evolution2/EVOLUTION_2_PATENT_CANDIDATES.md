# Evolution 2 — patent candidate notes

**Requires qualified patent counsel and a prior-art search.** None of these notes is a legal opinion. Novelty risk is
HIGH for all of them, because the field is active (AP2 mandates, IETF OAuth transaction tokens and attenuating-token
drafts, Mandato arXiv 2608.14074, Biscuit/Macaroons, SPIFFE, OPA).

## C1. Execution binding re-derived at the commit point
- **Technical problem:** an authorization decision and the execution it permits are separated in time. State
  (authority, policy, revocation, environment, model) can change in between, which is a TOCTOU gap.
- **Existing approaches:** short-TTL tokens; transaction tokens that carry context; re-checking policy at the
  resource.
- **CAIN mechanism:** a 16-field digest (contract, identity, authority snapshot, capability, live policy, risk, action,
  resource, path, environment, model/runtime, tenant, epoch, nonce, expiry, revocation state) is signed into both the
  decision receipt and a single-use commit token. The commit boundary recomputes the digest from live state and spends
  the token only when the two match, atomically with the spend. The receipt records which fields changed.
- **Novelty hypothesis:** the combination of signed decision receipt, single-use commit token and live re-derivation
  of every binding field at commit, plus the per-field drift record.
- **Possible prior art:** transaction tokens (IETF draft-ietf-oauth-transaction-tokens), TOCTOU-safe capability
  systems, database optimistic concurrency.
- **What must be verified:** whether any agent-authorization system re-derives all of these fields at commit.
- **Trade-secret alternative:** weak. The mechanism is visible from the published receipts.

## C2. Use-index certificates without total order
- **Problem:** enforcing "at most k uses" across replicas without running a consensus protocol on every use.
- **Mechanism:** honest replicas sign at most one nonce per (contract fingerprint, use index). Because q-of-N quorums
  intersect, at most k certified uses exist when there are no more than f Byzantine replicas. Coordinators that collide
  move to the next index only when f+1 replicas prove the index is taken.
- **Prior art (strong):** Byzantine quorum systems (Malkhi–Reiter 1998), consensus-free counters and registers, and
  CRDT bounded counters. The likely-novel part, if any, is the binding to agent proof-of-possession and to the
  per-use request hash. **Not deployed.**

## C3. Direction-aware consent carry-forward for governed-action contracts
- **Problem:** deciding when a changed contract can keep the subject's earlier consent.
- **Mechanism:** a path-level diff with direction tags. Consent carries forward only for annotation-only changes. Any
  expanding tag requires fresh consent, and an unknown shape counts as SECURITY_CRITICAL.
- **Prior art:** OAuth incremental authorization, policy-diff tools (Zelkova-style analysis). Novelty risk is high.

## C4. Known-then / known-now forensic replay of agent decisions
- **Mechanism:** each decision stores a replay record whose every input has a signed counterpart. The replay
  recomputes the decision and reports both the recorded world (known_then) and the live world (known_now), without
  rewriting either.
- **Prior art:** bitemporal databases, event sourcing, deterministic replay. Probably better kept as product know-how
  than patented.
