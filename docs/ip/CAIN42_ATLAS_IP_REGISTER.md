# CAIN42 — ATLAS IP Register (Prompt 15, PROJECT ATLAS)

> Each entry is a **potential invention-disclosure candidate**, not a legal conclusion. No patent filed; no prior-art search performed. See CAIN42_ATLAS_PATENT_LANDSCAPE.md for collision colours.

| ID | Mechanism | Tier | Code | Tests |
|---|---|---|---|---|
| T-01 | Transaction-scoped federated assurance (agent+authority+action+target+context+consequence+evidence+time) | NOVEL | cain/atlas/ | tests/test_atlas.py |
| T-02 | Evidence-independence-aware trust federation (shared-dependency correlation) | NOVEL | cain/atlas/ | tests/test_atlas.py |
| T-03 | Continuous cross-organization assurance (ARGUS-integrated; downgrade-only) | NOVEL | cain/atlas/ | tests/test_atlas.py |
| T-04 | Assurance negotiation bounded by authority (no authority expansion) | NOVEL | cain/atlas/ | tests/test_atlas.py |
| T-05 | Federated assurance certificate (canonical, signed, scope-bound, offline-verifiable) | NOVEL | cain/atlas/ | tests/test_atlas.py |
| T-06 | Federated effect verification + authority-preserving federation | NOVEL | cain/atlas/ | tests/test_atlas.py |
| T-07 | Cross-boundary delegation continuity (attenuated, attributable) | NOVEL | cain/atlas/ | tests/test_atlas.py |
| T-08 | Dynamic assurance invalidation from model/runtime/memory changes | NOVEL | cain/atlas/ | tests/test_atlas.py |
| T-09 | Federated typed evidence objects (no score summing) | UNUSUAL | cain/atlas/ | tests/test_atlas.py |
| T-10 | Assurance ladder A0-A8 with machine-verifiable requirements | UNUSUAL | cain/atlas/ | tests/test_atlas.py |
| T-11 | Evidence-clamped counterparty registry | UNUSUAL | cain/atlas/ | tests/test_atlas.py |
| T-12 | Evidence-based reputation (rejects likes/self-reports) | UNUSUAL | cain/atlas/ | tests/test_atlas.py |
| T-13 | Federated revocation network (propagation; monotonic merge) | UNUSUAL | cain/atlas/ | tests/test_atlas.py |
| T-14 | Agent-to-agent trust handshake over HTTP/MCP/A2A | UNUSUAL | cain/atlas/ | tests/test_atlas.py |
| T-15 | Machine-readable agent risk evidence bundle | UNUSUAL | cain/atlas/ | tests/test_atlas.py |
| T-16 | Machine-economy sandbox governance | UNUSUAL | cain/atlas/ | tests/test_atlas.py |
| T-17 | Adversarial federation laboratory (100k cases) | ENGINEERING | cain/atlas/ | tests/test_atlas.py |
| T-18 | cain-atlas-verify standalone clean-room CLI | ENGINEERING | cain/atlas/ | tests/test_atlas.py |
| T-19 | FAAP proposed open protocol object set + JSON schemas | ENGINEERING | cain/atlas/ | tests/test_atlas.py |
| T-20 | 8 restriction-only hosted ATLAS stages + federated trust API | INTEGRATION | cain/atlas/ | tests/test_atlas.py |
| T-21 | Durable cross-organization federation ledger (signed, hash-chained, per-tenant cross-org transaction evidence) | NOVEL | cain/atlas/federation.py | tests/test_atlas_federation.py |
| T-22 | Evidence-clamped federated assurance (declared level downgraded to verified evidence capabilities at the boundary) | NOVEL | cain/atlas/federation.py | tests/test_atlas_federation.py |
| T-23 | End-to-end fail-closed federated trust session (identity→assurance→independence→revocation→delegation→local policy→CAIN decision→effect contract→verified effect→assurance update) | NOVEL | cain/atlas/federation.py | tests/test_atlas_federation.py |
| T-24 | Assurance-to-effect closed-loop governance across organizations (verified effect updates assurance; divergence drops to A0 + behavior revocation) | NOVEL | cain/atlas/federation.py | tests/test_atlas_federation.py |
| T-25 | Anti-replay signed federation envelope (sender/recipient/nonce/TTL-bound) over HTTP/MCP/A2A | UNUSUAL | cain/atlas/federation.py | tests/test_atlas_federation.py |
| T-26 | Fail-closed cross-organization assurance responder (unregistered agent → A0, no blind passport/Agent-Card trust) | UNUSUAL | platform-gateway/routers/atlas.py | tests/test_atlas_federation.py |
| T-27 | Durable federation soak / crash-recovery / replay / multi-tenant harness | ENGINEERING | scripts/cain42_atlas/build_federation_bundle.py | tests/test_atlas_federation.py |
| T-28 | Independent clean-room verification of the durable federation evidence bundle | ENGINEERING | cain-atlas-verify/verify.py | tests/test_atlas_federation.py |

## Production-path value (v16 recalculation)

The v15 recalculation valued the broad ATLAS **engines** at a combined net standalone IP base of **≈ $3,824,300**
(range $1,554,100 – $7,089,750). The production path adds **8 net-new, evidence-backed families** (T-21..T-28),
recalculated with the same register method (deployed discount) in
`scripts/ip/recalculate_ip_value_v16.py`:

| Scenario | Prompt 15 engines base | Production-path gross | Discount | Production-path net | **Total net** |
|---|---|---|---|---|---|
| LOW | $1,554,100 | $210,000 | −55% | $94,500 | **$1,648,600** |
| BASE | $3,824,300 | $474,000 | −45% | $260,700 | **$4,085,000** |
| HIGH | $7,089,750 | $730,000 | −35% | $474,500 | **$7,564,250** |

**Internal analytical scenario, NOT an appraisal, NOT a financing valuation, NOT a guarantee.** No patent filed;
pre-revenue (founder-attested $97); no incorporation record; no third-party counterparty; physical SIMULATED;
economy SANDBOX.
