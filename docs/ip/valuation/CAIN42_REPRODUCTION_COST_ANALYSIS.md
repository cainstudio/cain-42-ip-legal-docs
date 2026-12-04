# CAIN-42 Reproduction Cost Analysis (2026-10-04)

## Inputs
- **Labour:** $200k–$250k per engineer-year fully loaded ($4.0k–$4.8k per week). Specialists (cryptography, distributed systems) run 1.2–1.5×.
- **AI-assisted productivity factor:** 0.4–0.6× of traditional effort. The repo itself is the evidence: 745 commits and ~0.95M unique lines in 22 visible days, 89% co-authored by Claude. A competitor has the same tools.
- **What is counted:** functional scope as it works today, not line counts. Duplicated, unreachable and unrouted code adds no reproduction cost, because a competitor would not rebuild it.

## Component effort (traditional engineer-years, at current maturity)
| Component | Eng-yr | Notes |
|---|---|---|
| Gateway decision pipeline, tenancy, agent keys, tool rules, approvals, console | 1.5–2.5 | `fabric_control_plane.py`, `main.py`, `tool_rules.py` |
| PBFT engine plus multi-region deployment and fault harness | 1.0–2.0 | specialist |
| Evidence fabric: SCITT, publisher attestation, offline verifiers, bundle builder | 0.5–1.0 | |
| RIG, MemVault, OpenShell (SCITT counted above) | 0.4–0.8 | |
| The other 16 Frontier modules | 0.2–0.4 | |
| Contract fabric, governance compiler, z3 lattice gate | 0.4–0.8 | Evolutions 1–12 |
| SDK, CLI, conformance tool | 0.3–0.5 | |
| 3 sites, docs, API and recipe pages, billing integration | 0.3–0.6 | |
| **Total** | **4.6–8.6** | ≈ $0.95M–$2.0M traditional |
| **With the AI-assisted factor** | **1.8–5.2** | **≈ $0.35M–$1.1M, base $0.65M** |

## Models 1–3
| Model | Range | Base | Confidence |
|---|---|---|---|
| 1. Replacement (an equivalent product, built fresh, not a copy) | $0.35M–$1.1M | $0.65M | M |
| 2. Reproduction (the same architecture, including what was learned from failures) | $0.45M–$1.3M | $0.8M | M (+15–25% for knowledge of the failure corpus) |
| 3. Rebuild to enterprise grade (HA, SOC 2, pentest, throughput, SSO in use, support, DR) | +$2.0M–$3.4M, so $2.5M–$4.5M total | $3.3M | L |

## Teams A–E (calendar time to a functional equivalent)

Effort scales sub-linearly with team size because of coordination overhead.

| Scope | A (5) | B (10) | C (25) | D (50) | E (100) |
|---|---|---|---|---|---|
| One Frontier product (e.g. RIG) | 1–2 wk | 1 wk | 1 wk | 1 wk | 1 wk |
| Frontier-20 individually | 2–3 mo | 1–2 mo | 1 mo | 1 mo | 1 mo |
| Frontier-20 integrated (contract fabric) | 3–4 mo | 2 mo | 1–2 mo | 1–2 mo | 1–2 mo |
| PBFT cluster | 2–4 mo | 2–3 mo | 2 mo | 2 mo | 2 mo (bound by specialists) |
| Evidence fabric | 1–2 mo | 1 mo | 1 mo | 1 mo | 1 mo |
| Enterprise platform (to enterprise grade) | 15–20 mo | 10–14 mo | 8–10 mo | 7–9 mo | 6–9 mo (SOC 2 has a minimum calendar time) |
| Complete ecosystem at today's maturity | 5–8 mo | 3–5 mo | 2–4 mo | 2–4 mo | 2–4 mo |

Specialists needed:
- 1–2 distributed-systems engineers
- 1 applied cryptographer
- 1 security engineer
- 1 SRE
- 2–3 backend/agent-infrastructure engineers
- 1 frontend engineer
- 1 QA/compliance engineer (enterprise phase)

Teams D and E are not faster for the core, because the cluster and the cryptography are bottlenecked on specialists.

## Integration moat: incremental cost to reproduce
| Scope | Cost |
|---|---|
| 1 product | $5k–$30k |
| 5 products (the 4 focus products + zkAgent) | $60k–$130k |
| 10 products | $80k–$160k |
| All 20 | $130k–$230k |
| All 20 + cluster | $280k–$580k |
| + evidence + enterprise platform (current) | $0.35M–$1.1M |
| + failure knowledge and operating maturity | $0.45M–$1.3M |

Costs rise with scope sub-linearly, because the 16 non-focus products are cheap. The cluster and the gateway pipeline carry most of the cost.

## Measured benchmark used here
SCITT append, isolated scratch DB, `nice`, Node 1, 2026-10-04:

| Log size | Append time |
|---|---|
| 120 | 1.89 ms |
| 1,020 | 10.61 ms |
| 3,020 | 21.77 ms |

- **Theoretical:** append is O(n) time and O(n) memory, because `_leaves()` re-reads all leaves and `mth()` recomputes the root.
- **Measured:** the growth is consistent with linear.
- **Cost:** fixing it with an incremental frontier (O(log n)) takes about 1 engineer-week.

Other measured figures are from earlier audits and were not re-measured today, to avoid putting load on production:
- recorded decisions ~4/s (consensus-bound)
- unrecorded decisions 34–56/s
- p50 latency 19–64 ms unrecorded, ~0.8–2.3 s recorded
