# CAIN-42 Cluster & Infrastructure Value (2026-10-04)

## Topology (from the deploy records)
| Cluster | Replicas | Hosts | Regions | Survives the loss of any one host? |
|---|---|---|---|---|
| cain-mr-01 | 4 (n=4, f=1) | atl, lax (×2), mia | 3 | **no**: losing lax removes 2 replicas |
| cain-mr-02 | 4 (n=4, f=1) | atl, lax, mia, sjc | 4 | yes |

- **Transport:** a WireGuard overlay (10.42.0.0/24 and 10.88.0.0/24).
- **Identity:** each node has an Ed25519 key (published in the records).
- **Provider:** Vultr only. A provider-level failure or account suspension takes out every replica.

## Properties (from memory notes and evidence bundles; not re-tested today)
| Property | Status |
|---|---|
| Consistency | PBFT total order |
| Durability | WAL with replay; a WAL-replay bug was fixed (a075ca6) |
| Recovery | sequence-gap and view-change fixes (ea86e41, 7bb3c50) |
| Membership | static |
| Partitions | minority stalls, which is correct for PBFT |
| Fault testing | 49/49 fault bundle on mr-01 |
| Soak | a 72-hour soak failed at 24 h (publicly labelled); a later multi-region soak ran; a 24-hour soak was killed by a reboot on 2026-10-02 |
| Throughput | **~4 recorded decisions/s** at c1; consensus is ~94% of latency (Server-Timing, 2026-10-02) |
| Data plane | a quorum-committed authorisation snapshot exists but is off in production |

## Three separate values (no double counting)
| Value | Estimate | Basis |
|---|---|---|
| Physical assets | **≈ $0** | rented VPSs; monthly rent roughly $100–250 total, **UNKNOWN exactly**; nothing to resell |
| Software and infrastructure engineering | **$150k–$350k** replacement | the engine, the deployment tooling (WireGuard, systemd, images), the fault harness and the publisher, at 2026 AI-assisted rates. Part of the ecosystem total |
| Cluster strategic value | low-medium | gives "quorum-certified decisions", a real point of difference. But no buyer has asked for BFT yet; most rivals use a single signer |

## Two reproduction views
- **Software reproduction** (an n=4 PBFT with signed QCs on Vultr, fault-tested): 2–3 distributed-systems engineers for 2–4 months, **$150k–$350k**.
- **Production-grade reproduction:**
  - multi-provider
  - batch anchoring at ≥100 decisions/s
  - dynamic membership and HSM-backed keys
  - an independent Jepsen-style test

  This needs 3–4 engineers for 6–9 months, **$0.5M–$0.9M**. CAIN has not done this work either, so it is a cost for both CAIN and a competitor, not an asset CAIN holds.

## Verdict
The cluster is **genuine distributed-systems engineering**, not ordinary infrastructure. It is still a prototype: correlated failure domains, low throughput, and no outside test. Its value is in the software, not in the servers.
