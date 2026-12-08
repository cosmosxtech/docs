# Product and Integration Capability Overview

**Document type:** Public capability overview  
**Status:** High-level overview; not a product datasheet or release catalogue  
**Last reviewed:** 2026-12-08

## Who we are

CosmosX develops local-first sensing devices and integration building blocks for physical spaces. Our approach combines low-power sensing, edge-side processing, and open local-network integrations.

Our current development focus is 24 GHz millimeter-wave presence sensing and practical local integration. We are building toward broader spatial intelligence capabilities over time, without treating unverified prototypes as released products.

## Capability areas

The engineering materials reviewed for this overview cover the following areas:

| Capability area | What it is intended to support | Availability note |
| --- | --- | --- |
| Millimeter-wave presence sensing | Presence and occupancy-state detection, including low-motion or stationary occupants | Product and performance details are SKU-specific |
| Environmental sensing | Temperature and humidity reporting alongside presence sensing | Sensor combination varies by device |
| Indoor air-quality sensing | Reporting of particulate, gas-related, and environmental measurements on selected designs | Sensor composition, units, and accuracy must be confirmed per model |
| Zigbee connectivity | Local sensor integration through a Zigbee coordinator and compatible software | Some device variants use model-specific Zigbee2MQTT external converters |
| Wi-Fi and MQTT connectivity | Local-network telemetry and device control through an MQTT broker | Topic and payload details vary by firmware |
| TCP connectivity | A TCP client/server integration mode is described for selected Wi-Fi devices | Full packet framing and command schemas must be confirmed |
| RS-485 and dry-contact interfaces | Wired integration options represented in engineering materials | The application protocol and released feature set are not established by the materials reviewed |

This table describes engineering capability areas found in the reviewed materials. It does not mean that every configuration is currently shipping, certified, or available for immediate deployment.

## Local-first integration principles

- Prefer local-network data paths for essential sensing and automation.
- Expose structured states and events rather than requiring continuous raw-data streaming.
- Make protocol, gateway, broker, and cloud dependencies explicit.
- Keep compatibility claims tied to a specific product model, hardware revision, and firmware version.
- Validate behavior in the target environment before relying on it in a production system.

## Potential application areas

These are application areas to evaluate with customers and integration partners, not claims of completed deployments:

- Room occupancy and presence-aware automation
- Smart-home and Home Assistant projects
- Indoor environmental and air-quality monitoring
- Local sensor aggregation and building-system integration
- OEM and light-customization projects that can reuse a stable hardware and software platform

## Information required for a product-specific proposal

To assess a project accurately, please provide:

1. Target use case and installation environment
2. Required measurements, events, and control actions
3. Preferred interface: Zigbee, Wi-Fi/MQTT, TCP, RS-485, dry contact, or another interface
4. Expected device quantity and deployment topology
5. Local-only, cloud-connected, or hybrid requirements
6. Required Home Assistant, broker, gateway, or building-management integration
7. Acceptance criteria and test conditions

## Specifications and limitations

No universal detection range, accuracy, air-quality accuracy, certification, or interoperability claim is made by this overview. Request the datasheet and compatibility statement for the exact SKU and revision.

In particular, the reviewed materials do not establish universal Modbus RTU support, official upstream Zigbee2MQTT inclusion, or one common payload schema across all devices.
