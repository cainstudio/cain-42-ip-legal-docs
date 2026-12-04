# CAIN IP Evolution Roadmap: Evolutions 2–42

**Status log**
- **Evolution 2: DONE and LIVE (2026-10-04).** Contract routes, SDK module (unreleased), E8-bound execution, key chain
  with rotation (roadmap #5 folded in), in-process quorum (roadmap #6, not deployed), graph and time machine
  (roadmap #17 in part). Report: docs/ip/evolution2/EVOLUTION_2_REPORT.md.
- **Evolution 3 (owner's prompt, 2026-10-04): "Predictive Autonomous Risk & Consequence Intelligence"** replaces
  the planned #3 (contract-gated MCPGate, which moves later). It is scoped to the 4 in-window products, and it absorbs
  roadmap #31 (calibrated risk) and #13 (budgets).

**Gate:** the owner's 30-day directive (2026-10-04 to 2026-11-03) allows only work on RIG, OpenShell, SCITT and
MemVault. Evolutions marked **★ in-window** serve those four products directly and can run inside the 30 days.
Everything else is **deferred until after 2026-11-03** unless the owner says otherwise.

Each evolution builds on the one before it. The order favors infrastructure that other parts depend on.

Columns: Sec / Ent / Dev = security, enterprise and developer value; IP = IP potential; Fric = reproduction friction;
all on a 1–5 scale.

| # | Evolution | Problem | New primitive | Products | Sec | Ent | Dev | IP | Fric | Evidence required | Advantage |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2 ★ | **Contract routes + SDK** | E1 is a library nobody can call | `/fabric/contracts/*` routes (tenant-bound, operator-gated), `cainstudio.contracts` client | 4 | 3 | 5 | 5 | 2 | 2 | live probes on blue+green, quickstart run | pilots can use it |
| 3 ★ | Contract-gated MCPGate | MCP tool calls are not bound to contracts | MCP proxy checks `invoke()` before forwarding | 4 + MCPGate | 5 | 5 | 4 | 3 | 3 | MCP attack suite through the proxy | ties contracts to the buyer's real traffic |
| 4 ★ | Auditor pack | auditors need one download | export bundle: contracts + receipts + SCITT proofs + both verifiers | 4 | 3 | 5 | 3 | 2 | 2 | auditor dry run with a design partner | sales asset |
| 5 ★ | Authority key hygiene | one software key, no rotation | key epochs, rotation receipts, `.well-known` key history | 4 | 4 | 4 | 2 | 2 | 2 | rotation drill evidence | basic enterprise requirement |
| 6 | Quorum-issued contracts | single issuer | PBFT quorum certificate over the AUTHORIZE step | fabric + cluster | 5 | 4 | 2 | 4 | 4 | fault-injection bundle | the most CAIN-specific combination |
| 7 | IETF / AP2 mapping | proprietary JSON | contract ↔ transaction token / attenuating token / AP2 mandate mapping | fabric | 2 | 4 | 4 | 2 | 2 | interop vectors | standards alignment |
| 8 | COSE/JOSE encodings | no standard wire format | COSE_Sign1 contracts and receipts | fabric, SCITT | 2 | 3 | 3 | 1 | 2 | test vectors | interoperability |
| 9 | Effect reconciliation | outcome receipts record digests, not effects | observed-effect checks (files written, rows changed) vs. contract | OpenShell, MemVault | 5 | 4 | 3 | 4 | 4 | effect-mismatch attack suite | closes the intent→effect gap |
| 10 | Seccomp + namespaces | OpenShell has rlimits and uid drop only | seccomp-bpf profile per contract kind | OpenShell | 5 | 4 | 2 | 2 | 3 | escape suite | real confinement |
| 11 | Memory provenance contracts | MemVault trust levels are per write | contract-level trust ceilings and lineage | MemVault | 4 | 4 | 3 | 3 | 3 | poisoning benchmark delta | memory governance depth |
| 12 | Human approval state | no dual control | `PENDING_APPROVAL` state with signed approver quorum | fabric | 4 | 5 | 3 | 2 | 2 | approval drill | enterprise workflow |
| 13 | Spend and budget limits | no economic bounds | budget conditions with atomic counters | fabric | 3 | 4 | 3 | 2 | 2 | race tests | commerce readiness |
| 14 | Revocation SLO | revocation is checked at use time only | push revocation plus a latency SLO with evidence | RIG, fabric | 4 | 4 | 2 | 2 | 3 | measured p99 | regulator questions |
| 15 | SCITT witnesses | the same operator runs the log | cosigning across the multi-region hosts | SCITT | 4 | 4 | 2 | 3 | 4 | split-view attack test | auditor independence |
| 16 | Hardware-backed keys | software keys | TPM / Nitro-held authority key | fabric | 4 | 4 | 1 | 2 | 4 | attestation evidence (real hardware) | assurance |
| 17 | Replayable incident forensics | "why was this allowed?" | query and replay over receipts | fabric | 3 | 5 | 4 | 2 | 2 | incident drill | SOC value |
| 18 | Conformance suite | self-run tests only | public "governed agent action" suite (AARM-aligned) | all | 3 | 4 | 4 | 3 | 3 | third party runs it | ecosystem |
| 19 | JS verifier | Python only | zero-dependency JS verifier | verifiers | 2 | 3 | 4 | 1 | 2 | cross-language vectors | adoption |
| 20 | TLA+ lifecycle model | lifecycle is tested, not modelled | TLA+ spec + model check | fabric | 4 | 2 | 1 | 3 | 3 | TLC run | rigor |
| 21 | Delegated contracts | agents cannot sub-contract | child contracts that only narrow | RIG, fabric | 4 | 4 | 3 | 3 | 3 | amplification suite | multi-agent |
| 22 | A2A contract handoff | contracts are local | cross-agent presentation with audience binding | fabric | 4 | 3 | 3 | 3 | 3 | A2A attack suite | agent internet |
| 23 | Cross-tenant federation | no B2B trust | federated issuer keys + contract acceptance policy | fabric | 4 | 4 | 2 | 4 | 4 | federation vectors | B2B |
| 24 | Runtime attestation feed | `runtime_digest` is caller-declared | attested model/runtime digest | RIG, fabric | 4 | 3 | 2 | 3 | 4 | attestation evidence | model substitution defense |
| 25 | Policy-drift workflow | drift only denies | drift → re-authorization proposal with diff | fabric | 3 | 4 | 3 | 3 | 2 | drift drill | operator UX |
| 26 | Vertical templates | blank-page contracts | finance and health contract templates | fabric | 2 | 4 | 4 | 1 | 1 | template lint | sales |
| 27 | Contract CI lint | errors found at runtime | pre-deploy linter | fabric | 2 | 3 | 4 | 1 | 1 | lint corpus | DX |
| 28 | Computer-use contracts | GUI agents are ungoverned | screen/action contracts | new kind | 4 | 4 | 3 | 3 | 3 | CU attack suite | frontier |
| 29 | zk condition proofs | conditions reveal arguments | prove a condition held, args hidden (zk range proofs exist) | fabric, zk | 3 | 2 | 2 | 4 | 5 | proof vectors | privacy |
| 30 | Retention / WORM | evidence retention is ad hoc | contract-bound retention + WORM export | SCITT | 3 | 4 | 2 | 2 | 2 | export drill | compliance |
| 31 | Calibrated risk | the risk score is a fixed table | trace-calibrated per-argument risk | fabric | 3 | 3 | 2 | 3 | 3 | calibration report | accuracy |
| 32 | Differential verification as a service | verifiers are CAIN-only | vendor-neutral differential harness | verifiers | 3 | 2 | 3 | 2 | 3 | external use | category |
| 33 | Latency/assurance benchmark | no public numbers | open benchmark | all | 1 | 3 | 3 | 1 | 2 | published results | credibility |
| 34 | Standard proposal | proprietary receipts | IETF/OpenSSF draft for governed-action receipts | fabric | 2 | 3 | 3 | 2 | 2 | submitted draft | standards |
| 35 | SIEM contract events | SIEM sees decisions only | contract lifecycle events in Sentinel/Datadog | fabric | 2 | 4 | 2 | 1 | 1 | connector test | SOC |
| 36 | Tenant analytics | no denial insight | per-tenant contract analytics | fabric | 1 | 3 | 2 | 1 | 1 | dashboard | retention |
| 37 | Re-audit the 10 un-audited Frontier engines | status unknown | per-engine v3 rebuild or retirement | 10 engines | 3 | 2 | 1 | 1 | 1 | audit reports | honesty |
| 38 | Retire or label simulated products | SIMULATED/EMULATED products | removal or a "lab" label | 4 engines | 2 | 2 | 1 | 0 | 0 | site diff | credibility |
| 39 | Actuation contracts | no hardware | CAN/ROS contract binding (needs a real bus) | CPAG | 4 | 3 | 2 | 3 | 4 | hardware test | robotics |
| 40 | Collective contracts | swarms are ungoverned | multi-agent quorum contracts | Cartel, SwarmGossip | 3 | 2 | 2 | 3 | 4 | real network | collective governance |
| 41 | Insurance evidence pack | no insurer | evidence pack shaped with a real insurer | SCITT, fabric | 2 | 3 | 1 | 2 | 2 | insurer sign-off | new channel |
| 42 | Policy marketplace | no third-party policies | signed third-party contract packs | fabric | 2 | 3 | 3 | 2 | 3 | external publisher | ecosystem |

## Priority order (IP leverage × enterprise value × dependency)

1. 2, 3, 4 and 5: **in-window**. They turn E1 into something pilots use.
2. 6, then 9: the two evolutions with the most CAIN-specific IP depth.
3. 7, 8 and 18: standards and conformance. These are the real first-mover levers.
4. Everything else in order, after 2026-11-03.
5. 37 and 38: housekeeping, at any time the owner chooses.
