# What is new in Traverse 0.6.1

> Note: Traverse `0.6.1` is currently in local Preview testing ahead of its signed public release.

Traverse `0.6.1` polishes the visual theme system across every surface, expands Default Folder App integration to Desktop double-clicks, completes Finder Color Tags, upgrades Properties headers, recreates App Logs with automatic redacted crash breadcrumbs, and adds unified background storage maintenance.

## Highlights

### 1. Live Theme Studio & Complete Surface Integration
- Customize Solid and Liquid Glass themes globally or per section (Title & Tabs, Navigation Bar, Sidebar, File Canvas, Status Bar, Editor Chrome, Cards & Popovers) with independent Liquid Glass transparency sliders and an automatic WCAG AA readability guard.
- Switching presets now preserves your Solid vs. Liquid Glass choice and section layout (with an explicit **Full Preset Reset** option when you want to reset layout too).
- Choose your Appearance and Theme Preset right in **Initial Setup**, and see live dynamic theme previews across Onboarding, Settings, Traverse Tour, Editor Tour, and Sidebar Customization.
- Unified Details table headers, top-right corner views, leading gutter fills, tab strips, address/search fields, hover cards, and remote/archive tables under the active theme.
- Learn more: [[Themes and customization]].

### 2. Default Folder App (`NSFileViewer`) & Desktop Double-Click Routing
- Unified `ExternalFileViewerRouter` handles Show in Finder actions (opening and selecting target files cleanly) and optionally opens Desktop folders, mounted drives, and aliases on double-click (hold `Option` while double-clicking to open in Finder).
- Added separate **Restore Previous** and **Restore Finder** buttons plus a running-browser notice reminding you to quit (`Cmd+Q`) and reopen already-running browsers such as Chrome or Safari so macOS refreshes their cached `NSFileViewer`.
- Learn more: [[Default folder app and Finder tags]].

### 3. Finder Color Tags & Prominent Properties Header
- Global Spotlight tag searches now include hidden tagged folders (such as `.codex`) when **Show Hidden Files** is enabled, while keeping sensitive paths like `.ssh` excluded.
- Tagged folders automatically tint their folder icon with their primary Finder tag color across Details, List, Icons, and Miller Columns views (toggleable in Settings -> Appearance -> File List).
- The **Properties** window (`⌘I`) now shows the file or folder's native icon, bold display name, kind, and parent location prominently at the top and in the window title bar, alongside per-file and global Open With controls.
- Fixed macOS `Icon\r` display-name alignment across file lists, tabs, and Properties.

### 4. Operational App Logs v2 & Automatic Redacted Crash Breadcrumbs
- Recreated App Logs with rolling daily JSONL files (1/3/7-day expiration defaulting to 3 days, 16 MiB cap, opt-out enabled by default) and Strict/Balanced/Off privacy redaction.
- Crash Reports & Feedback now automatically appends recent redacted pre-crash breadcrumbs to the editable report with a live **Include Recent Activity Logs** toggle.
- Learn more: [[App logs, privacy, and storage hygiene]].

### 5. Unified Automatic Storage Hygiene
- Automatic launch, shutdown, and manual (**Clean Temporary Caches Now**) cleanup for finished Sparkle update packages, cloud Quick Look/transfer/draft caches, orphaned Storage Analysis sessions, stale Git review checkouts, dead `OpenWithPreferences` entries, orphaned custom sidebar icons, and expired operational logs.
- Fixed in-session staged cloud transfer and draft leaks across OneDrive, Dropbox, pCloud, and Traverse Editor.
