# Technical capabilities

This document describes the implemented product scope at a technical level without publishing source code, firmware images, credentials or sensitive implementation details.

## 1. Diagnostic data logger

### Acquisition

- Windows host application using J2534 adapters.
- Automatic adapter detection; tested configurations include Tactrix OpenPort 2.0 and Scanmatik-family hardware.
- 557-channel metadata catalog with DID/RAM association, data width, scaling, units and conversion formulas.
- Up to 28 channels can be selected in any supported combination.
- Presets and per-profile settings for repeatable measurement sessions.
- ECU-free demo transport for UI evaluation, development and training.

### Visualization and recording

- Live measurement table grouped by functional area.
- Current, minimum and maximum values with units.
- Stacked, single and normalized chart modes.
- Selectable time windows from short transient views to the full retained buffer.
- Smoothing, pause/freeze, channel visibility controls and cursor readouts.
- CSV recording with rotation and throttle-gated recording options.
- PNG chart export and session logs.
- English and Russian display modes.

## 2. High-rate acquisition technology

The stock approach reads ECU memory through UDS memory-window requests. A typical 20-channel configuration reaches approximately 25–50 Hz, depending on the number of windows and transport conditions.

The included acquisition patch moves the polling loop into the ECU:

1. The host writes a selected channel table into ECU RAM.
2. An in-ECU polling engine samples all selected addresses.
3. One response returns the complete channel set.
4. The host decodes, displays and records the packed response.

Recorded performance is approximately **38–42 Hz with 28 channels**, including arbitrary supported channel combinations and RAM/PSPR sources. Changing the table does not require another firmware flash.

The value is not only the headline rate: synchronized multi-channel samples make transient analysis, calibration comparison and event correlation substantially more useful than sequential window polling.

## 3. OBD programming and recovery

The custom flasher implements a complete programming session rather than a write-only utility:

- Pre-flight image and block checksum validation.
- Managed diagnostic-session transition and programming workflow.
- Full-image and zone-oriented writing support.
- Post-write verification and read-back comparison.
- Retry handling for transient session failures.
- Controlled abort and restore/rollback workflows.
- Session logging and explicit final status.

A recorded full 4 MB programming session took approximately **349 seconds**, including the complete session workflow. Full-image programming has been exercised on a real ECU.

Advanced research modes and experimental patches are separate from this baseline claim and are not sold as universally production-ready.

## 4. Reverse-engineering knowledge base

The firmware work provides a reusable map of the target rather than isolated byte patches:

| Asset | Recorded scope |
|---|---:|
| Full firmware image analyzed | 4 MB |
| Cataloged functions | 6,192 |
| Decompiled entries | 5,951 |
| Call-graph edges | 12,373 |
| Cross-references | 141,382 |
| Inventoried branch sites | 42,229 |

The research base also covers:

- Function naming and role classification.
- Direct and indirect call relationships.
- RAM context fields and diagnostic identifiers.
- UDS service and diagnostic-session analysis.
- Flash-writer control flow, block handling and verification logic.
- RTOS task and CAN-related mapping.
- Calibration structures and map-selection mechanisms.
- Reproducible notes, evidence links and correction history.

Exact low-level addresses, credentials and firmware artifacts are withheld from the public showcase.

## 5. Emulation and supporting tools

- QEMU TriCore research environment for offline execution and tracing.
- Diagnostic-protocol test harnesses and firmware-state inspection.
- Bench-validated ISO-TP implementation over raw CAN.
- Live RAM calibration-switching research with reversible state handling.
- Offline image validators, checksum tooling and comparison workflows.

Emulation results are treated as research evidence, not as a blanket substitute for hardware validation.

## Intended buyer use cases

- Continue development of a specialized EDC17CP44 diagnostic product.
- Integrate high-rate acquisition into an existing tuning or telemetry toolchain.
- Acquire a mature starting point for ECU programming and recovery tooling.
- Reuse the reverse-engineering base for additional firmware functions and variants.
- Reduce the time required to build an engineering-grade diagnostic platform from scratch.
