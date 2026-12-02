# Undo and recovery

Most of the time, you just need the result: the files arrived, the archive was created, or a name changed. Traverse records eligible changes so you can undo them without rebuilding the steps yourself.

## Undo a completed operation

Use **Undo File Operation** for the eligible recorded change. You can also inspect the operation's result first. Undo can survive an app restart, but it checks the current files again: a changed item or occupied original name can prevent a safe reversal.

**Skip** leaves a conflict alone. **Keep Both** chooses a numbered name. **Replace** and folder **Merge**, where offered, require an explicit choice. A move across volumes keeps the source until the destination has been validated and committed.

Try **Keep Both** when you're sorting similar files and want to inspect both copies later. After the copy finishes, open **Results** to see the name Traverse picked. If you undo that copy, Traverse checks the numbered file before removing it. If you've edited it in the meantime, keep it and review the result before proceeding.

## If the result needs attention

Open Results or the operation history and look at the affected item. A stopped, partial or uncertain outcome isn't the same as a completed copy. Stop requests cancellation; cleanup can still need time before the job settles.

Avoid retrying an uncertain remote write or deleting its retained work just to clear the list. Review what was submitted, what remains locally and whether the connection is available. For remote editor conflicts, **Before Save** and **Edited Text** let you compare the captured versions without reconnecting.

In 0.5.0, select several eligible entries in **Needs Attention** and dismiss
their reminders together. Use **Dismiss All Reminders**, or **Dismiss Shown
Reminders** in a filtered view, where offered. The records and retained
files stay in **History**. Choose **Return to Needs Attention** on a dismissed
record if you want to see it again. **Clear Finished** in the queue removes
settled cards while leaving ongoing work and history available.

## Keep copy staging on an external APFS volume

Select an eligible external APFS volume in **Drives → Overview** or
**Volumes**, then choose **Private Copy Storage…**. The volume needs
ownership enabled and a writable root owned by your account. Traverse can
stage an eligible folder copy or group of regular files in one private
location on that drive. Existing recovery data stays where it was recorded.
If the location cannot be verified, reconnect the same volume before
retrying or undoing an eligible copied item.

## What Traverse Trash shows

Move to Trash uses **macOS Trash**. Traverse Trash groups the items Traverse recorded, so you can restore an eligible deletion session together. It doesn't replace Finder's Trash or display everything other apps deleted.

Restoration checks for changed files and occupied names. Permanent deletion, where offered, is a separate confirmed action. Removing saved editor versions has its own consequences for those versions' Undo; it doesn't delete the original document.

The [file-operation guide](https://github.com/Respawn-Studios/Traverse/blob/main/docs/FILE_OPERATIONS.md) describes the safeguards. If a result is confusing, tell us the action and exact status in a bug report, with private names removed.
