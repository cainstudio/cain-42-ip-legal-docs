# CAIN-42 — Reproduction Cost

**Engineering estimates, not quotes.** Method: bottom-up (team × time × loaded rate + infra + research),
cross-checked against measured size (436,857 LOC; 7,160 files; 90 e2x files; 372 bundles).

## Team model (base)
| Role | FTE |
|---|---|
| Distributed-systems engineers | 2.0 |
| Security engineers | 1.5 |
| Cryptography engineer | 0.5 |
| AI/agent-infra engineers | 2.0 |
| DevOps/SRE | 1.0 |
| Frontend/client | 0.5 |
| QA / adversarial testing | 1.0 |
| Tech lead / architect | 0.5 |
| **Total** | **9.0 FTE** |

Loaded cost ≈ $250,000 / engineer-year (US senior, fully loaded).
Base duration ≈ 18 months. Personnel ≈ 9 × 1.5 × 250k = **$3.38M**.
Infra/cloud/test ≈ $0.6M; security research/adversarial ≈ $0.4M; docs/deploy/enterprise ≈ $0.4M.
**Base ≈ $4.8M.**

## Replacement engineering cost
| | Low | Base | High |
|---|---|---|---|
| Team-shape | 6 FTE × 12mo | 9 FTE × 18mo | 12 FTE × 30mo + specialists |
| Personnel | $1.8M | $3.4M | $9.0M |
| Infra + research + deploy | $0.7M | $1.4M | $3.0M |
| **Total** | **$2.5M** | **$4.8M** | **$12.0M** |

## Clean-room recreation (public behavior only, no source)
Harder: the negative knowledge and cross-layer agreement are not visible from behavior alone.
Estimate ≈ 1.3–1.8× replacement → **$3.5M / $7.0M / $25.0M**.

## 20 hardest mechanisms to reproduce (ranked)
1. Refuse-only settlement construction (15 laws). 2. Cross-layer proof agreement. 3. Distributed
authority double-entry. 4. Epistemic-safe reconciliation (quorum ≠ truth). 5. Cross-node causal
lineage with deterministic hash. 6. Authority conservation across a distributed settlement. 7. Live
E8↔E22 shadow divergence engine. 8. Deterministic + differential replay. 9. Single-use state-bound
permits. 10. Post-execution deviation/consequence governance. 11. Attenuate-only authority
reassessment. 12. Governance policy lifecycle with history-preserving rollback. 13. Same-host→multi-host
Byzantine transport harness. 14. Clean-room zero-import verifiers. 15. Composition authority envelope.
16. Machine-validated composition graph. 17. Risk fusion epistemic segregation. 18. Recovery without
authority resurrection. 19. Enforcement promotion gate + canary. 20. Negative-knowledge regression
architecture.

## Caveat
Replacement cost measures *recreation effort*, not market value. Do not equate it with valuation.
