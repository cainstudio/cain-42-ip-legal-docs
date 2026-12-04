# CAIN-42 Architecture & Operations Handbook (CONFIDENTIAL — FIRME AI)

**Purpose:** a competent engineer who has never met the founder can understand, run, and recover CAIN-42 from this document and the repository. This removes the "only one person knows how it works" discount that investors and acquirers apply.

**State described:** 2026-10-05, git HEAD `6651f736` plus the E38 mission-stage change.

---

## 1. What CAIN-42 does

An AI agent proposes an action, such as a tool call or an API request. CAIN-42 decides whether that action is authorized. MCPGate lets through only the exact approved call. Every decision leaves signed evidence that anyone can verify offline.

```
AGENT → POST /fabric/decide (or @cain.guard / cain.mcp_proxy in the agent process)
      → TrustFabricControlPlane.decide()   platform-gateway/fabric_control_plane.py
          identity → intent → authorization → policy (OPA) → risk → trust → verification
          → approval → CONSENSUS (PBFT quorum, or quorum-committed snapshot fast path)
          → egress → toolargs → artifacts → MISSION (E38, only if the call declares one)
          → derive_outcome()  (pure; an enforcing stage that cannot answer = BLOCKED)
      → signed decision record (Ed25519) + evidence
      → MCPGate executes ONLY on ALLOW
```

**Fail-closed rule:** UNKNOWN or ERROR never become ALLOW (`derive_outcome`). Stages that run after consensus (egress, toolargs, artifacts, mission) can only add denials.

## 2. Components and where they live

| Component | Code | Runs as |
|---|---|---|
| Gateway (all 3 sites' APIs) | `platform-gateway/main.py` (FastAPI) | `cain-platform-gateway.service` :8088 (blue) and `-green` :8098 |
| Decision pipeline | `platform-gateway/fabric_control_plane.py` | in the gateway |
| Fast path (authorization snapshots) | `governance_runtime.py`, `cain_mr_client.py` | in the gateway, `CAIN_AUTH_SNAPSHOT=1` |
| E38 mission stage | `platform-gateway/mission_stage.py` → `cain/govmission/` | in the gateway |
| E37/E38 public lab | `platform-gateway/cain_e37_e38_lab_public.py` | `/api/v1/hosted-lab/e37`, `/e38` |
| PBFT engine | `platform-gateway/cain_pbft_engine_33.py` (mirror: `cain/substrate/`) | Docker replicas on 4 Vultr hosts |
| Live clusters | `deploy/multi-region/*_deploy_record.json` | `cain-mr-01` (mr-node-1..4), `cain-mr-02` (mr2-node-1..4), WireGuard `wg-quick@cain42` |
| Sandbox twin cluster (public lab) | `platform-gateway/cain_lab_public.py` | `cain-sbx-node-1..4`, 127.0.0.1:28441-28444 |
| Policy engine | OPA | `cain-opa`, 127.0.0.1:8181 |
| Billing / accounts | `cain-billing.service`, `cain-accounts.service` | Stripe-backed |
| Sentinel / adversarial worker | `cain-sentinel-guardian.service`, `cain-adversarial-worker.service` | |
| clawx.click static site | `clawx-site/` | `clawx-site.service` :8480 (runtime APIs proxied to :8088) |
| Ingress / TLS | Traefik (`/etc/traefik/dynamic/*.yaml`) | Let's Encrypt |
| SDK | `sdk/python` (`cainstudio`), `sdk/typescript`, `sdk/npm` | hosted wheel |

**Data:** live SQLite stores are in `/app/data/` (gateway.db and others). **Tests must never point at it:** set `GATEWAY_DB_PATH` to a temporary directory before importing gateway modules.

## 3. Everyday operations

| Task | Command |
|---|---|
| Deploy gateway code (zero downtime) | `bash scripts/deploy_rolling.sh` (green up → blue restart → green restart → health on 3 domains) |
| Rebuild homepages and `/now.html` | `python3 scripts/cain42_site/build_pages.py`. **Caution:** it overwrites hand edits to the 3 homepages. Diff before publishing. |
| Re-issue public claims | `scripts/cain42_bft/reissue_claims.sh` (daily 03:20 cron). Liveness claims read each cluster's `latest.json`. |
| Cluster proof (every 30 min) | `scripts/cain42_bft/hourly_proof.py` → `clawx-site/evidence/hourly-proof*/` |
| Engine upgrade on live clusters | `safe_rolling_upgrade.sh`: committed-write proof before and after, mr-01 canary first, automatic rollback |
| Soak | `cain-mr-soak.service` → `scripts/cain42_bft/multi_region_soak.py --hours 72 ... --name <NEW NAME>`. **Always use a new name.** Reusing a name overwrites the previous run's checkpoints. |
| Code-secret guard | `python3 scripts/check_public_ip_exposure.py` (must print `clean`) |
| Backups | `scripts/cain42_bft/cain_mr_backup.py`, restore drills `cain_mr_restore_drill.py` |

## 4. Recovery playbook

1. **A cluster shows NOT_OPERATIONAL in `hourly-proof*/latest.json`.**
   - Check every replica's view and commit index. They are in the proof itself.
   - If replicas are split across views, restart the stragglers one at a time.
   - Engine `6047ff1d` and later fix the restart-into-unprovable-view livelock.
   - Liveness claims downgrade automatically within 2 hours.
2. **The gateway is unhealthy.** Run `deploy_rolling.sh`. It restarts blue and green in turn. If one color fails, Traefik keeps serving the other.
3. **Something is undecidable** (OPA down, cluster unreachable). By design, decisions BLOCK or hold, never allow. Restore the dependency, then the next decision succeeds.
4. **A key is suspected leaked.** Rotate it, publish the new public key in `/.well-known/cain-keys.json`, and re-issue claims. Old evidence stays verifiable against the old public key.

## 5. Known limits (state them honestly)

- Single operator, single cloud provider (Vultr). No TPM, SEV or TDX hardware attestation.
- No third-party audit or certification. The clean-room verifiers are same-project.
- Both 72-hour soak claims are FAILED. The run that is going now cannot pass, because it started during the 10-03 to 10-05 outage.
- The fast path has 3 of its release gates BLOCKED. Fault injection (partition, restart, packet loss) has not been run against the fast path itself.
- `cain/substrate` duplicates gateway modules. Edit both, or remove the mirror.
- `tests/test_cain42_e30c_bftip.py` has 3 failures from moved artifacts.

## 6. Key design decisions (why it is built this way)

- **Why BFT for authorization:** one compromised server cannot forge or rewrite a permit. A permit needs 2f+1 = 3 of 4 Ed25519 signatures.
- **Why the snapshot fast path:** one PBFT round per call costs about 0.65–2.3 s. A permit checked against a quorum-committed snapshot costs about 0.8 ms, and it is still quorum-backed.
- **Why restriction-only late stages:** they run after the consensus commitment is fixed. They can only deny, so they never invalidate the quorum-signed record.
- **Why missions are optional and caller-declared:** a self-declared mission can only narrow what a call may do, never widen it. "Optimization cannot create authority."
