# CAIN-42 — Trade-Secret Candidates

Mechanisms whose value **decreases** if disclosed, and which are hard to reconstruct from public
behavior even with the code: the *negative knowledge* (what was tried and refused) and the internal
heuristics. This is where the most defensible non-patent value sits.

| ID | Candidate | Why disclosure reduces value |
|---|---|---|
| TS-01 | Invariant corpus I13–I160 and their refusal semantics | encodes which failures were found and how they are blocked |
| TS-02 | Byzantine/chaos corpora (32 + 105 + TCP matrix) | adversarially-discovered edge cases are expensive to rediscover |
| TS-03 | Settlement construction laws (15 refusal conditions) | the refusals, not the happy path, are the assurance |
| TS-04 | Reconciliation ranking heuristics (evidence/independence/temporal) | tuning resists naive majority designs |
| TS-05 | Authority-conservation/double-entry logic | subtle conservation rules are easy to get wrong |
| TS-06 | Cross-layer proof-agreement protocol | the coupling is the moat; separation is easy to leak |
| TS-07 | Enforcement-promotion gate criteria | operational discipline; hard to copy credibly |
| TS-08 | Negative-knowledge regression methodology | a durable, compounding asset |
| TS-09 | Risk-fusion epistemic segregation rules | prevents silent prediction→fact drift |
| TS-10 | Recovery non-resurrection semantics | avoids a class of auth-lifecycle bugs |

## Why this matters
Reproducing the **source** does not reproduce the **assurance**. A competitor with the code but
without the negative-knowledge corpus cannot claim equivalent security properties. This is the single
strongest, most honest moat CAIN-42 has today.
