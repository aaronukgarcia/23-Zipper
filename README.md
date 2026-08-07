# The Standardised Gap Protocol (SGP)

*A proposed Cooperation Index for sensor-local highway merging — concept paper, v2.0, August 2026*

## Status

This is a **concept paper**. Nothing in it has been simulated, built, tested, or submitted to any regulator — no code, no dataset, no closed-course result, no contact with any manufacturer or authority. It proposes an idea and describes how it could be tested.

## The idea

Human merging at a lane drop routinely loses 20–40% of a lane's throughput — a coordination failure, not a physical one. The hard part for a merging driver is guessing another driver's intent: will the car alongside make room, or close the gap?

SGP proposes replacing the guess with an estimate. A merging vehicle watches how a mainline vehicle responds to a small standardised signal of intent, and reads cooperation from the response into a single **Cooperation Index (C)** — enabling an evidence-based gap decision. The load-bearing choice: **C is estimated from the merging car's own sensors**, so the other vehicle need not be equipped or connected. Vehicle-to-vehicle radio would sharpen it but is optional — which makes the idea deployable into today's mixed traffic instead of waiting on a connected-vehicle future. Safety is bounded by Responsibility-Sensitive Safety (RSS): cooperation may only choose among gaps already deemed safe, never enlarge the safe set. A driver-facing "Zip Plane" display lets a human-driven Level 2 car join the same cooperative pattern.

## What's honestly unfinished

- The C function's exact form and parameters are undefined — they need real driving data that doesn't exist here.
- C reads longitudinal cooperation only; the commonest polite act is a lane change, so it needs a lateral term.
- Sensor realism (multipath, occlusion, dropout) is untested.
- The comfort-vs-throughput trade is unquantified — and matters, because a geometrically safe but tight gap (a quarter-second headway) terrifies the following human and triggers the very braking the protocol exists to prevent. A workable version must target human-comfortable headways (~1–2 s).

## About the previous version

This repository previously held a document describing SGP as a "validated framework," with a 50,000-scenario Monte Carlo simulation presented as validation and a table of completed pre-submission meetings with NHTSA, UN-ECE WP.29, and the UK VCA. **None of that simulation or those meetings existed** — artefacts of AI-assisted drafting, now withdrawn and purged from this repository's history.

## Documentation

See [`SGP_Cooperation_Index_v2.pdf`](SGP_Cooperation_Index_v2.pdf).

## What would help

A robotics or traffic-simulation researcher willing to build the adversarial merge simulation and find out whether a sensor-local Cooperation Index survives realistic noise and beats an uncoordinated baseline without demanding inhuman headways. A negative result is worth publishing too.

## License

MIT License — see [LICENSE](LICENSE).

## Contact

Aaron Garcia
aaron@garcia.ltd
