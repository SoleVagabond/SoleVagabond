# Connected systems lab: recovery, interoperability and operations

**Status:** self-directed, AI-assisted home-lab project; functional integrations and bounded diagnostics verified in December 2026. Ongoing device recovery and multi-agent coordination are not complete.

## Problem

A group of independently configured Windows, Linux and connected consumer devices had inconsistent controls and reliability. Several device interfaces were inaccessible, file copies were repeatedly interrupted, and background processes competed for limited resources. The goal was to recover useful functions without replacing working equipment or deploying unnecessary always-on software.

## Design and implementation

- **Device interoperability:** authenticated local-network controls for two Vizio televisions and an LG webOS television, using each device family's appropriate protocol. Reused the existing Vizio CLI instead of replacing it, and installed a separate minimal LG client.
- **Usable controls:** a small desktop remote with input selection, directional controls, settings, volume, keyboard shortcuts and visible command status. It delegates to the local Linux toolbox and runs only when opened. No new persistent remote-control service or public endpoint.
- **Network transition:** moved the LG from wired Ethernet to Wi-Fi; found the new address through targeted local discovery, verified the same device model and wireless hardware identity, and restored the existing remote pairing without re-enrollment.
- **Fault isolation:** compared matching TV models and firmware, distinguished input visibility, HDMI negotiation, CEC and startup behavior, and separated a failed physical remote from an accessible network interface.
- **Resilient transfer and storage fault isolation:** replaced an unreliable all-at-once copy with an exclusive, resume-aware worker. Length-only verification initially missed zero-filled data. Reproduced the failure using two bounded direct write-through tests in the same reader; Windows reported repeated storage-controller errors on the original medium. A replacement medium passed the same test, was partitioned for application and console storage, and received 160 files using per-file SHA-256 verification after writing. Authentication, file contents and local addresses are intentionally omitted.
- **Standalone Linux appliance:** added a terminal-first launcher for the existing Raspberry Pi toolbox, including health checks, storage and file inspection, repair references and device-control help. Maintained existing network and service configurations without introducing additional always-on daemons.
- **Backup validation:** created two encrypted incremental snapshots of an allowlisted toolbox, ran a complete repository integrity check, restored all 16 selected files into an isolated directory, and confirmed byte-for-byte equality. Then copied the encrypted repository to a separate machine, validated all repository file hashes, and independently restored and verified all 16 allowlisted files from the copied encrypted repository. A refreshed copy of the repository containing three snapshots also passed full integrity and restoration checks.
- **Windows diagnostics:** measured disk, CPU, memory and startup behavior; identified an obsolete background application generating sustained I/O; disabled its two startup triggers while preserving the source and data. Ran a controlled memory/CPU workload and installed a verified signed Python runtime alongside an incomplete older installation.
- **Local media operations:** connected a request interface to separate library managers and an authenticated download client over private local routes. Registered 16 of 17 existing library titles using verified provider identities without changing original media sizes or timestamps. Kept external indexers and automated source acquisition disconnected.
- **Tested ingestion and local catalog:** verified a portable HTTP downloader against a self-generated, silent test clip, then exercised an isolated importer with a dry run, completion metadata, move, media inspection, SHA-256 comparison and duplicate prevention. Separately configured an existing local animation catalog with local library roots and automatic scans; its acquisition options remain disabled.

## Verification and limitations

| Area | Observed result | Boundary |
| --- | --- | --- |
| Local TV control | Pairing survived reconnect; input switching and on-screen settings confirmed by the operator. | Some native picture settings are read-only or reject direct writes. No hardware fault diagnosis is claimed. |
| Transfer reliability and recovery | A 6 MiB direct write-through test failed twice on the original medium, with seven controller errors in the second attempt; the replacement passed. On the replacement, all 124 application files and 36 existing game-backup files matched source SHA-256 hashes (about 3.2 GB total), with no new storage-controller errors during the copy. | The original medium may have a card-specific or contact fault; permanent hardware failure is not established. Full-capacity validation, independent remount and console application-level operation are still pending. |
| Linux appliance | Existing services remained operational; terminal launcher, health history, device map, and backup-readiness commands passed smoke tests. | Voice agents and multi-machine orchestration remain separate work. |
| Backup and restoration | Both incremental snapshots passed integrity checks; all 16 designated files were restored and compared successfully. Both off-device repository copies matched their source hashes and independently passed recovery tests; all 16 files matched. | The recovery password must still be stored securely and independently for disaster recovery. |
| Wireless transition | The existing LG remote worked after switching to Wi-Fi and updating its verified address. | No public network access was enabled. |
| Laptop diagnostics | Short two-thread in-memory workload completed without a new firmware throttling event; storage activity remained low during the test. | This is not a full sustained-load or thermal certification; a real temperature sensor was unavailable. |
| Local request and library integration | A real season request reached its intended manager without acquisition; 16 of 17 existing titles registered and six existing media files recognized. Original sizes and timestamps were unchanged. | External indexers and automated source acquisition were not enabled or validated. |
| Download and ingestion | A self-generated test clip passed download hash verification and isolated import; media inspection confirmed a one-second video, matching SHA-256, and a second run produced no duplicate. Eleven earlier importer unit tests passed. | Synthetic test only; original libraries remained untouched, and the fixture was removed. |
| Local catalog | Existing application started locally with HTTP 200; database integrity quick-check passed and automatic local-library scanning was configured. | Acquisition remained disabled; no new content was obtained and existing accounts were unchanged. |

## What this demonstrates

The work emphasizes troubleshooting by evidence: reproduce the fault, separate observed facts from assumptions, make a narrowly scoped and reversible change, confirm the result, and document what remains unproven. The implementation was assisted by AI coding and research tools; the operator defined the workflows, tested behavior on the actual equipment, and directed changes and recovery decisions.

This is a local personal lab, not a production deployment or commercial client engagement. Private credentials, device identifiers, network addresses, personal data and local file contents are not published.

For help with a similar workflow, see the [file or backup automation service on Contra](https://contra.com/s/rR3Y2AUR-fix-one-repetitive-file-or-backup-task).
