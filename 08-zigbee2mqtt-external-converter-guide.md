# Zigbee2MQTT External Converter Guide

**Document type:** Integration guide  
**Status:** Based on supplied converter examples and setup notes; validate against the current Zigbee2MQTT release  
**Last reviewed:** 2026-12-08

## Important distinction

The supplied files in the original Home Assistant package are JavaScript external converters for **Zigbee2MQTT**. They are not Home Assistant YAML configuration packages and are not evidence that the devices are included in the official Zigbee2MQTT device database.

The converter code is model-specific. Do not use a converter intended for one device variant with another variant unless its fingerprint and datapoint mapping have been verified.

## What the supplied converters cover

The supplied examples include selected devices with combinations of:

- Presence state
- Distance
- Illuminance
- Motion and presence sensitivity
- Presence timeout and detection-distance settings
- Temperature and humidity
- Selected air-quality values, such as CO2, VOC, and formaldehyde

Not every entity is available on every device. Entity names, datapoints, ranges, and supported controls are model-specific.

## General setup workflow

The supplied quick-start document describes this workflow:

1. Open Zigbee2MQTT settings.
2. Open the developer console.
3. Select the external converters section.
4. Add the JavaScript converter for the exact device variant.
5. Use a descriptive filename ending in .js.
6. Save the converter and follow the Zigbee2MQTT instructions for loading or restarting it.
7. Pair the device and verify that the expected entities appear.

The menu labels and loading behavior may differ between Zigbee2MQTT versions. Follow the documentation for the version actually installed.

## Verify the device fingerprint

Before loading a converter, confirm:

- The device model and hardware revision
- The Zigbee model identifier
- The manufacturer identifier reported by the device
- The converter's datapoint mapping
- The Zigbee2MQTT version and converter API compatibility

A generic model identifier such as TS0601 is not sufficient on its own to identify the correct converter. Different products can share a model identifier while using different manufacturer fingerprints and datapoint mappings.

## Validation checklist

- [ ] Back up the Zigbee2MQTT configuration before changing converters
- [ ] Confirm the exact model and manufacturer fingerprint
- [ ] Confirm the converter is intended for the device's hardware and firmware revision
- [ ] Pair the device after loading the converter
- [ ] Verify every reported entity and its unit
- [ ] Test writable settings and confirm the device accepts changes
- [ ] Check behavior after a coordinator or device restart
- [ ] Record the Zigbee2MQTT version and test result

## Compatibility and support

The supplied materials contain model-specific converter examples, but do not establish compatibility with every Zigbee2MQTT version or coordinator. The converter source itself is not published in this repository. Contact CosmosX with the exact model and firmware version for a compatibility assessment.
