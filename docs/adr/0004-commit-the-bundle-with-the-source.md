# Commit the bundle with the source

Superseded by [ADR 0005](0005-build-the-bundle-where-its-needed.md).

We checked in `main.js` and required a fresh copy in the same commit as any change to the source. We took that rule from the Obsidian plugin template. A checkout came with the JavaScript Obsidian runs, and it was up to whoever changed the TypeScript to keep the two together.

## Considered Options

- **Leave the bundle out of git.** A checkout would need a build before it could supply the plugin, but there'd be no second copy to keep current.
