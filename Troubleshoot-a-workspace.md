# Troubleshoot a workspace

Start with the active pane and the latest operation result. A restored workspace preserves the arrangement, so a mounted drive or server connection can still need to come back before an action is possible.

| What happened | Where to look first |
| --- | --- |
| A saved folder will not open | Check that the volume is mounted and that Traverse has access to the exact folder. Open it manually once if prompted. |
| A cloud file has a cloud badge and no thumbnail | Use the provider's download or offline command for that item. Its normal preview and editor commands become available when macOS has the file locally and the format is supported. |
| A synced drive does not reopen | Check that its provider is signed in and that the chosen folder is still available. Use **Try Again** if shown. If the folder changed, choose it again in Network Storage. |
| A remote folder stopped updating | Check the server connection and the selected directory. Use the saved entry to reconnect after checking any trust or sign-in prompt. |
| A file is still missing after a copy or move | Inspect **Results** for that item and keep the source and retained recovery work available until you can verify the destination. |
| A restored archive asks you to prepare it again | Reopen or prepare the archive from its current file. Review the target anew if it changed on disk. |
| An update is missing | Check your installed version, Mac architecture and the matching [release notes](https://github.com/Respawn-Studios/Traverse/releases). For Homebrew installations, check the official cask. |
| Controls or text feel crowded | Enlarge the interface in Settings and give the window more room. Use Reduced motion or system Reduce Motion if that helps. |
| "Show in Finder" in Chrome or Safari still opens an older app | macOS caches `NSFileViewer` per running app. Quit (`Cmd+Q`) and reopen Chrome, Safari, or Firefox after changing **Settings -> General -> Default Folder App**. See [[Default folder app and Finder tags]]. |
| A tagged hidden folder (such as `.codex`) does not appear in Tag search | Turn on **Show Hidden Files** (`⌘⇧.`). Sensitive credential folders such as `.ssh` and `.aws` remain excluded by privacy policy. |
| Temporary caches or old update downloads need cleanup | Click **Clean Temporary Caches Now** in **Settings -> General -> Folder summaries and storage** or inspect **Help -> App Logs**. See [[App logs, privacy, and storage hygiene]]. |

See [[Undo and recovery]] for stopped or uncertain writes, [[Connect to a server]] for connection problems and [[Work with synced cloud storage]] for provider-managed folders. **Help → Diagnostic Details…** can show the latest completed folder-access check.

## Share a report you can stand behind

1. Write down the build number, macOS version, the command you chose and the result you saw. If possible, find steps that work with a small demo folder.
2. Open **Help → Crash Reports & Feedback** if a report is available. Review the draft and remove any private path, server name or document text before using it.
3. Use **Open GitHub Draft** to review the draft on GitHub or **Copy Report** to keep the full text locally. Opening a GitHub draft already shares its prefilled text with GitHub and the browser. Visit [Issues](https://github.com/Respawn-Studios/Traverse/issues) for a reproducible bug or [Discussions](https://github.com/Respawn-Studios/Traverse/discussions) for help.

[Privacy](https://github.com/Respawn-Studios/Traverse/blob/main/PRIVACY.md) explains what stays on your Mac and when you choose to share it.
