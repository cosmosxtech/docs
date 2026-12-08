# CosmosX Documentation

This repository is the public documentation home for CosmosX. It contains cross-product concepts, selected integration guides, engineering principles, and reproducibility guidance.

## Company and architecture

- [01 — CosmosX overview](01-overview.md)
- [02 — On-device perception](02-on-device-perception.md)
- [03 — Hardware notes](03-hardware-notes.md)
- [04 — Local-first data and control](04-local-first-data-control.md)
- [05 — Product and integration capability overview](05-product-capability-overview.md)

## Integration guides

- [06 — Wi-Fi device setup](06-mqtt-wifi-device-setup.md)
- [07 — MQTT topic and telemetry reference](07-mqtt-topic-and-telemetry-reference.md)
- [08 — Zigbee2MQTT external converter guide](08-zigbee2mqtt-external-converter-guide.md)
- [09 — B2B integration guide](09-b2b-integration-guide.md)
- [10 — Radar installation guidance](10-radar-installation-guidance.md)

## Engineering collaboration

- [Repository structure](REPOSITORY-STRUCTURE.md)
- [Contributing and engineering handoff](CONTRIBUTING.md)

## Documentation status

Unless a document explicitly says otherwise, treat it as an engineering document that may still be evolving.

Product specifications must identify the applicable product/SKU and hardware or firmware revision. Draft values must not be presented as released specifications. Before publishing customer-facing specifications, verify them against the current schematic, BOM, firmware, and test evidence.

The integration guides in this repository are intentionally conservative. They do not establish that every described capability is available on every product or firmware revision. Confirm compatibility and protocol details for the exact SKU before production deployment.

## Scope and security

This repository is public and is intended for company-level documentation and customer/developer-facing integration guidance. Product-specific source code, CAD projects, manufacturing files, detailed BOMs, supplier information, credentials, private keys, access tokens, customer-identifying information, and other confidential material must not be committed here.

Product-specific source code, CAD projects, manufacturing files, and release artifacts belong in their respective private or product repositories when those repositories are created.

Do not commit credentials, private keys, access tokens, customer-identifying information, or other secrets.