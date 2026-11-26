# Agent rules

- Don't run a build after each edit, especially light/minor edits; build only when explicitly requested or when changes are substantial.
- Always run `rm -rf .next` before each `npm run build` run.
