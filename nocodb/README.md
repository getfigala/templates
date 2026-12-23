# NocoDB on Figala

Spreadsheet-style tables, forms and views on a PostgreSQL database, with attachments in file storage.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=nocodb)

- With the CLI: `npx figala templates deploy nocodb`
- With your AI agent: "Put NocoDB on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/nocodb

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the first account: it is the admin. Everybody else needs an invitation.
- The NocoDB licence allows your own internal, non-commercial or personal use; it does not allow offering NocoDB as a service to others.
- Attachments go to the project's file storage.
- NocoDB is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. NocoDB has its own licence: Sustainable Use License (fair-code): your own internal use only.
