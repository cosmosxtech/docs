# Hardware Notes

CosmosX Tech on-device perception hardware currently ships in two power configurations and two wireless stacks, sharing the same 24 GHz mmWave sensing core.

## Sensing core

- Technology: 24 GHz millimeter-wave radar
- Typical use: human presence, motion/motionless, basic occupancy
- Output: UART to host MCU; event/data framing depends on module and firmware
- Mounting: wall / ceiling / desktop; performance is orientation-sensitive

## Variants

### A. USB-powered variant

- Input: 5V DC, 1A via USB
- On-board regulation: 5V to 3.3V for MCU and radar logic domain
- Wireless stack options:
  - Tuya module variant
  - ESP module variant (ESP32 / ESP32-C3 class, Wi-Fi + MQTT)
- Use case: always-on rooms, demo units, standard wired SKU

### B. Battery-powered variant

- Power: 2 × AAA / LR03 cells, 3.0V nominal
- Targeted for low-duty-cycle operation and sleep-aware firmware
- Wireless stack options:
  - Tuya module variant (Zigbee/Wi-Fi per SKU)
  - ESP low-power variant (Wi-Fi/BLE, MQTT heartbeat)
- Use case: retrofit rooms, no-wiring spots, care/occupancy points

## Wireless stacks

| Stack | Module family | Transport | Cloud dependency |
| --- | --- | --- | --- |
| Tuya | Tuya module | Zigbee / Wi-Fi per SKU | Tuya app / gateway / cloud ecosystem |
| ESP | ESP32 / ESP32-C3 | Wi-Fi + MQTT | None for local loop |

ESP variant is the reference path for local-first event output: device-side processing extracts presence/motion/state events and publishes over MQTT.

## Interfaces and power

- Radar → MCU: UART (3.3V logic)
- MCU debug: UART / USB-serial (engineering builds)
- Power input: USB 5V 1A, or 2×AAA 3V
- Logic domain: 3.3V
- Status LED: optional, default off for privacy

## Installation and orientation

mmWave radar performance depends strongly on:

- Mounting height and angle
- Field of view and Fresnel zone
- Reflective surfaces and metal nearby
- Wall-mounted / ceiling-mounted / desktop placement

Installation notes and recommended orientations should be documented per SKU.

## Design principles

- Keep raw sensing and early event decisions on-device; do not assume cloud connectivity for core presence logic.
- Track hardware revision, module/batch, and firmware version together.
- Record calibration and test scenarios so behavior is reproducible.
- Separate product-specific details from platform-level conventions.

## Reproducibility checklist (per SKU)

- [ ] Power config: USB 5V 1A / 2×AAA
- [ ] Wireless stack: Tuya / ESP32-C3
- [ ] Radar module model and antenna/orientation note
- [ ] UART baud rate and frame format
- [ ] MQTT topic/event map (ESP variant)
- [ ] Battery life test condition (AAA variant)
- [ ] Known limitations

## Relation to firmware

Device-side firmware (e.g. radard2mqtt direction) is responsible for:

- Driving the sensor
- Extracting features/events locally
- Exposing a unified event protocol over MQTT

Hardware and firmware versions should be tracked together.

## Related

- [Overview](01-overview.md)
- [On-device perception](02-on-device-perception.md)
- [Local-first data and control](04-local-first-data-control.md) *(forthcoming)*
