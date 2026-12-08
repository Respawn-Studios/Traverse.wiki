# What is new in 0.6.0

Traverse `0.6.0` (build `154`) is a major milestone for native macOS file management, cloud connectivity, code editing, and storage analysis. Signed, notarized installers are available for both **Apple Silicon (`arm64`)** and **Intel (`x86_64`)** Macs running macOS 15 or later.

![Traverse 0.6.0 This Mac Overview](images/this-mac-dark.png)

## 1. Direct Cloud Storage & Universal Transfers

Connect **9 cloud storage providers** directly inside Traverse alongside SFTP and SMB:
- **OAuth Cloud Drives:** Google Drive, Microsoft OneDrive, Dropbox, and pCloud
- **Self-Hosted & Object Storage:** kDrive, Koofr, WebDAV / Nextcloud, Seafile, and S3-compatible buckets

Drag and drop files directly between any two panes (local to cloud, cloud to local, cloud to cloud, or SFTP/SMB to cloud) with zero modal prompts, live status-bar progress, inline cloud rename, Quick Look (`Space`), and direct text editing in Traverse Editor.

## 2. Finder Experience Preset, Miller Columns & Custom Sidebar

![Traverse 0.6.0 Dual-Pane Workspace](images/dual-pane-dark.png)

- **Finder vs. Explorer Preset:** Pick your preferred starting point in Guided Setup or Settings, then customize any individual shortcut or view option freely.
- **Native AppKit Miller Columns:** Switch any pane to `Columns` view for cascading folder columns with a Quick Preview panel and keyboard navigation.
- **Finder Color Tags:** View overlapping colored tag dots on rows, toggle tags from an inline colored-dot bar in the right-click menu, and browse tagged items from the Sidebar Tags section.
- **Customize Sidebar… & Glassy Scrollbar:** Drag and drop categories, assign custom SF Symbols and icon colors, and enjoy a slim translucent overlay sidebar scrollbar that never steals horizontal width.
- **Make Traverse Default:** Register Traverse as your default folder handler (`NSFileViewer`) from Setup or Settings.

## 3. Mini-IDE Editor & 2-Column Git Workbench

![Welcome to Traverse Editor](images/editor-tour-dark.png)

- **Mini-IDE Upgrades:** Live multi-cursor typing and `Option+Click` carets, Git `HEAD` diff gutter bars, code minimap (`Option+M`), inline regex Find Bar, Quick Script Runner & Console, XML/TOML/YAML formatters, and monospace font selection.
- **Welcome to Traverse Editor:** A new 4-page visual walkthrough opens on first Editor launch and can be reopened anytime from **Help -> Show Editor Tour…** or **Settings -> Editor**.
- **2-Column Git Workbench:** Structured status, per-file staging and unstaging, commit/amend, branch create/checkout, stash push/pop, pull, and push.

## 4. Full-Drive Storage Analysis, Duplicates & Quick Format

![Guided Setup Final Screen](images/setup-final-dark.png)

- **All-Drive Hover Summaries & Storage Analysis:** Automatic hover summaries and Storage Analysis now work across all local drives including `Macintosh HD` (`Downloads`, `Desktop`, `Documents`, `Applications`, `Library`, `Users`, `/System`, and external drives) while keeping privacy, credential, and cloud-dataless exclusions strictly protected.
- **Parallel Rust Space Analyzer & Duplicate Finder:** Fast `--analyze-tree` and `--find-duplicates` engine with interactive Treemap, multi-ring Sunburst, and Smart Cleanup tray.
- **Editable Properties (`⌘I`) & Power Batch Rename (`⌘⇧R`):** Edit POSIX permissions, file locks, Finder tags/comments, and Open With defaults; batch-rename with multi-step regex, case, and metadata templates.
- **Guarded Quick Format & First Aid:** Run native `diskutil` First Aid or Quick Format (APFS, ExFAT, FAT32, HFS+) from **Go -> Drives** or by right-clicking external drives and disk images directly in **This Mac** (Macintosh HD and internal disks remain strictly protected).

## 5. Visual Walkthroughs & Polish

![A Quick Look Around Traverse](images/traverse-tour-dark.png)

- Redesigned 4-page **Show Me Around** visual tour accessible from the prominent button at the end of Setup or **Help -> Show Me Around**.
- Centered secondary windows across the app, full-width initial sidebar labels, crisp Dark and Light Mode contrast, and right-click folder/file creation (`New` submenu and left empty margin) even when a Details folder list is full top-to-bottom.
