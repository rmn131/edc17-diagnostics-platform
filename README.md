<div align="center">

# EDC17CP44 Diagnostics Platform

**Bosch EDC17 TriCore reverse engineering · Fast J2534 logger · OBD flash/RAM read+write · TriCore QEMU emulator**

**Bosch EDC17CP44 reverse engineering on the Infineon TriCore processor**, fast data logger, OBD flash/RAM readout, full-image programming and a working TriCore emulator — a privately developed Windows toolchain backed by a substantial reverse-engineering knowledge base.

![Platform](https://img.shields.io/badge/platform-Windows-0078D4)
![Interface](https://img.shields.io/badge/interface-J2534-0A7E8C)
![Target](https://img.shields.io/badge/ECU-EDC17CP44-222222)
[![Availability](https://img.shields.io/badge/commercial-licensing%20%2F%20acquisition-166534)](../../issues/new?template=acquisition.yml)
[![Project page](https://img.shields.io/badge/project-page-55b3ff)](https://rmn131.github.io/edc17-diagnostics-platform/)

</div>

![EDC17 Diagnostics Platform](docs/assets/cover.png)

## Available for commercial licensing or acquisition

This repository is a **technical showcase, not a source-code release**. The project is offered to a buyer or commercial partner who wants to continue development, integrate the technology, or acquire the complete toolchain.

**Direct contact: Telegram [@rmn131](https://t.me/rmn131).** You can also [open an acquisition issue](../../issues/new?template=acquisition.yml); because issues are public, leave only a preferred private contact channel.

## What has been built

| Component | Delivered capability |
|---|---|
| **Fast data logger** | 557-channel catalog; up to 28 simultaneous live channels; English/Russian web UI; presets; now/min/max measurements; stacked and normalized charts; cursor readouts; pause/freeze; CSV with rotation; PNG export; ECU-free demo mode |
| **High-rate acquisition patch** | In-ECU polling engine returns all 28 selected channels in one response; channel table can be updated in RAM without another flash |
| **OBD flash/RAM readout** | Custom read engine extracts ECU flash and RAM over OBD, from selective windows to the full 4 MB PFlash address range; supports byte-for-byte post-write comparison |
| **Full-image OBD flasher** | Write, verify, read-back, restore and rollback workflows; pre-flight checksum validation; session retries; controlled abort |
| **Infineon TriCore reverse-engineering base** | Full 4 MB EDC17 firmware map; 6,192 cataloged functions; 5,951 decompiled entries; call graph, cross-references, branch semantics, named-function database, UDS and flash-protocol analysis |
| **Working QEMU TriCore emulator** | Executes the actual ECU firmware, native diagnostic/CAN exchanges and multi-zone flash workflows; supports strict PFlash comparison, RTOS tracing and offline validation. Complete 1:1 hardware equivalence for every execution path is still being closed |

**Key differentiator: OBD read + write.** With the included read engine installed, the same J2534 OBD connection can program the ECU and extract flash/RAM — from selected verification windows to the full 4 MB PFlash range — without opening the ECU or switching to bench/boot equipment.

## Performance and scale

| Metric | Recorded result |
|---|---:|
| Logger channel catalog | **557 channels** |
| Simultaneous live channels | **28** |
| Stock polling, typical 20-channel set | **~25–50 Hz** |
| Patched polling, full 28-channel response | **~38–42 Hz** |
| Full 4 MB programming session | **~349 seconds (~5.8 min)** |
| OBD read coverage | **Flash + RAM; full 4 MB PFlash range** |
| Firmware functions cataloged | **6,192** |
| Decompiled function entries | **5,951** |
| Call-graph edges / cross-references | **12,373 / 141,382** |
| Branch sites inventoried | **42,229** |

Performance figures are recorded measurements, not guarantees for every adapter, vehicle, firmware variant or channel mix. Demo screenshots illustrate the UI; they are not performance benchmarks.

## Product preview

### Live measurements and channel catalog

![Live measurements and channel catalog](docs/assets/logger-measurements.png)

The main workspace combines channel discovery, presets, live values, units, min/max tracking and session state. The current set can contain any supported mix of up to 28 channels.

### Full-width engineering charts

![Full-width stacked charts](docs/assets/logger-charts.png)

Stacked and normalized views, selectable time windows, smoothing, pause/freeze, channel isolation, cursor values and PNG export support both road-log review and detailed calibration work.

### Integrated chart workspace

![Integrated chart workspace](docs/assets/logger-workspace.png)

Charts can remain integrated with the measurement view or be opened separately, depending on the analysis workflow.

## Engineering depth

The project is more than a front end:

- J2534 adapter support with automatic detection, including Tactrix OpenPort 2.0 and Scanmatik-family devices.
- DID-to-RAM channel metadata with scaling, units and conversion formulas.
- Vendor flash protocol analyzed end to end, complemented by a custom programming workflow.
- Bench-validated ISO-TP transport over raw CAN, separate from the production J2534 path.
- A reusable research base rather than a collection of one-off patches.

**The emulator is already operational.** It runs the real firmware, supports native diagnostic/CAN exchanges and multi-zone programming, and has demonstrated a strict byte-for-byte PFlash match. The remaining work is complete 1:1 fidelity for selected finalization and scheduler paths — not bringing up an emulator from scratch.

See [Capabilities](docs/CAPABILITIES.md) and [Validation notes](docs/VALIDATION.md) for the detailed, qualified status.

## Validation status

Recorded offline verification includes logger core/transport tests, web unit and end-to-end tests, GUI/CSV/catalog checks, compile checks and **36/36 visual interaction scenarios**. The full-image programming workflow has also been exercised on a real ECU.

Research modules and experimental firmware modifications are **not represented as production-ready**. Exact validation evidence and scope are available for technical due diligence under an appropriate agreement.

## Commercial offer

Depending on the agreement, the transfer can include:

- Logger application, channel database and high-rate acquisition technology
- OBD flasher and recovery workflows
- Reverse-engineering databases, analysis artifacts and emulator work
- Technical documentation and a structured handover

Source code, firmware images, low-level credentials and sensitive research artifacts are intentionally excluded from this public repository.

**Commercial terms, scope and price are discussed privately: Telegram [@rmn131](https://t.me/rmn131).** See [Acquisition and due diligence](docs/ACQUISITION.md).

---

Independent project. Bosch, EDC17, vehicle brands and adapter names belong to their respective owners; no affiliation or endorsement is implied. Use diagnostic and programming tools only on systems you own or are explicitly authorized to service.
