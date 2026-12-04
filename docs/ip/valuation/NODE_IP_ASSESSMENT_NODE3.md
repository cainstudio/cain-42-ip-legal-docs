# NODE_IP_ASSESSMENT_NODE3: CAIN-42 Distributed PBFT Validator Node 3

- **Node Identifier:** `cain-mr-node-4` (in `cain-mr-01`) / `cain-mr2-node-3` (in `cain-mr-02`)
- **Public IP:** `207.246.66.130` (Vultr Miami Datacenter, `vultr-mia-1`)
- **Overlay Mesh IPs:** `10.42.0.3:29804` (`mr-01` node-4), `10.88.0.3:29813` (`mr-02` node-3), WireGuard port 51820
- **Assessment Date:** 2026-10-04
- **Auditor:** CAIN-42 Forensic Valuation Directorate

---

## 1. Hardware & Infrastructure Specification
- **Hardware Type:** Virtual Dedicated Server (Vultr High Frequency Compute)
- **CPU / RAM / Disk:** Hardware specifications not directly readable via SSH due to key restriction (`Permission denied`). Deploy manifests and pricing records indicate standard 2 vCPU / 4 GB RAM or 4 vCPU / 8 GB RAM tier.
- **Networking:** WireGuard peer connection active with Node 1 (`10.42.0.3`, `10.88.0.3`). WireGuard transfer: 867.24 MiB received, 843.15 MiB sent. Handshake verified <2 minutes ago.
- **Operating System:** Ubuntu Linux with Docker daemon.
- **Monthly Infrastructure Cost:** Estimated $24–$48/month (rented VPS).

---

## 2. Running Services & Cluster Topology
Node 3 hosts **2 PBFT validator replicas across 2 distinct clusters**:
1. **Cluster `cain-mr-01`:**
   - Replica 4 (`cain-mr-node-4` on port 29804)
2. **Cluster `cain-mr-02`:**
   - Replica 3 (`cain-mr2-node-3` on port 29813)

Both endpoints were verified healthy via direct overlay HTTP curl:
- `http://10.42.0.3:29804/health` -> HTTP 200 `{"status":"healthy","service":"platform-gateway"}`
- `http://10.88.0.3:29813/health` -> HTTP 200 `{"status":"healthy","service":"platform-gateway"}`

---

## 3. Cryptographic Material & Keys Architecture
Node 3 holds local private keys corresponding to its assigned public keys:
- `cain-mr-node-4`: Public Key `QO/JXphJ858ZBu0wpCXTHcskThjkid68PfsfBjHhaZ0=`
- `cain-mr2-node-3`: Public Key `+x/1i4xlleDAdLt6vNaNfFaGVn8yo/N35Ax0mYAv2F8=`
- WireGuard Peer Key: `2gqAYQZ5tW6u1CTUuBM3jeqlfPhiaep2/o9imUfYVSI=`

---

## 4. Software Assets & IP Contribution
- **Software Identity:** Runs identical container images as Node 1 (`cain-cluster-node:mr-81bdf84` and `mr-948b189`).
- **Unique Software:** **0 lines**. No unique business logic, algorithms, or API endpoints exist on Node 3.
- **Unique Intellectual Property:** **None**.
- **Role Value:** Contributes quorum voting weight (1 vote in `mr-01`, 1 vote in `mr-02`) and US-Southeast geographical diversity.
- **Replacement Cost:**
  - Automated deployment via Ansible / WireGuard scripts: **1–2 engineer-hours** (~$200 – $500).
- **Strategic Importance:** **MEDIUM (Quorum Member)**. Essential for maintaining the 3-of-4 quorum threshold. Fungible asset.
