# Hardware Notes

This document records the hardware building blocks used in CosmosX Tech on-device perception systems, and the conventions for documenting them reproducibly.

It is a living index: specific modules and revisions are tracked per product/repository, not assumed here.

## Sensing hardware

The current perception stack is centered on mmWave radar:

| Tier | Frequency | Typical use | Notes |
| --- | --- | --- | --- |
| Entry | 24 GHz | Presence, motion, basic ranging | Low power, simple output |
| Advanced | 60 GHz | Higher resolution, richer point/signal info | More processing headroom needed |

> Exact module models, antenna layouts, and supply sources are recorded in per-product hardware documentation, not in this overview.

## Interfaces and power

Common interface and power conventions:

- Power: USB-C / 5V DC
- Data / control: UART (sensor ↔ MCU), Wi-Fi (MQTT transport)
- Edge host: ESP32-C3
- Sensor attached via UART / GPIO

The principle is **one device-side protocol**, so different modules can be integrated consistently.

## Installation and orientation

mmWave radar performance depends strongly on:

- Mounting height and angle
- Fresnel zone / field of view
- Reflective surfaces and metal nearby
- Whether the device is wall-mounted, ceiling-mounted, or desktop

Installation notes and recommended orientations should be documented per use case.

## Design principles

- Keep raw sensing close to the device; do not assume cloud connectivity.
- Version hardware revisions explicitly (board version, module revision, firmware version).
- Record calibration and test scenarios so behavior is reproducible.
- Separate **product-specific** details from **platform-level** conventions.

## Reproducibility checklist

For each hardware revision, aim to record:

- [ ] Module / SoC model and revision
- [ ] Power and interface schematic or pinout
- [ ] Antenna / orientation notes
- [ ] Firmware version it was tested with
- [ ] Sample output / event format
- [ ] Known limitations

## Relation to firmware

Device-side firmware (e.g. `radard2mqtt`) is responsible for:

- Driving the sensor
- Extracting features / events locally
- Exposing a unified event protocol over MQTT

Hardware and firmware versions should be tracked together.

## Related

- [Overview](01-overview.md)
- [On-device perception](02-on-device-perception.md)
