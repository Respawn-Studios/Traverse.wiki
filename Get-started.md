# Get started

## Install

Download the DMG from [Releases](https://github.com/Respawn-Studios/Traverse/releases),
open it, and drag Traverse to Applications. Choose Apple Silicon for an M-series
Mac or Intel for an Intel Mac. Check **Apple menu → About This Mac** if you're unsure.
Traverse requires macOS 15 or later.

Prefer a terminal? The [Homebrew tap](https://github.com/Respawn-Studios/homebrew-tap)
picks the package for your Mac.

```sh
brew install --cask respawn-studios/tap/traverse
```

If Homebrew asks you to trust the cask, run `brew tap respawn-studios/tap` and
`brew trust --cask respawn-studios/tap/traverse`, then try the install again.
Open Traverse from Applications. If macOS asks you to confirm opening the copy
you just installed, choose **Open**.

The 0.4.0 DMGs passed startup and quit on native Apple Silicon and Intel macOS 15
runners. Homebrew installed the same signed packages on both.
[DMG checks](https://github.com/Respawn-Studios/Traverse/actions/runs/44887598659) ·
[Homebrew checks](https://github.com/Respawn-Studios/Traverse/actions/runs/44887598673)

## Your first folder

Open a folder you want to work with, then add a second pane when you need a destination beside it. You can keep exploring without committing to a complicated layout. [[Work with panes]] covers the useful shortcuts.

Traverse works with your normal macOS account access. Use macOS permission
prompts for protected local folders. On a server, your access follows that
server's file and account permissions.

In **Settings → Permissions**, use **Remember a Folder or Drive…** for locations you return to, or **Open Full Disk Access…** to open the relevant System Settings pane. To open a selected Finder folder in Traverse, choose **Finder → Services → Open in Traverse**. You can assign a keyboard shortcut in macOS Keyboard settings.

Coming from a private beta or Preview? Finish pending operations there and quit it before replacing it. The public direct edition has separate app data; old recovery records are not silently migrated.

## Updates and privacy

Check for updates from Traverse's update controls. You can choose automatic checking in Settings; installing an update is still your choice. Homebrew users can also use `brew upgrade --cask traverse`.

No usage analytics or automatic crash uploads are collected. [[Editor and storage tools]] explains local tools, while [Privacy](https://github.com/Respawn-Studios/Traverse/blob/main/PRIVACY.md) describes retained data, connections and optional reports.
