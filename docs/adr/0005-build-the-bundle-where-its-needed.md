# Build the bundle where it's needed

We leave `main.js` out of git. The vault gets it from the build and a release gets a fresh build of its own. Neither reads the copy we used to commit under [ADR 0004](0004-commit-the-bundle-with-the-source.md).

Even the first build installed the plugin. With `OBSIDIAN_DEPLOY_DEST` set in `.env.local`, `bun run build` copies the bundle and manifest into the vault as its last step. On a machine without that setting the bundle stays in the checkout. There's no separate command to install it, so a build with that setting also changes what's installed.

## Considered Options

- **Keep committing `main.js`.** It saves a build for someone installing straight from a checkout, but every source commit would still need a matching bundle.
