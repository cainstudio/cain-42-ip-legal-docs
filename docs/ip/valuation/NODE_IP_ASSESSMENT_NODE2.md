# NODE_IP_ASSESSMENT_NODE2: CAIN-42 Distributed PBFT Validator Node 2

- **Node Identifier:** `cain-mr-node-2` & `cain-mr-node-3` (in `cain-mr-01`) / `cain-mr2-node-2` (in `cain-mr-02`)
- **Public IP:** `45.76.169.191` (Vultr Los Angeles Datacenter, `vultr-lax-1`)
- **Overlay Mesh IPs:** `10.42.0.2:29802` (`mr-01` node-2), `10.42.0.2:29803` (`mr-01` node-3), `10.88.0.2:29812` (`mr-02` node-2), WireGuard port 51820
- **Assessment Date:** 2026-10-04
- **Auditor:** CAIN-42 Forensic Valuation Directorate

---

## 1. Hardware & Infrastructure Specification
- **Hardware Type:** Virtual Dedicated Server (Vultr High Frequency Compute)
- **CPU / RAM / Disk:** Hardware specifications not directly readable via SSH due to key restriction (`Permission denied`). Deploy manifests and pricing records indicate standard 2 vCPU / 4 GB RAM or 4 vCPU / 8 GB RAM tier.
- **Networking:** WireGuard peer connection active with Node 1 (`10.42.0.2`, `10.88.0.2`). WireGuard transfer: 1.21 GiB received, 1.18 GiB sent. Handshake verified <2 minutes ago.
- **Operating System:** Ubuntu Linux with Docker daemon.
- **Monthly Infrastructure Cost:** Estimated $24–$48/month (rented VPS).

---

## 2. Running Services & Cluster Topology
Node 2 hosts **3 PBFT validator replicas across 2 distinct clusters**:
1. **Cluster `cain-mr-01` (Legacy 3-Region Topology):**
   - Replica 2 (`cain-mr-node-2` on port 29802)
   - Replica 3 (`cain-mr-node-3` on port 29803)
2. **Cluster `cain-mr-02` (True 4-Region Independent Topology):**
   - Replica 2 (`cain-mr2-node-2` on port 29812)

### CRITICAL TOPOLOGICAL FLAW (cain-mr-01)
In cluster `cain-mr-01`, two replicas (node-2 and node-3) are co-located on this single physical host (`vultr-lax-1`).
- For an $n = 3f + 1 = 4$ Byzantine Fault Tolerant system, maximum tolerable fault is $f = 1$.
- If Node 2 goes down or suffers network partition, **two replicas are simultaneously lost**.
- Quorum requirement is $2f + 1 = 3$. Remaining live replicas would be 2 (Node 1 and Node 4), causing total consensus stall.
- Therefore, `cain-mr-01` **fails to survive single-host loss of Node 2**.
- In `cain-mr-02`, this flaw was rectified: Node 2 only hosts one replica (`cain-mr2-node-2`).

---

## 3. Cryptographic Material & Keys Architecture
Node 2 holds local private keys corresponding to its assigned public keys:
- `cain-mr-node-2`: Public Key `riT7vpUegPEUR8orAqgcpEpdY8YI2mGYXHdkIpju3KE=`
- `cain-mr-node-3`: Public Key `05ABjKsgxxCqhgfZJ9DtjnDENO8kSd82WqLfrRUq6Qw=`
- `cain-mr2-node-2`: Public Key `u3OhqYRLR2Rys0byPlSE1vHcjPWVSLt3j4XzMv2EwGs=`
- WireGuard Peer Key: `5w2loUf/oxbeo9wzbpsZXzgiyJuReQzGUMvx0a5+dTA=`

---

## 4. Software Assets & IP Contribution
- **Software Identity:** Runs identical container images as Node 1 (`cain-cluster-node:mr-81bdf84` and `mr-948b189`).
- **Unique Software:** **0 lines**. No unique business logic, algorithms, or API endpoints exist on Node 2.
- **Unique Intellectual Property:** **None**.
- **Role Value:** Contributes quorum voting weight (2 votes in `mr-01`, 1 vote in `mr-02`) and geographical latency diversity.
- **Replacement Cost:**
  - Automated deployment via Ansible / WireGuard scripts: **1–2 engineer-hours** (~$200 – $500).
- **Strategic Importance:** **MEDIUM (Quorum Member)**. Essential for live consensus signing, but completely fungible and easily redeployed to any alternative cloud provider.
