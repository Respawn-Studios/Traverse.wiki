# Review a Git project

Open a local checkout in Traverse 0.4.0 or later. **Git Tools** appears in the browser and names the checked-out branch or revision. The editor also has a Git section in **File**.

## Review what has changed

1. Choose **Compare Working Folder…**. Select a revision to see what is saved on disk beside that revision, or use **Compare with Git Index** to see what Git has staged.
2. Use **Check Contents** before deciding two files match. The review labels any pairs it could not check. Use the path filter if there is a lot to review.
3. Open a file’s text diff. **Split Diff** gives you two columns and **Unified Diff** puts changes in one list. Use **Find Across Diffs** in the folder review to search the files you can see.

Use **Review Staged Changes…** for the index against HEAD. An unmerged file can show Base, Ours and Theirs. On a branch or commit comparison, turn on **Compare entire repository** when you want to start at the repository root.

In 0.5.0, choose **Compare With Local Branch…** from the Git footer and type
to narrow the branches. Choose **Compare Branch** to open the review or
press Escape to return. **Switch Checkout…** is a separate action for
changing branches. Enable **Show Git index counts in the footer** in
Settings to keep an eye on what is staged.

## Stage what you have reviewed

Choose **Stage Saved File…** for one eligible file. The review uses the bytes saved to disk. Save an editor draft first if those changes should be included. **Unstage File…** restores the entry from HEAD and leaves your working files and drafts in place.

For part of a file, open its tracked text diff against the Git index. Select a change, use **File → Stage Selected Change…**, then confirm. To reverse a staged block, open the diff from **Review Staged Changes…** and choose **Unstage Selected Change…**. Block actions need an exact, detailed diff with **Show All Whitespace**. Traverse asks you to review again if the file or index changes before confirmation.

## Follow a file’s history

Select a file and open **File History…** to follow it across tracked renames. In an editor, **Show Commit for Line…** follows the committed line at the caret when Traverse can match it. Use **Compare Editor with HEAD** or **Compare Editor with Git Index** to review an unsaved draft alongside a saved Git version.

Git Tools uses local Git with Apple’s Command Line Tools. See supported repository layouts and staging limits in the [Git feature guide](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/features.md#git-inside-a-folder).
