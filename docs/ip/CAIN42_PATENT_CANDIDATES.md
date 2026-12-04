# CAIN-42 — Patent Candidates

**Not legal advice.** Actual patentability requires professional counsel and a prior-art search.
Prior art in this space is strong (BFT/PBFT, Merkle/RFC 6962, capability tokens, two-phase commit,
state-root binding, shadow deployment). Candidates below are **compositions**, not isolated primitives.

| ID | Mechanism | Problem → Solution | Differentiation | Strength rec. |
|---|---|---|---|---|
| PAT-01 | Refuse-only governance settlement | one node claiming success ≠ global settlement → a settlement object whose *construction* is refused unless authority/epistemics/lineage/evidence/quorum hold | construction-time enforcement of 15 governance laws as a single object | INVESTIGATE |
| PAT-02 | State-bound execution authorization with staleness abort | authorization outliving its state → binding + prepare/commit staleness re-check | authorization invalid the moment state changes | INVESTIGATE |
| PAT-03 | Distributed authority double-entry accounting | authority appearing from nowhere → debit/credit conservation proof across nodes | conservation proof per settlement | INVESTIGATE |
| PAT-04 | Epistemically safe reconciliation | majority ≡ truth → evidence/independence ranking; ties escalate; non-observed never settles observed | quorum can never manufacture truth | INVESTIGATE |
| PAT-05 | Cross-node causal governance lineage | untraceable distributed actions → 14-kind ordered lineage with deterministic hash + gap detection | impossibility/temporal/identity/authority checks | INVESTIGATE |
| PAT-06 | Live shadow divergence promotion engine | unsafe enforcement migration → observe real path, classify E8↔new divergence, refuse promotion until gates pass | non-blocking promotion gate | INVESTIGATE |
| PAT-07 | Composition authority envelope | product chaining escalating authority → `authority(composition) ⊆ envelope` | composition-time conservation | INVESTIGATE |
| PAT-08 | Attenuate-only authority reassessment | adaptive systems self-authorizing → reassessment can only narrow | structurally cannot grant | WEAK–INVESTIGATE |
| PAT-09 | Deterministic replay envelope separating logical/cryptographic/external determinism | replay divergence → classify and record nondeterminism | honest replay taxonomy | WEAK |
| PAT-10 | Recovery without authority resurrection | recovery restoring revoked authority → checkpoint ∩ current, revocation monotone | monotone revocation | WEAK–INVESTIGATE |

## Honest assessment
- No candidate is claimed patentable. Several restate known patterns in a new composition.
- A prior-art search is required before any filing; the public evidence bundles are a **disclosure**.
- Trade-secret protection may be stronger than patents for the negative-knowledge corpora
  (see `CAIN42_TRADE_SECRET_CANDIDATES.md`).
