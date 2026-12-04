# CAIN VIGIL — Physical AI Viability (SIMULATED)

`cain/vigil/population.py`, `PhysicalViabilityEnvelope` + `PhysicalAuthorityRelease`.

Simulation-first adapter for vehicle / drone / robot / industrial concepts. Tracks (conceptually) position,
velocity, energy, sensor health, environment, collision risk, control authority, communication, actuator state,
uncertainty, world-model confidence.

`PhysicalViabilityEnvelope` bounds max_speed, energy_floor, sensor_health_floor, collision_risk_ceiling,
control_authority_floor, world_model_confidence_floor. `PhysicalAuthorityRelease.release` BLOCKs on an envelope
violation and PAUSEs on communication loss (fail closed).

## Hard limits (do not override)
**SIMULATED. No vehicle, drone, robot or industrial system is connected. `hardware` is always `None`.** No real
physical control is claimed (P156).

## Status
SIMULATED.
