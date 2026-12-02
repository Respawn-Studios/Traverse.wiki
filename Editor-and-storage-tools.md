# Editor and storage tools

## A lightweight editor beside your files

Open an eligible local, server or archive document in the native editor. [[Edit and compare text]] walks through checking changes before Save and keeping an edited draft after a conflict.

## Find the space worth investigating

Open Storage Analysis for a folder to see charts, largest items and groupings. Scans enumerate metadata. Logical size counts the bytes in each item. Allocated size reflects the storage assigned to those items. Clones, hard links and snapshots can keep that storage in use after a deletion.

A saved result keeps its scan date. Reopen it to review those results. Choose **Refresh** to update it using eligible previous observations, or **Scan Every Folder** for a full scan. **Forget** removes the saved result from Traverse's list.

## Compare saved scans

After a compatible **Refresh** of a folder with saved results, look under
**Overview → Change Since Previous Scan**. Use
**Increases** or **Decreases** to see what accounts for the change. Expand
**Show Changes** on a folder for its recorded children. **Copy Changes** and
**Copy Breakdown** use saved results, so they do not start another scan.

In **Largest Files**, use a type or filename filter and **Minimum Size**
to focus on what is consuming space. Minimum Size uses the active Logical
or Allocated column. Files with unknown sizes are counted separately.

## Drives, health and benchmarks

Drives groups volumes, health, benchmarks and analysis. Selecting a device doesn't start a write test. SMART values need hardware and enclosure support, so an unavailable reading is never presented as a healthy result.

Live health monitoring is opt-in and limited to supported internal drives. The date and availability of a reading matter. USB bridges, Hackintosh drivers and other hardware can expose different information.

A benchmark needs a writable folder. When you start it, Traverse writes and verifies a scratch file of its own. You can stop a run and follow its cleanup in the same window.

## Compare two Quick Mix runs

1. In **Drives → Benchmarks**, select a writable location on the drive. Choose **Quick Mix** to run sequential and 4 KiB random workloads together.
2. Read sequential runs in MB/s and 4 KiB random runs in IOPS. Open **Measurement details** for both rates, timing and block counts. Look at the latency chart to see how often individual file operations took longer, even when the average rate looked steady.
3. Run the same workload again with matching cache and size settings. Use **Compare Quick Mix with** to choose the earlier completed run and review the two workloads side by side.
4. Use **Copy Results → Comparison table** to paste matched rates and P95 latency into a spreadsheet. **Repeat Benchmark** starts from the selected result’s settings.

For one run or Quick Mix pair, choose its **metrics table** under **Copy Results**. Each write and read phase gets its own row. An interrupted run leaves unfinished rates blank.

Formatting, partitioning and physical APFS volume changes are not ordinary available workflows. Use Disk Utility for those tasks. See the [feature guide](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/features.md) for the current limits.
