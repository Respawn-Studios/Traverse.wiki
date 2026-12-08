# Storage analysis, cleanup, and drive tools

Traverse helps you understand disk usage, clean up duplicates, and inspect or format removable drives safely.

![This Mac Overview in Light Mode](images/this-mac-light.png)

## Automatic hover summaries across all drives
Hover over any folder or file on `Macintosh HD` (`Downloads`, `Desktop`, `Documents`, `Applications`, `Library`, `Users`, `/System`) or external drives to view instant size and item counts. Sensitive privacy, credential, and cloud-dataless locations remain strictly excluded.

## Rust Space Analyzer & Duplicate Finder
Open **Go -> Storage Analysis** (or right-click a folder -> **Analyze Storage…**) to launch Traverse's parallel Rust scanner:
- **Interactive Treemap & Multi-Ring Sunburst:** Drill into large folders and compare logical vs. allocated space.
- **Duplicate Finder & Smart Cleanup:** Detect exact byte-for-byte duplicates with fast size + hash verification and review items in the Smart Cleanup tray before moving to Trash.
- **Saved Analyses:** Reopen dated scans across launches and compare what grew without rescanning from scratch.

## Quick Format, First Aid, SMART Health & Benchmarks
- **Go -> Drives** provides device topology, SMART health readings on supported hardware, verified file-based benchmarks, and **Quick Format & First Aid**.
- **This Mac Right-Click Quick Format:** Right-click any external USB drive or mounted disk image in **This Mac** and choose **Quick Format…** to format as APFS, ExFAT, FAT32, or HFS+ (with explicit volume-name confirmation). `Macintosh HD` and internal system drives remain strictly protected and disabled.
- **Drive Protection:** Right-click any external drive -> **Drive -> Drive Protection** to prevent accidental eject, unmount, or formatting.
