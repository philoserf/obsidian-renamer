# The filename follows the title

Renamer takes the name of a note's file from its `title` property and leaves the property alone. That's all I used File Title Updater for in this vault. There's no setting to choose which way the change goes.

A title can ask a question. The file for `Why?` is `Why.md`, and there's no telling from the filename whether the question mark was there. Renamer drops the characters that get in the way of a path or a wikilink and closes up the spaces left behind. If the title is missing or all that's left is space, the file keeps its name.

## Considered Options

- **Write the filename back to the title.** That would lose the punctuation the filename couldn't keep.
- **Keep the first heading in step too.** That gives the note another place to show its title, but a rename would then reach into the text of the note.
