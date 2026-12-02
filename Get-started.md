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

The 0.5.0 DMGs passed startup and quit on native Apple Silicon and Intel macOS 15
runners. The Homebrew tap publishes its own cask version. Use the release DMG
when you want a build the tap does not yet offer.
[0.5.0 DMG checks](https://github.com/Respawn-Studios/Traverse/actions/runs/46891146676)

## Your first folder

Open a folder you want to work with, then add a second pane when you need a destination beside it. You can keep exploring without committing to a complicated layout. [[Work with panes]] covers the useful shortcuts.

Traverse works with your normal macOS account access. Use macOS permission
prompts for protected local folders. On a server, your access follows that
server's file and account permissions.

In **Settings → Permissions**, use **Check Folder Access** to check Desktop,
Documents and Downloads and see when the check finished. **Remember a Folder
or Drive…** keeps a frequently used location. **Open Full Disk Access…** opens
System Settings, where you decide whether to grant it. Folders your account
already has access to are ready to use. **Help → Diagnostic Details…** can
include the completed check.

To open a selected Finder folder in Traverse, choose **Finder → Services →
Open in Traverse**. You can assign a shortcut in macOS Keyboard settings.
For iCloud Drive and already synced provider locations, see [[Work with synced cloud storage]].

Coming from a private beta or Preview? Finish pending operations there and quit it before replacing it. The public direct edition has separate app data; old recovery records are not silently migrated.

## Updates and privacy

Check for updates from Traverse's update controls. You can choose automatic checking in Settings; installing an update is still your choice. Homebrew users can also use `brew upgrade --cask traverse`.

The update confirmation can open **What’s New…** and has an option to turn
off future confirmations. Find bundled notices under **Help → About Traverse →
Third-Party Licenses…**. See [[What is new in 0.5.0]] for the public changes.

No usage analytics or automatic crash uploads are collected. [[Editor and storage tools]] explains local tools, while [Privacy](https://github.com/Respawn-Studios/Traverse/blob/main/PRIVACY.md) describes retained data, connections and optional reports.
