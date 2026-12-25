# Connected systems lab: recovery, interoperability and operations

**Status:** self-directed, AI-assisted home-lab project; functional integrations and bounded diagnostics verified in December 2026. Ongoing device recovery and multi-agent coordination are not complete.

## Problem

A group of independently configured Windows, Linux and connected consumer devices had inconsistent controls and reliability. Several device interfaces were inaccessible, file copies were repeatedly interrupted, and background processes competed for limited resources. The goal was to recover useful functions without replacing working equipment or deploying unnecessary always-on software.

## Design and implementation

- **Device interoperability:** authenticated local-network controls for two Vizio televisions and an LG webOS television, using each device family's appropriate protocol. Reused the existing Vizio CLI instead of replacing it, and installed a separate minimal LG client.
- **Usable controls:** a small desktop remote with input selection, directional controls, settings, volume, keyboard shortcuts and visible command status. It delegates to the local Linux toolbox and runs only when opened. No new persistent remote-control service or public endpoint.
- **Network transition:** moved the LG from wired Ethernet to Wi-Fi; found the new address through targeted local discovery, verified the same device model and wireless hardware identity, and restored the existing remote pairing without re-enrollment.
- **Fault isolation:** compared matching TV models and firmware, distinguished input visibility, HDMI negotiation, CEC and startup behavior, and separated a failed physical remote from an accessible network interface.
- **Resilient transfer:** replaced an unreliable all-at-once file copy with an exclusive, resume-aware worker. It uses bounded chunks, verifies the destination length before advancing, preserves previously verified files and reports actual measured progress. Authentication, file contents and local addresses are intentionally omitted.
- **Standalone Linux appliance:** added a terminal-first launcher for the existing Raspberry Pi toolbox, including health checks, storage and file inspection, repair references and device-control help. Maintained existing network and service configurations without introducing additional always-on daemons.
- **Backup validation:** created two encrypted incremental snapshots of an allowlisted toolbox, ran a complete repository integrity check, restored all 16 selected files into an isolated directory, and confirmed byte-for-byte equality. Then copied the encrypted repository to a separate machine, validated all repository file hashes, and independently restored and verified all 16 allowlisted files from the copied encrypted repository. A refreshed copy of the repository containing three snapshots also passed full integrity and restoration checks.
- **Windows diagnostics:** measured disk, CPU, memory and startup behavior; identified an obsolete background application generating sustained I/O; disabled its two startup triggers while preserving the source and data. Ran a controlled memory/CPU workload and installed a verified signed Python runtime alongside an incomplete older installation.

## Verification and limitations

| Area | Observed result | Boundary |
| --- | --- | --- |
| Local TV control | Pairing survived reconnect; input switching and on-screen settings confirmed by the operator. | Some native picture settings are read-only or reject direct writes. No hardware fault diagnosis is claimed. |
| Transfer reliability | All seven transfer batches completed: 36 files totaling 3.08 GB, with destination lengths verified. | Subsequent sampled readback exposed unexpected zero-filled data despite matching lengths. The fault is not yet isolated to storage versus the transfer/readback path, and application-level use is not verified. |
| Linux appliance | Existing services remained operational; terminal launcher, health history, device map, and backup-readiness commands passed smoke tests. | Voice agents and multi-machine orchestration remain separate work. |
| Backup and restoration | Both incremental snapshots passed integrity checks; all 16 designated files were restored and compared successfully. Both off-device repository copies matched their source hashes and independently passed recovery tests; all 16 files matched. | The recovery password must still be stored securely and independently for disaster recovery. |
| Wireless transition | The existing LG remote worked after switching to Wi-Fi and updating its verified address. | No public network access was enabled. |
| Laptop diagnostics | Short two-thread in-memory workload completed without a new firmware throttling event; storage activity remained low during the test. | This is not a full sustained-load or thermal certification; a real temperature sensor was unavailable. |

## What this demonstrates

The work emphasizes troubleshooting by evidence: reproduce the fault, separate observed facts from assumptions, make a narrowly scoped and reversible change, confirm the result, and document what remains unproven. The implementation was assisted by AI coding and research tools; the operator defined the workflows, tested behavior on the actual equipment, and directed changes and recovery decisions.

This is a local personal lab, not a production deployment or commercial client engagement. Private credentials, device identifiers, network addresses, personal data and local file contents are not published.
