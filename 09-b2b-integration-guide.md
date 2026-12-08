# B2B Integration Guide

**Document type:** Partner and system-integrator overview  
**Status:** Capability-level; product and interface readiness must be confirmed per project  
**Last reviewed:** 2026-12-08

## Integration approach

CosmosX focuses on local-first sensing and practical integration with local controllers, brokers, and edge systems. We aim to make sensor data usable by the customer's existing automation or building system rather than requiring a single cloud platform.

## Integration paths represented in the reviewed engineering materials

| Integration path | What is documented | What must be confirmed |
| --- | --- | --- |
| Zigbee | Selected sensor variants have Zigbee2MQTT external-converter examples | Exact model fingerprint, coordinator compatibility, entity mapping, and firmware |
| Wi-Fi and MQTT | Device setup and MQTT topic patterns are documented for selected devices | Exact payload schema, firmware version, security features, and reconnect behavior |
| TCP | A device-as-client connection to a host-side TCP server is described | Full frame format, command catalogue, and error handling |
| RS-485 and dry contact | Engineering materials include a presence-sensor hardware variant with RS-485 and dry-contact interfaces | Application protocol, electrical specification, firmware behavior, and release status |
| Home Assistant | The supplied integration material uses Zigbee2MQTT external converters | This is not evidence of native Home Assistant integration or official upstream support |

**Protocol clarification:** RS-485 is an electrical interface, not an application protocol. The reviewed materials do not establish Modbus RTU support for the RS-485 variant. Do not assume Modbus compatibility without a model-specific protocol specification and test evidence.

## Potential partner and customer profiles

The following are customer segments worth evaluating:

- Home Assistant and local-automation integrators
- Smart-building and room-automation system integrators
- IoT solution providers
- Indoor environmental monitoring providers
- OEMs that need sensing hardware or local telemetry
- Developers building privacy-conscious, on-premises applications

These are target segments, not claims of completed customer deployments.

## How we evaluate an integration request

A useful first technical discussion should establish:

1. **Use case:** What physical condition or event needs to be detected?
2. **Environment:** Room size, mounting position, materials, obstructions, and operating conditions.
3. **Data:** Required states, measurements, update rates, and event timing.
4. **Interface:** Zigbee, MQTT, TCP, RS-485, dry contact, or another interface.
5. **System:** Home Assistant, MQTT broker, PLC, building-management system, or a custom application.
6. **Deployment:** Device count, topology, gateway requirements, and network constraints.
7. **Privacy and security:** Local-only operation, remote access, authentication, and encryption requirements.
8. **Acceptance:** Test procedure, expected performance, and pass/fail criteria.

## Recommended evaluation process

1. Confirm the exact product model and interface requirements.
2. Check whether an existing hardware and firmware variant matches the use case.
3. Identify missing protocol or firmware work before making a commitment.
4. Test a sample in the target environment.
5. Document the validated configuration, limitations, and integration steps.
6. Define a repeatable product or module before considering a larger rollout.

## What we do not claim without evidence

- A universal sensor range or accuracy across product variants
- Modbus RTU support for every RS-485 interface
- Official Home Assistant or Zigbee2MQTT certification
- Identical MQTT payloads across all firmware versions
- Cloud-free behavior for a device unless its complete data path has been verified

For project discussions, contact CosmosX with the intended use case and required interface. We will confirm the closest validated configuration before proposing a solution.
