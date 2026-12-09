# Default Folder App and Finder Color Tags

## Making Traverse Your Default Folder App

Open **Settings -> General -> Default Folder App** and click **Make Traverse Default** (or **Make Traverse Preview Default** in Preview builds).

### What It Routes
- **"Show in Finder" and folder links from other apps:** Traverse registers macOS's `NSFileViewer` preference and uses `ExternalFileViewerRouter` to open folders and highlight target files directly in a tab (even from a cold launch).
- **Desktop Folder & Drive Double-Clicks (Optional):** Turn on **Open Desktop folders and drives on double-click** and grant macOS **Accessibility** permission when prompted. Double-clicking folders, mounted drives, and folder aliases on your Desktop opens them in Traverse while leaving apps, documents, widgets, and inline renames to macOS.
  - **Hold `Option` while double-clicking** any Desktop folder or drive to open it in Finder instead.
  - **Launch Traverse at Login:** Optional toggle so Desktop double-click routing works immediately after signing in. Closing the last Traverse window keeps it ready in the background until you press `Cmd+Q`.

### Important Note About Already-Open Browsers (Chrome, Safari, Firefox)
macOS caches the default folder app (`NSFileViewer`) inside each running application for the lifetime of that process. If Chrome, Safari, Firefox, Brave, Arc, or Edge was already open before you changed your default folder app:

1. Quit that browser completely (`Cmd+Q`).
2. Reopen the browser.
3. Click **Show in Finder** on a download again; it will now open and select the file in Traverse.

Traverse detects running browsers right inside **Settings -> General -> Default Folder App** and shows a reminder banner whenever a restart is needed.

### Restoring Finder or Your Previous App
- **Restore Previous:** Reverts `NSFileViewer` to whichever app was saved before Traverse.
- **Restore Finder:** Shown separately whenever your saved previous app is not Finder (for example, when switching between Traverse Public and Traverse Preview), giving you a one-click return to Finder.
- Before uninstalling Traverse, click **Restore Finder** or run `defaults delete -g NSFileViewer` in Terminal.

---

## Finder Color Tags

Traverse reads and writes native macOS Finder tags (`com.apple.metadata:_kMDItemUserTags`), so every tag stays 100% compatible with Finder and Spotlight.

### Attaching and Creating Tags
- **Right-Click Context Menu:** Click any colored dot in the inline Finder-style tag bar to toggle standard tags (`Red`, `Orange`, `Yellow`, `Green`, `Blue`, `Purple`, `Gray`), or choose **Tags…** to create custom named tags with any color.
- **Properties (`⌘I`):** View, add, or remove standard and custom tags directly inside the Properties window.

### Tag-Tinted Folder Icons
By default, tagged folders automatically take the color of their primary Finder tag across **Details**, **List**, **Icons**, and **Miller Columns** views, matching macOS Finder. You can toggle this anytime in **Settings -> Appearance -> File List -> Tint folder icons with primary tag color**.

### Global Tag Search (Including Hidden Folders)
Clicking any tag in the sidebar runs a global Spotlight tag search across your Mac:
- When **Show Hidden Files** (`⌘⇧.`) is turned off, dotfiles and hidden folders are filtered out.
- When **Show Hidden Files** is turned on, hidden tagged folders such as `.codex` appear in global tag results immediately (toggling Show Hidden Files while viewing a tag refreshes results automatically).
- Sensitive credential directories (such as `.ssh`, `.gnupg`, and `.aws`) always remain excluded by Traverse's privacy policy.
