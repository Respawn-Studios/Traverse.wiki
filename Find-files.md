# Find files

Start with the smallest place the file could be. A filter in one pane leaves the rest of your workspace ready to use.

| I know… | Choose | What it checks |
| --- | --- | --- |
| The file is in the current listing | **Filter Loaded Items** | The items already loaded in the active pane |
| A likely local folder, including its subfolders | **Search Folder** | The filename or metadata scope shown in the search controls |
| The file is somewhere on my Mac | **Search This Mac** | The available macOS index and locations Traverse can access |
| The file is in the current server directory | **Find** in the server pane | The current directory catalog |
| The words appear in a document I'm editing | **Find** or **Find in Open Editors** | Text in this editor or the buffers open in Traverse |
| The words are saved in a local project file | **Edit → Search Scope → Find in Project…** | The supported text files on disk in the displayed project scope |

## Look for a file and keep your source visible

1. Keep a known folder in one pane and open the likely search folder in another.
2. Try **Filter Loaded Items** with a short part of the name. Clear it before switching to a wider search.
3. Use **Search Folder** if the file might be deeper. Check that the search is anchored at the expected folder.
4. Open **Properties** or **Quick Look** for an eligible result to check the location and file before working with it.

If an indexed search misses a folder you can open directly, try its own listing or a narrower folder search. An index can lag after a move and may omit excluded or inaccessible locations. Server Find stays in the current folder, so open the next server directory before searching it.

In **Find in Project**, choose a language or text family if you know it, or use
all supported text types. Enter a relative folder to narrow the scope.
**Stop** interrupts the current batch, and **Search More** continues when
available. Search open editor buffers for unsaved text.

See [[Keyboard navigation]] for moving between the search field and results. The [search reference](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/features.md#search-and-private-names) explains search scope and locally retained names.
