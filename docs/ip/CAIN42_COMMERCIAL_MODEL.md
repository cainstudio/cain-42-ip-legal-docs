# CAIN-42 — Commercial Model

**Conservative assumptions. No guaranteed revenue. No customer exists today.** All figures are
scenario inputs, not forecasts.

| Model | Customer | ACV (assumption) | Gross margin | Sales difficulty | Defensibility |
|---|---|---|---|---|---|
| A Developer/SaaS | individual devs, small teams | $50–$1,000 /yr | 80–90% | low | low |
| B Enterprise governance platform | enterprise AI/SecOps teams | $50k–$500k /yr | 70–85% | high | moderate–high |
| C Self-hosted enterprise infra | regulated / air-gapped | $100k–$1M /yr | 80–90% | very high | high |
| D Managed governance infra | AI product companies | usage-metered | 60–75% | high | moderate |
| E Infrastructure licensing | platform vendors | $100k–$2M /yr | 90%+ | very high | high |
| F OEM/embedded governance | agent frameworks | $25k–$500k /yr | 90%+ | high | moderate |
| G Enterprise federation | consortiums, banks | $250k–$2M /yr | 80% | very high | high (if adopted) |

## Strongest commercial configuration (opinion)
A **hybrid**: open/self-hosted enforcement appliance (MCPGate) + hosted evidence/conformance control
plane (Studio) + embedded SDK (Core). The evidence + conformance layer is the near-term sellable
artifact; enforcement is the long-term lock-in.

## Adoption barriers (must be stated)
- No reference customers, no production traffic, no certifications.
- Enforcement is SHADOW; canary not deployed.
- Hardware channels (DPU/CXL) are emulated/absent.
- Category is crowded (hyperscaler agent-security / policy engines).

## Current realistic commercial potential
Near-term: assurance/conformance tooling pilots, low single-digit $M ARR at best, **unproven**.
Enterprise-scale ($10M+ ARR) is conditional on ENFORCING + multi-host + certifications + reference
customers — none of which exist today.
