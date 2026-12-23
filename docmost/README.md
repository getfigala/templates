# Docmost on Figala

Collaborative wiki and documentation with PostgreSQL, a Valkey queue inside the project, and email through Figala.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=docmost)

- With the CLI: `npx figala templates deploy docmost`
- With your AI agent: "Put Docmost on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/docmost

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the workspace and its owner.
- Uploads are limited to 50 MB, imports to 100 MB on Figala.
- Docmost is your own installation; updating it is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Docmost has its own licence: AGPL-3.0 (the ee directories have their own licence).
