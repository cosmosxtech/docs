# On-device Perception

**Document type:** Architecture overview  
**Status:** Conceptual; implementation varies by product and SKU

This document describes the on-device perception layer in CosmosX systems: what is sensed, where processing happens, and why keeping critical decisions local matters.

## Scope

On-device perception means extracting useful information from sensors on the device or within the local system, rather than requiring raw sensor data to be sent to a remote server for every decision.

Depending on the product, this can include:

- mmWave radar sensing, including 24 GHz and future evaluation of other bands
- Presence, motion, and occupancy-state detection
- Signal processing and feature extraction close to the sensor
- Local event generation and control decisions

The goal is not to eliminate servers. The goal is to keep essential sensing and control responsive and available locally.

## Why on-device

| Concern | Cloud-dependent approach | Local-first approach |
| --- | --- | --- |
| Latency | Depends on network round trips | Critical decisions can stay local |
| Privacy | May require raw data to leave the site | Minimize data leaving the local system |
| Reliability | Remote service and network may be required | Core behavior can continue during internet outages |
| Bandwidth | May send continuous or frequent streams | Prefer compact events and summaries |
| Control | May depend on remote availability | Local automations can respond directly |

These are design goals. Actual behavior must be verified for each product and firmware release.

## Reference architecture

A typical local-first sensing path can be described in five stages:

1. **Sensing:** a radar or other sensor captures physical signals.
2. **Local processing:** device firmware or a local edge component extracts useful features.
3. **Event representation:** the system converts results into documented states or events.
4. **Local integration:** supported transports expose those events to a local controller or automation platform.
5. **Optional remote services:** remote access, backup, or analytics may be added without making them prerequisites for core local behavior.

This is a conceptual model, not a claim that every CosmosX product implements every stage.

## Design principles

- Keep the critical sensing-to-control path local whenever the product architecture allows it.
- Publish structured state or events instead of exposing raw data unnecessarily.
- Document event names, units, update behavior, and failure states.
- Make network and cloud dependencies explicit.
- Keep privacy-sensitive functions and configuration understandable to the operator.
- Record hardware revision, firmware version, and test conditions when validating behavior.

## Validation required for each product

Before treating an implementation as production-ready, document:

- Sensor and module identity
- Hardware revision and power configuration
- Firmware version and processing location
- Event schema, units, and update rate
- Local transport and integration behavior
- Network-loss behavior
- Known limitations and test evidence

## Related

- [CosmosX overview](01-overview.md)
- [Hardware notes](03-hardware-notes.md)
- [Local-first data and control](04-local-first-data-control.md)