# Work with synced cloud storage

This walkthrough is for public Traverse 0.5.0. macOS or an installed
provider app owns the account session, sync and offline availability.

## Open a synced drive or folder

1. Open **This Mac** and click **+** next to **Network Storage**. You can also
   choose **Go → Connections → Add Network Connection…**.
2. Choose **iCloud Drive** to open your Mac's iCloud Drive for the session.
   If it needs a folder choice, select its root. For Google Drive, OneDrive, Dropbox or
   Box, choose the matching synced-folder option and select its top-level
   folder. Choose **Google Drive Mirror** for a local My Drive directory
   configured in Google Drive for desktop.
3. For another sync app, use its entry if offered, or choose **Custom
   Synced Folder**. Traverse's picker can browse folders your account can
   access. **Use System Picker…** hands the folder choice to macOS.
4. Choose **Remember folder access** when you want a named entry under
   **Locations** and **This Mac → Network Storage** that stays available
   after closing the tab. Use its context menu to open a new tab, rename or
   remove the shortcut. **Settings → Permissions** manages remembered folder
   access. Your provider's files remain in place when you remove a shortcut.

Right-click **Locations → Open Cloud Folder…** when you want to open one
specific synced folder. For a named drive, use its **Open in New Tab** action
on a folder to retain the named drive context in another tab.

## Check an online-only file and make a local copy

Select an item and check its badge or available Properties actions. Use
**Hide Online-Only Files** in a named drive's filter menu to focus on resident
items. If the provider still needs to fetch the file, use its download or
offline action and return to Traverse after the file is available.

For an available file, use **Preview** when the file's type is supported.
On a supported text selection in a named iCloud Drive tab, **Edit a Local
Copy…** can create a draft in a separate local folder. Save applies to
the draft. The cloud original stays in the synced drive.

## Use the connection your build provides

**Synced Folders** is the public workflow for cloud storage. Direct provider
sign-in, account-specific metrics and API writes are being tested in
separately configured builds. For SMB and SFTP, see [[Connect to a server]].
For details about cloud availability and supported actions, see the
[0.5.0 guide](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/traverse-0.5.md#open-cloud-storage-already-on-your-mac).
