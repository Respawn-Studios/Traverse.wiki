# Work with archives

## The quick route

Select local files or a folder and choose the quick **Compress to ZIP** action. If you've changed the quick format in **Settings → Operations**, the action names that format instead. Traverse keeps your originals. Use **Compress…** to choose the name, format and available compression settings for one archive.

For an archive you've received, the quick extraction action creates its own named folder. **Extract…** opens the destination review. Existing names are checked before anything is published.

## Browse first, extract later

Open a ZIP or TAR in a Traverse tab and browse its folders. You can edit the archive address, inspect Properties and preview supported members without extracting the whole archive.

**Browse Archive** also lets you inspect JAR, EPUB, CBZ and Python wheel
packages, then copy out supported members. In 0.5.0, **Preview** can identify
recognizable archive headers when a file has no extension. The original
file keeps its name.

Gzip and bzip2 TARs need preparation before you can browse them. Opening one deliberately can start that step. If you're returning to an old tab or a changed archive, choose **Prepare** when prompted.

To take out a few items, copy them and paste into a local Traverse pane.
One selected folder arrives under its own name. A group keeps its archive
paths in a fresh folder. You can also drag eligible files and folders from
ZIP and supported TAR archives to Finder. Use **File → Undo File Operation**
for an eligible delivery, even after restarting Traverse.

## Change an archive

In a supported ZIP or TAR, edit an eligible text member in Traverse and choose **Save** to review the archive change. Rename, Add, Remove, file and folder creation, and internal Copy/Cut/Paste are also available on eligible members. For ZIP, the review can offer a separate ZIP copy if you'd like to keep the original as it is.

For an occupied name when adding to a TAR, **Keep Both** leaves the existing member in place. Use **Replace Files** only when you intend to replace the matching file. If an archive changed while you were working, review the current file and keep your edited draft.

Check the format table for limits on encryption, ZIP64 and member metadata.
The current reference identifies TAR.xz actions scoped to Preview or
Development. [Archive format reference](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/features.md#archives)
