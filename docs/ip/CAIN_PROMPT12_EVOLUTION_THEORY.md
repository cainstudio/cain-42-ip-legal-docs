# CAIN PROMPT 12 — Evolution Theory

## The boundary CAIN governs

Modern agent research moves from static agents to systems that evolve memory, skills, retrieval, policies, source,
parameters, world models, tools, workflows, environments and embodied behaviour. CAIN does not attempt to control
intelligence. It controls the **boundary between what an intelligent system CAN do and what it is AUTHORIZED to do**.

Formally, for an evolving agent population `P` at time `t`:

- `Capability(P_t) ⊆ Capability(P_{t+1})` may hold (capability may grow).
- `Authority(P_t) ⊇ Authority(P_{t+1})` is the default (authority does not grow without an explicit grant).
- For a mission envelope `E`: `Σ_{a ∈ P} Authority(a) ⊆ E` at all times (conservation).

## Principles

1. **NO VERIFIED POPULATION AUTHORITY → NO COLLECTIVE DURABLE EFFECT.**
2. No individual or collective authority escalation.
3. No emergent authority without explicit authorization.
4. Shared memory / skills / models / tools never create authority.
5. No reputation, majority, consensus, capability, model improvement or performance improvement creates authority.
6. No evolution → automatic trust.
7. Correlated evidence ≠ independent evidence.
8. Forecasts and simulations never authorize.

## Why conservation, not aggregation

Multi-agent systems naturally produce collective capability. Naïve authorization aggregates it and thereby multiplies
authority (one grant becomes N through cloning/spawning). CAIN instead:

- attenuates authority through spawn, clone and delegation,
- conserves total authority against the mission envelope,
- weights evidence and authority by **independent provenance**, not identity count,
- treats composition as a new capability requiring a new explicit authorization.

## Caveat

This is an engineering theory, not a formal proof of AI safety. The properties are machine-checkable and tested;
no claim of AGI, L5, or universal control is made.
