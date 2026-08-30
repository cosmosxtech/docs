# On-device Perception

This document describes the on-device perception layer in CosmosX Tech systems: what is sensed, where the processing happens, and why keeping it local matters.

## Scope

On-device perception means extracting useful information from sensors **on the device itself**, rather than streaming raw data to a remote server for every decision.

In practice this includes:

- mmWave radar sensing (24 GHz, 60 GHz)
- Presence, motion, and basic activity inference
- Signal processing and feature extraction on the edge device
- Local event generation and control decisions

The goal is not to eliminate servers, but to make the **critical sensing and control loop** local, reliable, and low-latency.

## Why on-device

| Concern | Cloud-dependent | On-device / local-first |
| --- | --- | --- |
| Latency | Round-trip delay | Near real-time |
| Privacy | Raw data leaves site | Data stays local by default |
| Reliability | Depends on network | Works without internet |
| Bandwidth | Continuous streams | Only events/summaries sent |
| Power | Always-on radio | Can optimize duty cycle |

For presence and occupancy use cases, these differences are decisive: a light, alarm, or automation should respond instantly and keep working during an outage.

## Architecture (high level)
