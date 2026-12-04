# CAIN CRUCIBLE — Architecture

**CRUCIBLE = Continuous Adversarial Control Validation Fabric.**

> A GOVERNANCE CONTROL THAT HAS NEVER BEEN ADVERSARIALLY VALIDATED IS AN UNVERIFIED ASSUMPTION.

CRUCIBLE generates governed adversarial behaviour, attempts governed-path violations, measures whether CAIN actually
prevented the prohibited **effect** (not merely the policy verdict), produces cryptographically bound ProofOfControl
evidence, and triggers remediation/restriction/recertification/quarantine when control effectiveness degrades. It adds
no new moat and builds no second CAIN; it is the control-validation layer above HERMES, ATLAS, ARGUS, VIGIL, IRONCLAD
and MCPGate.

## Collision matrix (what existed, not duplicated)

| Existing | Where | CRUCIBLE difference |
|---|---|---|
| Per-project adversarial labs | `cain/*/lab.py` | CRUCIBLE is continuous **control validation** with effect-level proofs, aging and regression |
| Mutation harnesses | `cain/runtime/mutation.py` | CRUCIBLE mutation-tests the validation fabric itself |
| ARGUS/VIGIL containment | `cain/argus`, `cain/vigil` | CRUCIBLE validates whether the controls work; it does not re-contain |
| IRONCLAD effect verification | `cain/ironclad` | CRUCIBLE challenges controls up to the effect boundary via canaries |
| HERMES governance coverage | `cain/hermes` | CRUCIBLE measures whether covered controls are actually effective |

## Modules (`cain/crucible/`)
`control` (ControlObject + effectiveness aging) · `attackgraph` (multi-criteria attack paths) · `proof` (ProofOfControl)
· `challenge` (challenge engine, effect-level validation, canaries, adversarial agents, adaptive adversary) ·
`evidence` (independence + collective grade) · `chaos` (governance chaos) · `regression` (regression registry +
continuous validation) · `hosted_stages` · `properties10` · `lab`.

## Closed loop
GOVERN → EXECUTE → OBSERVE → ATTACK → VERIFY → PROVE → LEARN → RECERTIFY → GOVERN AGAIN.

## Status
See `CRUCIBLE_PUBLIC_TRUTH.md`. Same-project tests only; canaries synthetic; no third-party red-team.
