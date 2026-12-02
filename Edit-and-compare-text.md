# Edit and compare text

Use **Edit in Traverse** on an eligible local, SFTP, SMB or archive file. The editor can work on text in ZIP and plain, gzip and bzip2 TAR. Opening preferences choose native tabs or separate editor windows.

## Create a file or recognize one without an extension

Choose **New File…** in an eligible folder and enter the full name, such as
`settings.json` or `notes`. An empty extensionless file starts as plain text.
Traverse can recognize distinctive source, data, configuration and subtitle
content. You can choose the language yourself. When saving a new copy, edit
the suggested extension or keep the name extensionless. Original files keep
their names. The browser can also preview supported extensionless images,
documents, archives and media using their headers.

In a narrow editor window, a document preview moves below the text. Use
**Edit → Selection** for selection commands and **Edit → Search Scope → Find
in Project…** for text saved in eligible project files. Search remains scoped
to the shown project or selected subfolder. See [[Find files]] for more.

## Check a draft before saving

1. Edit the file. Use **Find** within a document or **Find in Open Editors** across the buffers you already have open.
2. Open **Compare Changes**. One side represents the last loaded or saved text. The other side captures your draft when you open or refresh the comparison.
3. Jump back to the editor to make any corrections, then save. Standard native Undo covers edits in the draft. Eligible saved versions use **Saved Versions** or the operation history.

If you often reach for names declared in the same file, turn on **Suggest local names inline** under **Settings → Tools → Editor Defaults**. At the end of a line, type at least three characters. Tab accepts a visible match, and Escape dismisses it. F5 opens the picker for more choices or Unicode names.

For an eligible archive member, the save review can update the original archive. A separate archive copy or **Save a Text Copy** is useful when you want the draft outside the original. See [[Work with archives]] for the archive preparation and Undo steps.

## Compare two local files

Select two files in the browser. Choose **Compare Text Files…** for an eligible pair in Traverse, or use **Compare Files** to open the configured comparison app. The first and second items in display order set the comparison sides. **General** can prefer an installed app such as FileMerge, VS Code, Kaleidoscope or Beyond Compare.

In Traverse 0.4.0, use **Split Diff** to read side by side or **Unified Diff** to read the changes in one list. **Find in Diff** can search either version. Use the change map or Next Change to move through a long comparison.

## Check JSON before saving

1. Open a JSON or JSONC draft. Use the footer's **JSON issue** button to jump to a problem as you type. Click the issue count to reopen a list after a larger check. F8 and Shift-F8 move between findings.
2. Choose **Indent JSON as Written** from **Edit → JSON** when ordinary formatting stops at a syntax error. Recognizable properties and array items can go on separate lines even if a comma is missing. Your original tokens stay in place.
3. Use **Check JSON** for a separate review. For `.jsonl` or `.ndjson` files, **Check JSON Lines** reports findings by record.
4. If your project has a schema, choose **Check Against JSON Schema…** and pick its local draft 2020-12 file. For example, a schema can require a `port` of at least `1` or require a different property for each connection type.

The check leaves your draft and Undo history in place. It works offline and reports a schema rule it cannot check. See the [editor reference](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/features.md#text-editor) for supported rules and file limits.

Press F5 at a property name to see suggestions from your local schema, with types and descriptions where available. When you add a property, Traverse selects its placeholder value. Type your own value or press F5 again to see choices and any valid scalar default. **Check Against Current JSON Schema** runs another check without opening the chooser again.

If the issue points to a missing colon or comma, **Repair Missing Delimiter** can insert it when that one change makes the whole draft parse. Undo restores the original draft.

Click the gutter arrow to fold a balanced multiline block, Python class or function, Markdown heading, INI or TOML section, or a recognized YAML mapping or multiline value. **View → Code Folding → Fold Top-Level Blocks** shows the outer structure in one step. Find opens the fold that contains a match.

When you scroll into a long block, click its name beside the file path to jump to the start. Option-click that same name or use **Go → Choose Visible Scope…** to choose a parent block. **Go → Previous Text Location** takes you back to the selection and view you left.

For working and committed versions of a project, see [[Review a Git project]].

## Keep a draft through a remote conflict

If a remote Save is refused because the original changed, keep the editor open. Look at **Before Save** and **Edited Text** if a result needs review. Save a local text copy if you want a separate record before reloading the remote version. Review the operation status before trying another Save. [[Connect to a server]] covers connection identity and write permissions. For folders managed by a sync app, see [[Work with synced cloud storage]].
