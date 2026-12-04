# CAIN-42 Node-by-Node IP Assessment (2026-10-04)

This document provides the comparative forensic IP and infrastructure assessment across all physical nodes in the CAIN-42 distributed cluster.

Dedicated individual node reports:
- [Node 1 Assessment (Atlanta Primary Master)](NODE_IP_ASSESSMENT_NODE1.md)
- [Node 2 Assessment (Los Angeles Validator)](NODE_IP_ASSESSMENT_NODE2.md)
- [Node 3 Assessment (Miami Validator)](NODE_IP_ASSESSMENT_NODE3.md)
- [Node 4 Assessment (San Jose Validator)](NODE_IP_ASSESSMENT_NODE4.md)

---

## 1. Node Inventory & Telemetry Baseline

| Attribute | Node 1 (Atlanta) | Node 2 (Los Angeles) | Node 3 (Miami) | Node 4 (San Jose) |
|---|---|---|---|---|
| **Public IP** | `45.76.60.231` | `45.76.169.191` | `207.246.66.130` | `149.28.193.50` |
| **Provider / Region** | Vultr / `atl` | Vultr / `lax` | Vultr / `mia` | Vultr / `sjc` |
| **Hardware** | 4 vCPU, 7.4 GB RAM, 150 GB NVMe | 2–4 vCPU, 4–8 GB RAM (est.) | 2–4 vCPU, 4–8 GB RAM (est.) | 2–4 vCPU, 4–8 GB RAM (est.) |
| **WireGuard Overlay** | `10.42.0.1`, `10.88.0.1` | `10.42.0.2`, `10.88.0.2` | `10.42.0.3`, `10.88.0.3` | `10.88.0.4` |
| **WireGuard Transfer** | Hub (all peers) | 1.21 GiB rx / 1.18 GiB tx | 867 MiB rx / 843 MiB tx | 517 MiB rx / 603 MiB tx |
| **Live Overlay Health** | **UP** (29801, 29811 HTTP 200) | **UP** (29802, 29803, 29812 HTTP 200) | **UP** (29804, 29813 HTTP 200) | **PORT REFUSED** (29814 down) |
| **Cluster Roles** | mr-01 node-1, mr-02 node-1, 111 containers | mr-01 node-2 & node-3, mr-02 node-2 | mr-01 node-4, mr-02 node-3 | mr-02 node-4 (legacy primary) |
| **Production Workload** | All 3 public websites, billing, DBs | Validator only | Validator only | Validator only |
| **Unique Code/Software** | 0 lines (shared repo) | 0 lines (identical image) | 0 lines (identical image) | 0 lines (identical image) |
| **Unique State & Keys** | Master tenant DB, publisher key, SCITT key | Replicated WAL, local node key | Replicated WAL, local node key | Replicated WAL, local node key |

---

## 2. Comparative Analysis: NODE 1 vs NODE 2 vs NODE 3 vs NODE 4

### A. Software Assets & Logic
- **Verdict: IDENTICAL.**
- All 4 nodes run identical Docker image layers (`cain-cluster-node:mr-81bdf84` for `mr-01` and `mr-948b189` for `mr-02`).
- The consensus engine (`cain_pbft_engine_33.py`), transaction validation logic, state machine handlers, and cryptographic verification suites are 100% shared across all nodes.
- No node possesses custom proprietary algorithms absent from the others.

### B. Cryptographic Material & Authority
- **Node 1** possesses an asymmetric concentration of authority:
  - Publisher attestation private key (`publisher_ed25519.pem`)
  - SCITT notary signing key
  - HMAC key ring
  - Stripe secret keys
- **Nodes 2, 3, and 4** hold only ephemeral node validator keys used for PBFT PREPARE and COMMIT voting rounds.

### C. Resilience & Single Point of Failure (SPOF)
- **Node 1 is a Total Single Point of Failure:** While consensus is distributed across Nodes 1–4, HTTP ingress, Traefik routing, SQLite databases, and API gateways are 100% centralized on Node 1. If Node 1 fails, the entire CAIN platform becomes unreachable to external clients.
- **Node 2 Topological Vulnerability:** In cluster `mr-01`, two replicas (node-2 and node-3) are co-located on Node 2 (`vultr-lax-1`). Losing Node 2 knocks out 50% of the replicas in `mr-01`, exceeding $f=1$ and permanently stalling consensus. (Cluster `mr-02` fixed this by spreading 1 replica per node).
- **Node 4 Degraded Status:** In live probing on 2026-10-04, Node 4 (`149.28.193.50:29814`) refused connections over the WireGuard mesh. Cluster `mr-02` currently operates in a degraded $f=0$ state (3 of 4 replicas up).

---

## 3. Node Value Table

| Node | Unique Software | Unique IP | Infrastructure Type | Cluster Role | Reproduction / Setup Cost | Strategic Value | Valuation Confidence |
|---|---|---|---|---|---|---|---|
| **Node 1 (atl)** | None (Repo root) | Operational State & Master Keys | Rented VPS ($50–$60/mo) | Edge Master, Ingress, 2 Replicas | $15k–$25k (Config & DB restoration) | **CRITICAL** (Central Hub) | **HIGH** |
| **Node 2 (lax)** | None | None | Rented VPS ($24–$48/mo) | 3 Replicas (2 in mr-01, 1 in mr-02) | $200–$500 (Automated redeploy) | **MEDIUM** (Quorum weight) | **HIGH** |
| **Node 3 (mia)** | None | None | Rented VPS ($24–$48/mo) | 2 Replicas (1 in mr-01, 1 in mr-02) | $200–$500 (Automated redeploy) | **MEDIUM** (Quorum member) | **HIGH** |
| **Node 4 (sjc)** | None | None | Rented VPS ($24–$48/mo) | 1 Replica (mr-02 node-4) | $200–$500 (Automated redeploy) | **LOW-MEDIUM** (Degraded) | **HIGH** |

---

## 4. Final Answer to Core Question: «Is Node 1 Actually the Most Valuable Node?»

**FORENSIC VERDICT: PROVED AS AN OPERATIONAL ASSET; DISPROVED AS AN INTELLECTUAL PROPERTY ASSET.**

1. **Intellectual Property Parity:** Node 1 contains **no unique IP** that does not exist in git or on developer machines. The code executing on Node 1 is open to clean-room extraction from the repo.
2. **Operational Value:** Node 1 holds ~95% of the cluster's *current operational replacement cost* because recreating its monolithic runtime environment (Traefik SSL certificates, 111 microservice configurations, active SQLite databases, Stripe webhooks, and private key material) requires weeks of systems engineering if unbacked.
3. **Enterprise Diligence Impact:** Rather than being an asset that increases company valuation, Node 1's disproportionate operational concentration is a **valuation discount factor**. An acquirer or investor would identify Node 1 as an unacceptable operational risk (host saturation, lack of active-active failover, swap exhaustion) requiring immediate capital expenditure to re-architect.
