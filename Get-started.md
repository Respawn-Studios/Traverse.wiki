# Get started

## Install

Download the DMG for your Mac from [Releases](https://github.com/Respawn-Studios/Traverse/releases), open it, and drag Traverse to Applications. Use the Apple Silicon download for an M-series Mac and the Intel download when that architecture is offered by the release. Apple menu → About This Mac tells you which you have. Traverse requires macOS 15 or later.

Prefer a terminal? Our [Homebrew tap](https://github.com/Respawn-Studios/homebrew-tap) provides:

```sh
brew install --cask respawn-studios/tap/traverse
```

Homebrew selects the package offered for your architecture. Earlier 0.1.x releases support Apple Silicon; check the release notes before choosing an older download.

## Your first folder

Open a folder you want to work with, then add a second pane when you need a destination beside it. You can keep exploring without committing to a complicated layout. [[Work with panes]] covers the useful shortcuts.

The direct download uses your normal macOS account access. macOS privacy controls and file permissions still apply. A permission prompt isn't a request for your password in chat, and an administrator account doesn't automatically grant write access to every folder.

In **Settings → Permissions**, use **Remember a Folder or Drive…** for locations you return to, or **Open Full Disk Access…** to open the relevant System Settings pane. To open a selected Finder folder in Traverse, choose **Finder → Services → Open in Traverse**. You can assign a keyboard shortcut in macOS Keyboard settings.

Coming from a private beta or Preview? Finish pending operations there and quit it before replacing it. The public direct edition has separate app data; old recovery records are not silently migrated.

## Updates and privacy

Check for updates from Traverse's update controls. You can choose automatic checking in Settings; installing an update is still your choice. Homebrew users can also use `brew upgrade --cask traverse`.

No usage analytics or automatic crash uploads are collected. [[Editor and storage tools]] explains local tools, while [Privacy](https://github.com/Respawn-Studios/Traverse/blob/main/PRIVACY.md) describes retained data, connections and optional reports.
