# CommaFeed on Figala

RSS reader in the style of Google Reader, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=commafeed)

- With the CLI: `npx figala templates deploy commafeed`
- With your AI agent: "Put CommaFeed on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/commafeed

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the admin account; sign-ups are off by default.
- On the free plan the app sleeps after 15 minutes without requests; feeds are refreshed again when you open it. On Pro it is always awake.
- CommaFeed is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. CommaFeed has its own licence: Apache-2.0.
