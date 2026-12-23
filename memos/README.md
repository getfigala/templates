# Memos on Figala

Quick notes in Markdown with tags and attachments; everything in a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=memos)

- With the CLI: `npx figala templates deploy memos`
- With your AI agent: "Put Memos on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/memos

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and sign up: the first account is the admin.
- New sign-ups stay open after that; close them in Settings if the notes are only yours.
- Attachments go into the database, so they are in its backups and count towards its size (500 MB on the free plan).
- Memos is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Memos has its own licence: MIT.
