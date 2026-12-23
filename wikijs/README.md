# Wiki.js on Figala

Wiki with a visual and a Markdown editor, search and user groups; pages and uploads in PostgreSQL.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=wikijs)

- With the CLI: `npx figala templates deploy wikijs`
- With your AI agent: "Put Wiki.js on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/wikijs

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Sign in with admin@example.com / 12345678; Wiki.js asks for a new password at once. Then change the email address of the account.
- Choose an editor and create the home page.
- Wiki.js is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Wiki.js has its own licence: AGPL-3.0.
