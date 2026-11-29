# Bosch EDC17CP44 technical capabilities and Infineon TriCore reverse engineering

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

### OBD flash and RAM readout

Using the included firmware read engine, the toolchain can read ECU flash and RAM directly over OBD:

- Selectable address ranges for targeted analysis and post-write verification.
- Coverage of the complete 4 MB PFlash address space, plus supported RAM and PSPR ranges.
- Byte-for-byte comparison of data read back from the ECU against the intended image.
- Reusable host-side cascade for memory extraction rather than a one-off capture.

A full 4 MB read is chunked and transport-bound; the current estimate is approximately **25 minutes**, based on measured transfer timing. This is distinct from the approximately 5.8-minute full programming session.

Advanced research modes and experimental patches are separate from this baseline claim and are not sold as universally production-ready.

## 4. EDC17 Infineon TriCore firmware reverse-engineering knowledge base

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

## 5. Working emulation and supporting tools

The **QEMU Infineon TriCore emulator is operational**, not a mock or a future plan. It already executes the actual ECU firmware and supports:

- Native firmware boot and diagnostic-session execution for the covered scenarios.
- MultiCAN/UDS exchanges and multi-zone flash programming workflows.
- Strict byte-for-byte PFlash comparison after programming; a complete match has been demonstrated.
- STM/SRC interrupt modeling, scheduler execution and firmware-state tracing.
- Diagnostic-protocol harnesses and repeatable offline analysis.

Full **1:1 ECU behavioral equivalence is not yet complete**. Selected finalization and scheduler paths still require correction, and emulator results are not treated as a blanket substitute for hardware validation. The working emulator is already useful engineering infrastructure while that remaining fidelity work continues.

Supporting technology also includes a bench-validated ISO-TP implementation over raw CAN, reversible RAM calibration-switching research, offline image validators, checksum tooling and comparison workflows.

## Intended buyer use cases

- Continue development of a specialized EDC17CP44 diagnostic product.
- Integrate high-rate acquisition into an existing tuning or telemetry toolchain.
- Acquire a mature starting point for ECU programming and recovery tooling.
- Reuse the reverse-engineering base for additional firmware functions and variants.
- Reduce the time required to build an engineering-grade diagnostic platform from scratch.
