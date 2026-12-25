# Connected systems lab: recovery, interoperability and operations

**Status:** self-directed, AI-assisted home-lab project; functional integrations and bounded diagnostics verified in December 2026. Ongoing device recovery and multi-agent coordination are not complete.

## Problem

A group of independently configured Windows, Linux and connected consumer devices had inconsistent controls and reliability. Several device interfaces were inaccessible, file copies were repeatedly interrupted, and background processes competed for limited resources. The goal was to recover useful functions without replacing working equipment or deploying unnecessary always-on software.

## Design and implementation

- **Device interoperability:** authenticated local-network controls for two Vizio televisions and an LG webOS television, using each device family's appropriate protocol. Reused the existing Vizio CLI instead of replacing it, and installed a separate minimal LG client.
- **Usable controls:** a small desktop remote with input selection, directional controls, settings, volume, keyboard shortcuts and visible command status. It delegates to the local Linux toolbox and runs only when opened. No new persistent remote-control service or public endpoint.
- **Fault isolation:** compared matching TV models and firmware, distinguished input visibility, HDMI negotiation, CEC and startup behavior, and separated a failed physical remote from an accessible network interface.
- **Resilient transfer:** replaced an unreliable all-at-once file copy with an exclusive, resume-aware worker. It uses bounded chunks, verifies the destination length before advancing, preserves previously verified files and reports actual measured progress. Authentication, file contents and local addresses are intentionally omitted.
- **Standalone Linux appliance:** added a terminal-first launcher for the existing Raspberry Pi toolbox, including health checks, storage and file inspection, repair references and device-control help. Maintained existing network and service configurations without introducing additional always-on daemons.
- **Windows diagnostics:** measured disk, CPU, memory and startup behavior; identified an obsolete background application generating sustained I/O; disabled its two startup triggers while preserving the source and data. Ran a controlled memory/CPU workload and installed a verified signed Python runtime alongside an incomplete older installation.

## Verification and limitations

| Area | Observed result | Boundary |
| --- | --- | --- |
| Local TV control | Pairing survived reconnect; input switching and on-screen settings confirmed by the operator. | Some native picture settings are read-only or reject direct writes. No hardware fault diagnosis is claimed. |
| Transfer reliability | Multiple files completed after the resumable worker was introduced; progress was based on bytes actually transferred. | Destination length verification is not interchangeable with end-to-end checksum verification. Overall transfer was still in progress at the recording date. |
| Linux appliance | Existing services remained operational; terminal launcher and selected read-only commands passed smoke tests. | Voice agents and multi-machine orchestration remain separate work. |
| Laptop diagnostics | Short two-thread in-memory workload completed without a new firmware throttling event; storage activity remained low during the test. | This is not a full sustained-load or thermal certification; a real temperature sensor was unavailable. |

## What this demonstrates

The work emphasizes troubleshooting by evidence: reproduce the fault, separate observed facts from assumptions, make a narrowly scoped and reversible change, confirm the result, and document what remains unproven. The implementation was assisted by AI coding and research tools; the operator defined the workflows, tested behavior on the actual equipment, and directed changes and recovery decisions.

This is a local personal lab, not a production deployment or commercial client engagement. Private credentials, device identifiers, network addresses, personal data and local file contents are not published.
