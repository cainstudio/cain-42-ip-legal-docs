# NODE_IP_ASSESSMENT_NODE4: CAIN-42 Distributed PBFT Validator Node 4

- **Node Identifier:** `cain-mr2-node-4` (in `cain-mr-02`) / Legacy Primary Host
- **Public IP:** `149.28.193.50` (Vultr Silicon Valley / San Jose Datacenter, `vultr-sjc-1`)
- **Overlay Mesh IPs:** `10.88.0.4:29814` (`cain-mr-02`), WireGuard port 51820
- **Assessment Date:** 2026-10-04
- **Auditor:** CAIN-42 Forensic Valuation Directorate

---

## 1. Hardware & Infrastructure Specification
- **Hardware Type:** Virtual Dedicated Server (Vultr High Frequency Compute)
- **CPU / RAM / Disk:** Hardware specifications not directly readable via SSH due to key restriction (`Permission denied`). Deploy manifests and pricing records indicate standard 2 vCPU / 4 GB RAM tier.
- **Networking:** WireGuard peer connection active with Node 1 (`10.88.0.4`). WireGuard transfer: 517.38 MiB received, 603.31 MiB sent. Handshake verified 65 seconds ago.
- **Operating System:** Ubuntu Linux with Docker daemon.
- **Monthly Infrastructure Cost:** Estimated $24–$48/month (rented VPS).

---

## 2. Running Services & Cluster Topology
Node 4 is designated as Replica 4 for cluster `cain-mr-02`:
- **Designated Container:** `cain-mr2-node-4` on port 29814.
- **Historical Role:** Node 4 was the original DNS target and primary hosting VPS for earlier iterations of CAIN before production workloads were migrated to Node 1 (Atlanta).

### FORENSIC DEFECT DISCOVERY (Live Audit 2026-10-04)
- When probed via direct WireGuard curl from Node 1:
  `curl -v --connect-timeout 2 http://10.88.0.4:29814/health`
  Result: **Connection refused after 62 ms**.
- **Impact Analysis:**
  - The WireGuard tunnel is UP and passing packets.
  - The uvicorn application or Docker container for `cain-mr2-node-4` has stopped or failed to bind to `10.88.0.4:29814`.
  - **Quorum State:** Cluster `cain-mr-02` requires 3 of 4 replicas ($2f + 1 = 3$). Because Nodes 1, 2, and 3 are healthy and responding, the cluster still reaches quorum and can commit decisions.
  - **Degraded Fault Tolerance:** The cluster is operating in a degraded state with $f = 0$ fault tolerance. Any additional failure (e.g., loss of Node 2 or Node 3) will immediately halt consensus.

---

## 3. Cryptographic Material & Keys Architecture
- `cain-mr2-node-4`: Public Key `SqIx0XEixGU8RzpKPmVxA9P6k4udhRFeMx4CPTedc+o=`
- WireGuard Peer Key: `RMEkUicdjaPBUOyEIPkGXJ53tZJ196Gkx4F2Ewh1RyE=`

---

## 4. Software Assets & IP Contribution
- **Software Identity:** Designated to run container image `cain-cluster-node:mr-948b189`.
- **Unique Software:** **0 lines**.
- **Unique Intellectual Property:** **None**.
- **Historical State / Data:** May retain legacy SQLite databases from prior deployments (e.g., historical billing or test logs), but no unique live IP.
- **Role Value:** Geographic footprint in US-West (San Jose).
- **Replacement Cost:**
  - Automated deployment / service restart: **1 engineer-hour** (~$150 – $300).
- **Strategic Importance:** **LOW-MEDIUM (Currently Degraded Quorum Member)**. Needs service remediation to restore full $f = 1$ Byzantine fault tolerance.
