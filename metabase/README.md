# Metabase on Figala

Business intelligence and dashboards; its own data in PostgreSQL, email through Figala.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=metabase)

- With the CLI: `npx figala templates deploy metabase`
- With your AI agent: "Put Metabase on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Business ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/metabase

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the admin account in the setup wizard.
- Metabase needs 2 GB (Java heap 1 GB): Business, Studio or Agency; on Pro buy +1 GB memory first. A request can run at most 125 seconds.
- Metabase is your own installation; updating it is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Metabase has its own licence: AGPL-3.0.
