# Gotify on Figala

Push messages from your own scripts and servers to the browser and Android, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=gotify)

- With the CLI: `npx figala templates deploy gotify`
- With your AI agent: "Put Gotify on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/gotify

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Sign in with admin / admin and change the password at once.
- Make the address public for the Android app and for the scripts that send messages; every sender has its own token.
- Icons uploaded for applications are lost on a new deployment; the messages are in the database.
- Gotify is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Gotify has its own licence: MIT.
