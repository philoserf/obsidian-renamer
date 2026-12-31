# Plan the rename before moving the file

The command, the folder menu and the CLI all ask `planRename` the same question about one note. The answer is a new path, a reason to skip the note, or confirmation that the name already fits. The planner needs only the particulars of the file, the title and a way to ask whether another file has the path. We can test all three answers without opening a vault.

In this vault case alone doesn't distinguish two paths. It does matter in a title. We can change `Drafts/Old name.md` to `Drafts/Old Name.md` because the file itself doesn't count against it. If another file has the path, even with different capitalization, we skip the note.

The plugin reads the title from Obsidian's metadata cache and looks through the vault's files for each proposed move, even on a whole folder. It leaves the move to Obsidian's `fileManager.renameFile` so links can follow the note.

## Considered Options

- **Compare paths exactly.** That allows a change of case but misses a different file whose name differs only in case.
- **Count the note's own path as taken.** The same check would cover every file, but we'd lose the change from `name` to `Name`.
