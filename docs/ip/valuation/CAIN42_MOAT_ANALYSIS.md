# CAIN-42 Moat Analysis (2026-10-04)

Scores run 0–100. A score is how hard it would be for a funded competitor to match CAIN *today*. It is not a rating of the idea.

## Moat map
| Moat | Score | Evidence |
|---|---|---|
| Technology | 30 | standard primitives, well composed; 4–8 months to reproduce |
| Algorithm | 15 | no new mathematics (see the mathematical analysis) |
| Security | 30 | many real defects found and fixed; no third-party test; fail-opens keep turning up in audits |
| Cryptography | 25 | correct Ed25519, Merkle and sigma proofs; no audit; no HSM |
| Distributed systems | 40 | a working multi-region PBFT with a fault history; one provider; ~4/s |
| Verification | 45 | offline verifiers with no CAIN imports; pinned publisher key; conformance tool. The strongest moat |
| Evidence | 40 | hourly proofs, attested bundles; diluted by self-graded documents |
| Failure corpus | 25 | real but unstructured |
| Integration | 20 | the 4 products are bound by contracts; the other 16 are not; no customer integrations |
| Enterprise | 10 | no SOC 2, HA or customers |
| Developer | 10 | SDK not on PyPI; no adoption figures |
| Conformance | 20 | a tool exists; nobody else uses it |
| Standards | 10 | follows RFCs (6962/9162/8785); takes no part in drafting standards |
| Data | 5 | no customer data; n=116 injection set |
| Switching cost | 5 | no customers to switch |
| Network effect | 0 | none |
| Operational | 20 | runs multi-region on a budget; one production host |

## Indices
### CAIN Independent Reproduction Difficulty Index (0–100)
| Scope | Score | Why |
|---|---|---|
| One product | 15 | 180–750 lines of standard techniques |
| Frontier-20 | 25 | mostly small heuristics |
| Frontier-20 + cluster | 40 | getting PBFT right is the hard part |
| Complete ecosystem | 45 | breadth plus integration |
| + evidence history | 48 | history cannot be backdated, but its value is in trust, not in function |
| + failure corpus | 50 | knowing which bugs to avoid |
| + enterprise integrations | n/a | there are none |

### CAIN Technology Maturity Index: **38 / 100**
| Strength | Weakness |
|---|---|
| live, verifiable core | 1 production host |
| real cluster | throughput ~4/s |
| billing works | fail-opens found in each audit |
| tests: 9.3k test functions | unrouted libraries; duplicated code |

Technical potential is separate and higher, about 60. It is kept out of the maturity score on purpose.

### CAIN Commercial Readiness Index: **22 / 100**
| Area | Score |
|---|---|
| product | 45 |
| customers | 2 |
| deployment | 30 |
| reliability | 30 |
| security | 35 |
| support | 10 |
| billing | 50 |
| documentation | 45 |
| integrations | 25 |
| pricing | 30 (pages exist; JSON pricing lists undeployed services) |
| evidence | 55 |
| market validation | 3 |

The total is weighted toward customers and market validation (×2 each), which keeps it low.

## Value-scoring framework (16 dimensions)
Weights: commercial usefulness, enterprise usefulness, maturity and reproduction difficulty count ×2; novelty, mathematical depth and AI sophistication count ×0.5; everything else ×1. These weights stop "sophisticated but unused" from scoring high.

| Asset | Weighted score |
|---|---|
| Gateway pipeline | 52 |
| RIG | 48 |
| SCITT + verifiers | 47 |
| Contract fabric | 44 |
| PBFT cluster | 43 |
| Conformance tool | 40 |
| MemVault | 33 |
| OpenShell | 35 |
| zkAgent | 25 |
| The other 15 Frontier modules | 12–20 |
