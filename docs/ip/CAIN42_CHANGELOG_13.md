# CAIN42 — Changelog 13 (PROJECT IRONCLAD)

## 2026-10-11 — Prompt 13: causal effect assurance and autonomous transaction control

**NO VERIFIED AUTHORITY → NO DURABLE EFFECT. NO VERIFIED EFFECT → NO ASSUMED SUCCESS.**

CAIN now binds authority to the exact intended durable effect and verifies what actually changed before recording
the effect as authoritative.

- **New substrate `cain/ironclad/`:** EffectContract, EffectFingerprint, EffectTransitionMachine (IN_DOUBT can never
  become SUCCESS), two-phase commit + idempotency ledger, in-doubt resolution without blind retry, reversibility-
  aware authority (R0–R7), compensation graph (recovery requires authority), causal effect graph, VerifiedEffectReceipt
  with a clean-room verifier, temporal validity, human-oversight budget, governed pause/resume, SIMULATED physical
  adapter, economic effect contract.
- **Live path:** two restriction-only stages (`effect_contract`, `effect_verification`) deployed to the hosted MCP
  pipeline; HTTP surface `/fabric/ironclad`; **48/48** wire probes; decision-ledger hash chain valid.
- **Verified:** formal properties **E-P01..E-P15** (hosted suite now **97/97**); governance mutations **53/53**
  killed (5 new); deterministic fault-injection lab **100,000 cases, 0 false finalizations, 0 duplicates**.
- **Defect fixed:** the IN_DOUBT→FINALIZED guard was unreachable behind the generic transition check; reordered and
  now enforced by a mutation + test.
- **Maximum evidence-backed IP base ≈ $2,587,900** (range ≈ $1,105,900 – $4,756,250); 18 net-new Prompt 13 families.

**Limits.** Internal analytical estimate, not an appraisal. The effect stages enforce at the hosted decision path;
the caller's downstream execution is not yet bound (top blocker). Physical systems are SIMULATED; no financial
settlement integration; no third-party review; pre-revenue; no incorporation record; no patent filed.
