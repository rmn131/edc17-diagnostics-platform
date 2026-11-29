# EDC17CP44 Infineon TriCore validation notes

The project distinguishes recorded results from assumptions. Public figures below are limited to measurements and checks already present in project evidence.

## Logger verification

Recorded on 20 November 2026:

| Area | Result |
|---|---:|
| Core and transport tests | 40/40 passed |
| Web unit tests | 12/12 passed |
| Web end-to-end tests | 26/26 passed |
| Main application self-test | 27/27 passed |
| Tk GUI, CSV and catalog checks | 17/17 passed |
| Auxiliary modes | 15/15 passed |
| SOI and DID data recovery checks | 31/31 passed |
| Named channel library checks | 13/13 passed |
| Python module compilation | 29/29 passed |
| Visual interaction scenarios | 36/36 passed |
| Completion-audit requirements | 20/20 passed |

Visual verification covered desktop resolutions, channel selection, presets, start/stop/restart, chart modes, pause behavior, time windows, smoothing, PNG export and window lifecycle. The reviewed browser run recorded no console errors.

These were offline software tests using mocks, demo transport and real GUI automation. They do not constitute a new hardware-compatibility certification for every adapter or ECU variant.

## Performance evidence

- Stock UDS memory-window logging: approximately **25–50 Hz** for a typical 20-channel setup.
- Patched in-ECU polling: approximately **38–42 Hz** for a complete 28-channel response.
- Full 4 MB programming session: approximately **349 seconds (~5.8 minutes)**.

Rates depend on adapter behavior, transport conditions, firmware and configuration. Screenshots in this repository were captured in demo mode and should not be interpreted as the source of these performance figures.

## Firmware knowledge-base metrics

A direct read-only database query on 21 November 2026 returned:

- **6,192** function records
- **5,951** decompiled entries
- **12,373** call edges
- **141,382** cross-references

The branch inventory contains **42,229** recorded sites. These metrics describe research coverage, not a claim that every firmware behavior is fully understood.

## Hardware and research boundaries

- OBD flash/RAM readout is implemented and has been exercised on live memory ranges; selective post-write reads have been compared byte-for-byte. The approximately 25-minute full 4 MB read time is a transfer-model estimate, not a claimed measured full-dump benchmark.
- The baseline full-image programming workflow has been exercised on a real ECU.
- The custom raw-CAN ISO-TP path is described as bench-validated; the production transport path is J2534.
- The QEMU Infineon TriCore emulator is operational and has demonstrated strict byte-for-byte PFlash agreement after multi-zone programming. Complete 1:1 behavioral equivalence for every execution path remains in progress.
- Experimental free-zone programming research and counter-related modifications are not presented as completed production features.
- No claim is made that all EDC17 variants or all vehicle configurations are supported.

## Due-diligence evidence

A serious buyer can be provided with a controlled evidence package containing selected test reports, redacted logs, database statistics, demonstrations and handover materials. Sensitive firmware, credentials and customer-specific data are not part of this public repository.
