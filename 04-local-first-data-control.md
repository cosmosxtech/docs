# Local-first Data and Control

**Document type:** Architecture principles  
**Status:** Conceptual; transport and feature support vary by product and SKU

## Purpose

CosmosX systems are designed to make sensing data and essential automation useful within the local network. Local-first does not mean that cloud services are forbidden. It means that core sensing, state reporting, and control should not depend on a remote service unless a product explicitly requires it.

## Data flow

A typical system may contain:

1. **Sensor:** measures a physical condition or detects an event.
2. **Device or edge processor:** filters, interprets, and packages sensor output.
3. **Local transport:** carries structured state or events to other local systems.
4. **Controller or automation platform:** combines events with user-defined rules and actions.
5. **Optional remote layer:** supports remote access or additional services where enabled.

Not every product needs a separate gateway. A gateway is useful when protocol conversion, aggregation, local rules, or bridging between otherwise incompatible devices is required.

## Integration principles

- Document the supported transport for each SKU.
- Keep physical interfaces distinct from application protocols. For example, RS-485 is an electrical interface; Modbus RTU is a communication protocol that can run over it.
- Use MQTT where the product exposes MQTT messages; document broker requirements, topic names, payloads, and discovery behavior.
- Describe Zigbee support by the actual device profile, clusters, endpoints, and coordinator compatibility.
- State clearly when a gateway or cloud service is required and when it is optional.
- Do not claim Home Assistant compatibility beyond the integrations and versions that have been tested.

## Event and state design

Every public event or state definition should document:

- Stable identifier and human-readable meaning
- Data type, unit, and allowed values
- Timestamp behavior and update frequency
- Availability, timeout, and recovery behavior
- Whether the value is measured, inferred, or configured
- Firmware and hardware versions that support it

Prefer clear state transitions and compact structured events. Avoid exposing raw sensor data unless it is necessary and documented.

## Privacy and reliability

- Keep raw sensing data local by default where the hardware and firmware support it.
- Minimize data sent outside the local network.
- Make cloud dependencies and remote data flows explicit.
- Document what happens when the internet, local network, broker, or gateway is unavailable.
- Do not collect or publish personal or customer data in public examples.

## Product-specific specifications

This document defines shared principles, not a promise that every product implements every feature. Product repositories must contain the exact interface, event schema, compatibility matrix, and test evidence for each released version.