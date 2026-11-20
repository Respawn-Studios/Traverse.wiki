# Work with archives

## The quick route

Select local files or a folder and choose **Compress to ZIP**. Traverse uses the current preferences and keeps your originals. **Compress…** opens the full configuration when you want to choose the archive type, name or other options.

For an archive you've received, the quick extraction action creates its own named folder. **Extract…** opens the destination review. Existing names are checked before anything is published.

## Browse first, extract later

Open ZIP or plain TAR in a Traverse tab and browse their folders. You can edit the archive address, inspect Properties and preview supported members. Use **Browse Archive…** to look inside a Python wheel and copy out supported members.

Gzip and bzip2 TAR need a **Prepare** step before browsing or extraction. Preparation uses temporary storage, and restarting Traverse does not decompress the archive automatically.

Copy/Paste to a local pane uses the checked extraction flow. A single selected folder arrives under its own name; a group keeps its archive paths inside a fresh folder. Eligible deliveries have recorded Undo, including after restart.

## Change a ZIP or TAR

Supported ZIPs allow member Rename, Add, Remove, file/folder creation, internal Copy/Cut/Paste and eligible text editing. The review offers an update to the original or a separate ZIP copy. A copy leaves the original unchanged. Updating the original retains the operation's recovery information.

A changed original, unsupported member metadata or unsafe name can stop the write. Don't work around that by removing security attributes. Review the result and keep your draft or choose a supported copy route.

Plain, gzip and bzip2 TAR can also be created and edited. When adding a file, **Keep Both** leaves the existing member in place. Check the [format table](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/features.md#archives) for encryption, ZIP64 and metadata limits.
