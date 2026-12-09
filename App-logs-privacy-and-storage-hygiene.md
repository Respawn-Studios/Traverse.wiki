# App Logs, Privacy, and Storage Hygiene

Traverse is designed to give you clear, actionable diagnostics when something goes wrong while keeping your data local, redacted by default, and automatically bounded in size.

## Operational App Logs v2

Open **Help -> App Logs** (or **Settings -> General -> App logs -> Open App Logs…**) to inspect live operational activity alongside technical checkpoints.

### Key Capabilities
- **Continuous Operational Breadcrumbs:** Records app lifecycle events, navigation, tab/pane actions, file operations, cloud/server errors, and function names (`sourceFunction`) in rolling daily JSONL files under Traverse's cache directory (`app-logs-v2/`).
- **Opt-Out by Default:** Enabled out of the box so crashes can be traced without reproducing them first; switch off anytime in **Settings -> General -> App logs**.
- **Automatic Expiration & Rolling Cap:** Choose **1 day**, **3 days** (default), or **7 days** auto-deletion. Total disk usage is strictly capped at **16 MiB**, deleting oldest daily files first.
- **Live Filtering & Search:** Filter by category (`Lifecycle`, `Navigation`, `Split Pane`, `Tabs`, `File Ops`, `Cloud`, `Network`, `Search`, `Tags`, `Theme`, `Drives`, `Storage`, and more), minimum severity level, or free-text search.

### Privacy Redaction Modes
Configure redaction in **Settings -> General -> App logs -> Privacy redaction**:

| Mode | What Gets Masked |
| --- | --- |
| **Strict (Recommended)** | Masks your macOS username, full name, `/Users/<user>` home path, remote host URLs, emails, IPv4 addresses, secret keys, and personal file/folder names. |
| **Balanced** | Masks your macOS username, full name, home path, remote host URLs, emails, IPv4 addresses, and secret keys while keeping folder and file basenames. |
| **Off (Local Only)** | Keeps full local details on your Mac. Always review before sharing. |

File contents, passwords, and OAuth tokens are never written to App Logs.

## Automatic Redacted Crash Report Breadcrumbs

When Traverse captures a local crash and you open **Help -> Crash Reports & Feedback**:
- Traverse keeps the native crash capture unchanged (`CrashReport.text()`).
- In the editable review document, Traverse automatically appends a bounded **Recent App Activity (Redacted)** section containing up to 40 recent pre-crash breadcrumbs redacted under your chosen privacy mode.
- Toggle **Include Recent Activity Logs** directly in the Crash Reports window to add or strip that section immediately before copying, saving, or opening a GitHub draft.
- Nothing is ever uploaded automatically.

## Automatic Storage Hygiene

Traverse runs a lightweight, non-blocking storage sweep shortly after launch and a fast sweep on quit to prevent cache bloat. You can also run it on demand in **Settings -> General -> Folder summaries and storage -> Clean Temporary Caches Now** or inspect every storage root via **Inspect Traverse Storage…**.

| Storage Area | Automatic Maintenance Policy |
| --- | --- |
| **Sparkle Update Packages** | Removes finished `.dmg`, `.zip`, and installer archives in `org.sparkle-project.Sparkle/PersistentDownloads/` once updated or older than 2 hours. |
| **Cloud Preview & Transfer Cache** | Cleans completed/orphaned transfer spools and closed editor drafts automatically; enforces a **7-day TTL** and **256 MiB** LRU cap on Quick Look previews. |
| **Storage Analysis Sessions** | Retries locked discard handoffs and sweeps abandoned, unlocked `session-*` SQLite directories older than 24 hours. |
| **Git Review Temp Checkouts** | Cleans temporary `git-read-*` checkouts older than 2 hours. |
| **Per-File Open With Preferences** | Prunes dead entries whose local files no longer exist (preserving paths on currently unmounted external drives) and enforces a 512-entry cap. |
| **Sidebar Custom Icons** | Prunes unreferenced custom icon image files in `sidebar-icons/`. |
| **Operational App Logs** | Deletes expired daily JSONL files (1/3/7d) and enforces the 16 MiB cap. |
