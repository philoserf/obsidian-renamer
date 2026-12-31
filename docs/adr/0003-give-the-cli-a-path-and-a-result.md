# Give the CLI a path and a result

Renamer gives the Obsidian CLI a verb of its own. A script can run `obsidian renamer:rename path="Drafts/Note.md"` without first opening the note. It gets one line back even when nothing happened. There's a difference between a note whose name already fits and one we skipped for want of a title.

The folder menu uses those same lines to count renames and send skips and errors to the console. That makes the first word of each line part of both the CLI and the folder command. The verb itself was `title-rename:rename` until we renamed the plugin. A script using the old name has to change too.

## Considered Options

- **Run the command with `command id=`.** There's only one command to register, but it acts on whichever note is active and prints nothing.
