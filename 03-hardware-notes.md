# Hardware Notes

> **Status: Preliminary engineering notes — not a released product datasheet.**  
> The configuration details in this document must be checked against the current schematic, BOM, firmware, and bench-test records for the exact SKU and hardware revision before they are used for manufacturing, customer quotations, or public product specifications.

This document collects working notes about CosmosX sensing hardware. Configurations and module combinations may differ between prototypes and released products.

## Sensing core

- Technology currently in the product portfolio: 24 GHz millimeter-wave radar
- Typical use: human presence, motion, and motionless-presence detection
- Host interface, signal framing, supply requirements, and performance limits: verify against the exact sensor module and hardware revision

## Candidate power and product configurations

The following configurations appeared in an earlier engineering draft. They are **not confirmed as currently shipping variants** and must be verified before reuse.

### USB-powered configuration — verification required

- Draft input: 5V DC via USB
- Confirm regulator topology, current budget, connector, protection, and operating limits from the schematic and BOM
- Confirm the MCU and radar logic voltage domains from the actual design

### Battery-powered configuration — verification required

- Draft battery arrangement: 2 × AAA / LR03
- Confirm whether this configuration exists as a current prototype or released SKU
- Confirm battery chemistry, cutoff voltage, sleep current, radio duty cycle, and measured battery life before publishing any runtime claim

## Wireless and host connectivity

Wireless modules and protocol support are SKU-specific. Do not assume that one firmware image or hardware revision supports every listed protocol.

For each released SKU, record:

| Item | Required evidence |
| --- | --- |
| Module | Exact module part number and revision |
| Protocol | Zigbee, Wi-Fi, BLE, or other supported protocol |
| Local interface | UART, GPIO, or other interface verified from design |
| Data path | Documented event or payload format |
| Dependencies | Required gateway, broker, controller, or cloud service |
| Firmware | Release version and compatible hardware revision |

## Installation and orientation

Radar performance can depend on:

- Mounting height and angle
- Field of view and placement
- Reflective surfaces and nearby metal
- Wall, ceiling, or desktop installation
- Room layout and environmental conditions

Installation notes and recommended orientations must be validated for each sensor and enclosure.

## Reproducibility checklist (per SKU)

- [ ] Product name and SKU
- [ ] Hardware revision and schematic/BOM revision
- [ ] Sensor and wireless module part numbers
- [ ] Power input, operating range, and measured current
- [ ] Host interface, voltage levels, baud rate, and frame format where applicable
- [ ] Firmware version and release identifier
- [ ] Supported protocol and integration path
- [ ] Calibration and installation conditions
- [ ] Test procedure, results, and known limitations

## Relation to firmware

Hardware and firmware versions must be tracked together. A firmware release should identify the hardware revisions it supports and include a concise test record.

## Related

- [CosmosX overview](01-overview.md)
- [On-device perception](02-on-device-perception.md)
- [Local-first data and control](04-local-first-data-control.md)