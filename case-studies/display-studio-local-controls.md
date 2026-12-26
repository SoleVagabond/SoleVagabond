# Display Studio: local-first device control and capability verification

**Status:** AI-assisted home-lab implementation and an isolated discovery prototype, verified in December 2026. Not a public software release or commercial deployment.

## Problem

A mixed collection of consumer televisions and a smart light needed accessible, reliable controls without depending on a separate physical remote for each device. Device families differ in what their local interfaces expose, so the project deliberately distinguishes discovering a device from being able to control it.

## Implementation

- A desktop control panel groups devices by room and exposes applicable power, input, audio, navigation and day/night controls. It uses existing authorized device integrations rather than replacing firmware.
- Local TV control distinguishes verified native panel brightness changes from computer-side display dimming. The latter only affects output from the computer; it does not alter the television panel's backlight.
- A reusable local smart-light integration supports on-demand commands. The interface reports submission timing separately from physical response.
- The separate Discovery Lab prototype uses a deliberately bounded local-network discovery window, does not send control commands, and labels advertisements as unverified. Its Add TV interface shows a pairing plan and per-capability evidence rather than claiming universal compatibility.
- Safety gates preserve limitations, including disabling input switching for a device with a suspected hardware fault. The original working control panel remains isolated from experimental discovery work.

## Verification

| Test | Observed result | Limitation |
| --- | --- | --- |
| TV interoperability | Three real televisions responded through the local control paths. | The spare television's current availability is uncertain; broader compatibility is untested. |
| Smart-light command | One measured command submission took 77 ms; the operator visually confirmed a brightness change. | Submission time is not end-to-end physical response latency. |
| Discovery and Add TV interface | 31 of 31 automated tests passed, covering discovery parsing, bounded mock socket behavior, capability-state separation, actual desktop widget behavior with mocked candidates, invalid adapter input, and retry after failure. | No live discovery or pairing of additional televisions was performed by this prototype. |

## What this demonstrates

The implementation emphasizes device interoperability, privacy-conscious local control, reversible changes, visible limitations and evidence-based testing. It is a self-directed lab project developed with AI-assisted coding under operator direction. No private device identifiers, credentials, account details, local network addresses, screenshots, or unreleased source code are included.
