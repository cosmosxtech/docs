# MQTT Topic and Telemetry Reference

**Document type:** Preliminary integration reference  
**Status:** Derived from supplied integration notes and anonymized examples; not a complete protocol specification  
**Last reviewed:** 2026-12-08

## Scope

Selected Wi-Fi devices are documented as supporting MQTT telemetry and device control. The exact topic structure and payload fields must be confirmed for the product model and firmware version being integrated.

## Topic structure

The supplied protocol notes describe these topic patterns from the host application's perspective:

| Direction | Topic pattern | Purpose |
| --- | --- | --- |
| Host to device | v1/pub/{pid}/{gid}/{did} | Host publishes commands or control messages |
| Device to host | v1/sub/{pid}/{gid}/{did} | Host subscribes to device messages and telemetry |

The source notes describe the topic components as follows:

- pid: project name
- gid: group name; the default is described as the device group
- did: device identifier, described as the final three bytes of the device MAC address
- all: may be used in the device position to address all devices in the selected group

For example, a group-level subscription can use:

    v1/sub/{pid}/{gid}/all

Use the exact values configured on the device. MQTT topic names are case-sensitive.

**Case-sensitive topic note:** the supplied text document uses lowercase v1, while one screenshot shows uppercase V1. Confirm the exact topic case used by the firmware before deployment.

The device identifier is a routing value only. Do not treat it as an authentication secret; protect broker access with credentials and topic-level permissions.

## Telemetry behavior

The supplied notes describe device-initiated telemetry using a tele message type. The reporting interval can be configured through the device's general configuration page.

The source material contains inconsistent interval limits. Confirm the supported interval and behavior for the exact firmware rather than assuming a universal minimum or maximum.

## Illustrative presence-sensor payload

The following is an anonymized example based on a supplied screenshot. It is illustrative only; it is not a normative schema.

    {
      "status": {
        "device_id": "ABC123",
        "data_time": "2026-09-16T16:10:32",
        "light_value": "3894",
        "presence_state": "present",
        "motion_state": "static",
        "target_distance": "345cm",
        "radar_param": "162"
      }
    }

The supplied example includes presence state, motion state, target distance, light value, and a radar parameter. Field availability and value types may differ by product and firmware.

## Air-quality telemetry

The supplied air-quality example contains measurements in these broad groups:

- Particulate mass concentration, including PM1.0, PM2.5, PM4.0, and PM10
- Particle-count measurements at different particle sizes
- Particle size
- CO2 and TVOC readings
- Sensor or chip temperature
- Ambient temperature and humidity

The supplied material does not provide a complete, versioned field dictionary for every air-quality model. Confirm exact field names, units, scaling, and validity ranges before using the values in customer-facing analytics or control logic.

## TCP option

The supplied integration notes also describe a TCP mode in which the device acts as a TCP client and initiates a connection to a host-side TCP server. Command, request/response, and device-push modes are mentioned.

The reviewed material does not contain a complete TCP frame definition or command catalogue. Obtain the model-specific protocol document before implementing a production TCP client.

## Security and deployment

- Use broker authentication and least-privilege topic permissions.
- Isolate device and broker traffic on an appropriate network.
- Use TLS where supported by the device firmware and broker.
- The supplied materials do not establish TLS support across all models.
- Avoid exposing device identifiers or broker details in public logs and screenshots.
- Validate reconnection, offline behavior, duplicate messages, timestamps, and retained-message behavior in the target environment.

## Open protocol items

The following items should be confirmed for each released SKU before this reference is treated as a production contract:

- Firmware version and topic-case behavior
- Complete command payload schema
- Complete telemetry schema and data types
- Units, scaling, and valid ranges
- QoS and retained-message behavior
- Authentication and TLS support
- Reporting interval limits and restart requirements
- Offline, reconnect, and error behavior