# Editor and storage tools

## A lightweight editor beside your files

Open an eligible local, server or archive document in the native editor. [[Edit and compare text]] walks through checking changes before Save and keeping an edited draft after a conflict.

## Find the space worth investigating

Open Storage Analysis for a folder to see charts, largest items and groupings. Scans enumerate metadata. Logical size and allocated size describe different things; neither promises how much space deletion will free, especially with clones, hard links and snapshots.

A saved result keeps its scan date. Reopening it doesn't start a new scan. Refresh can reuse eligible observations; Scan Every Folder requests complete traversal. Forget removes the analysis, not the files it described.

## Drives, health and benchmarks

Drives groups volumes, health, benchmarks and analysis. Selecting a device doesn't start a write test. SMART values need hardware and enclosure support, so an unavailable reading is never presented as a healthy result.

Live health monitoring is opt-in and limited to supported internal drives. The date and availability of a reading matter. USB bridges, Hackintosh drivers and other hardware can expose different information.

A benchmark needs a writable folder and an explicit Start. It writes and verifies Traverse's own scratch file; Stop and cleanup remain part of the flow. Compare matching completed workloads rather than treating a cached result as raw-disk speed.

In 0.3.0, **Quick Mix** runs separate sequential and 4 KiB random workloads. Open **Measurement details** for timing and block counts. Use the latency chart to see how many operations fell in each range, then compare runs with matching workload, cache and size settings. A gap between the median and the slowest buckets can matter even when the overall rate looks steady.

Formatting, partitioning and physical APFS volume changes are not ordinary available workflows. Use Disk Utility for those tasks. See the [feature guide](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/features.md) for the current limits.
