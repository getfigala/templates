# FreshRSS on Figala

Self-hosted RSS reader with its own API for mobile apps; its data in SQLite on a volume.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=freshrss)

- With the CLI: `npx figala templates deploy freshrss`
- With your AI agent: "Put FreshRSS on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/freshrss

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and go through the setup: choose SQLite, then create your user.
- Feeds are refreshed twice an hour while the app is awake. On the free plan it sleeps after 15 minutes without requests, so refresh by hand when you open it; on Pro it is always awake.
- FreshRSS is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. FreshRSS has its own licence: AGPL-3.0.
