# Cloud storage and servers

Traverse `0.6.0` brings direct cloud storage providers and network servers together under the unified **Network** section in the sidebar and **Network Storage** on **This Mac**.

![This Mac Overview in Dark Mode](images/this-mac-dark.png)

## Supported providers

| Category | Providers | Authentication |
| --- | --- | --- |
| OAuth Cloud Drives | Google Drive, Microsoft OneDrive, Dropbox, pCloud | Native system browser OAuth + PKCE (credentials stored in isolated macOS Keychain) |
| Self-Hosted & WebDAV | kDrive, Koofr, WebDAV / Nextcloud, Seafile | App password or token in macOS Keychain |
| Object Storage | S3-compatible buckets (AWS S3, Cloudflare R2, MinIO, Wasabi, Backblaze B2) | Access key & secret key in macOS Keychain |
| Network Servers | SFTP (SSH keys, OpenSSH certificates, password), SMB | Native macOS Keychain and explicit host-key verification |

## Connecting a drive or server

1. Open **This Mac** and click the **+** button next to **Network Storage**, or press the Connect shortcut from the **Go** menu.
2. Choose your provider from the grouped catalog.
3. Complete sign-in or enter your server details. Saved connections appear under **Network** in the sidebar and on **This Mac**.

## Everyday cloud and server workflows

- **Drag and drop between any two panes:** Drag files between local folders, cloud drives, SFTP, and SMB. Transfers run off the main thread with status-bar progress and a **Stop** control.
- **Zero-prompt live cloud editing:** Double-click a text or code file on any connected cloud drive or server to open it directly in **Traverse Editor**. Saving writes changes straight back with verification.
- **Inline rename and Quick Look:** Press `Return` (Finder preset) or `F2` (Explorer preset) to rename remote files inline, and press `Space` for Quick Look.
- **Safe deletion:** Deleting on cloud drives moves items to the provider's trash/deleted files where supported, with keyboard-navigable confirmation prompts.

## Synced local cloud folders

If you prefer browsing locally synced iCloud Drive, Google Drive for Desktop, or OneDrive sync folders, see [[Work with synced cloud storage]].
