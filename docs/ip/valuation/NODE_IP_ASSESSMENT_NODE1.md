# NODE_IP_ASSESSMENT_NODE1: CAIN-42 Production Master & Validator Node 1

- **Node Identifier:** `cain-mr-node-1` (in `cain-mr-01`) / `cain-mr2-node-1` (in `cain-mr-02`) / `cain-production-host-1`
- **Public IP:** `45.76.60.231` (Vultr Atlanta Datacenter, `vultr-atl-1`)
- **Overlay Mesh IPs:** `10.42.0.1:29801` (`cain-mr-01`), `10.88.0.1:29811` (`cain-mr-02`), WireGuard port 51820
- **Assessment Date:** 2026-10-04
- **Auditor:** CAIN-42 Forensic Valuation Directorate

---

## 1. Hardware & Infrastructure Specification
- **Hardware Type:** Virtual Dedicated Server (Vultr High Frequency Compute)
- **CPU:** 4 vCPUs (Intel Xeon / AMD EPYC virtual cores)
- **RAM:** 7.4 GB physical RAM (5.87 GB used, 201 MB free, 1.67 GB buff/cache)
- **Swap:** 7.9 GB virtual swap (7.89 GB used — 99.9% saturation, indicating extreme memory pressure)
- **Storage:** 150 GB NVMe block storage (`/dev/vda2`: 98 GB used, 46 GB available, 68% disk utilization)
- **Networking:** 1 Gbps public uplink, dual WireGuard mesh overlay (`wg-crypt-cain42` on `10.42.0.0/24` and `10.88.0.0/24`)
- **Operating System:** Ubuntu 26.04.1 LTS (Resolute Raccoon), Linux kernel 6.8.0-something x86_64
- **Monthly Infrastructure Cost:** ~$48–$60/month (rented VPS, zero salvage/resale value)

---

## 2. Running Services & Workload Inventory
Node 1 is the operational nerve center of the entire CAIN-42 public presence. It runs:
1. **Traefik 2.x/3.x Edge Reverse Proxy:** Port 80/443 handling ingress for:
   - `cainstudio.online`
   - `mcpgate.online` (+ 20 subdomains)
   - `clawx.click` (apex & www)
2. **Platform Gateway Services (Dual Host Services):**
   - `cain-platform-gateway.service`: Primary FastAPI monolith runtime on port 8088 / 8000
   - `cain-platform-gateway-green.service`: Zero-downtime blue/green deployment stage
3. **Core Platform Auxiliary Services:**
   - `cain-billing.service`: Stripe checkout, billing entitlement, subscription verification
   - `cain-accounts.service`: User registration, session tokens, JWT issuing
   - `cain-sentinel-guardian.service`: Moat #7 autonomous trust loop sentinel
   - `cain-adversarial-worker.service`: Moat #6 continuous fuzzer
4. **Docker Container Fleet (111 active containers):**
   - `cain-mr-node-1`: PBFT validator replica 1 for cluster `cain-mr-01` (`cain-cluster-node:mr-81bdf84`)
   - `cain-mr2-node-1`: PBFT validator replica 1 for cluster `cain-mr-02` (`cain-cluster-node:mr-948b189`)
   - `cain-sbx-node-[1..4]`: 4 local sandbox PBFT validator containers (ports 28441–28444)
   - `cain-node`: Legacy AGI node on port 8420 / 7946
   - 104 catalog service containers (`cain-cat-*`): Microservices covering Decision Intelligence, Trust State Engine, Human-in-the-Loop, Blizzard Governance, PostgreSQL 16 Alpine, TEE Verifier, ZK Proof Vault, Weight Alchemist, Visual IDE, Vericoding Gate, Trajectory Gate, etc.

---

## 3. Cryptographic Material & Keys Architecture
Node 1 houses the master private keys and signing roots for the entire platform:
- **Cluster Node Ed25519 Keys:**
  - `cain-mr-node-1`: Public key `vxjpwp7HlNHusE21m1bcLDy8CwNbErxp9FtJCrctbdE=`
  - `cain-mr2-node-1`: Public key `8P4PCtI04O2rvGpeOufwkU1RJnPdjMjth+L/UcerxI4=`
- **Publisher Attestation Master Key:**
  - `/root/.cain-publisher/publisher_ed25519.pem` (pinned public key `pub_k1_pinned...` used to sign Evolution bundles and offline verifier manifests)
- **SCITT Notary Private Key:**
  - Root signing key for the append-only transparency log and RFC 9162 receipts
- **WireGuard Overlay Private Key:**
  - Peer public key `MFFrapYbUOquvVjWGpJrBic1EnJw+jDYw31QgBPfuUM=`
- **Stripe & Account Secrets:**
  - Production live API keys and webhook secrets stored in environment files

---

## 4. Databases & Persistent State
- **Tenant Registry & API Keys:** Local SQLite databases (`/app/data/tenants.db`, `keys.db`)
- **Decision & Evidence Database:** Local SQLite WAL logs of recorded decision trajectories
- **SCITT Transparency Log:** Local binary append-only leaf log (`cain_scitt_clearinghouse.py`)
- **RIG Agent Identity Registry:** Ephemeral and durable token store (`cain_rig_identity.py`)
- **PBFT State Machine WAL:** Commit journals and sequence logs for Node 1
- **Blizzard Governance PostgreSQL:** Containerized Postgres 16 Alpine with relational governance tables

---

## 5. Software Assets, Unique vs Duplicated Code
- **Repository Root:** Node 1 hosts the canonical git repository (`/root/cain-studio-platform`), all branches, working trees, uncommitted changes, and scratch files.
- **Unique Software Analysis:**
  - *Does Node 1 run unique proprietary software?* **No.**
  - The software running on Node 1 is compiled directly from the shared codebase.
  - The validator container images (`cain-cluster-node:mr-81bdf84` and `mr-948b189`) are bit-for-bit identical across all nodes.
  - The unique content on Node 1 is **state, configuration, and keys**, not unique executable logic.
- **Duplicated Code:** Contains both `platform-gateway/` and the experimental `cain/substrate/` trees, plus historical snapshot scripts.

---

## 6. Performance Characteristics & Measured Metrics
- **Recorded Decision Latency (PBFT round-trip):** p50 ≈ 2.3 seconds, p95 ≈ 4.1 seconds (measured across multi-region quorum).
- **Fast-Path Decision Latency (Unrecorded):** p50 = 19–42 ms, p99 = 64 ms.
- **SCITT Append Throughput:** O(n) recompute scaling; measured at 21.8 ms at 3,020 entries.
- **Resource Bottleneck:** Memory exhaustion. Swap is 99.9% full due to 111 containers and developer LLM coding sessions competing on 7.4 GB RAM.

---

## 7. Valuation & Replacement Cost
- **Physical Asset Value:** **$0** (Rented infrastructure).
- **Infrastructure Setup & Configuration Replacement Cost:**
  - 2–4 senior DevSecOps / SRE engineer-weeks to reproduce Traefik configs, systemd services, WireGuard mesh, container catalog, and DB restores.
  - Dollar cost: **$9,000 – $18,000**.
- **Software Engineering Reproduction Cost (Hosted Core):**
  - Gateway decision pipeline, tenancy, billing, accounts, tool rules: 1.5–2.5 engineer-years (~$300,000 – $550,000).
- **Strategic Importance:** **CRITICAL (Operational Single Point of Failure)**. If Node 1 is destroyed without a backup restore, all public websites, live billing, and signing roots go offline.
