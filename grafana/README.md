# Grafana on Figala

Dashboards and alerts from your data sources; its own data in PostgreSQL.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=grafana)

- With the CLI: `npx figala templates deploy grafana`
- With your AI agent: "Put Grafana on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/grafana

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Sign in with admin / admin; Grafana asks for a new password at once.
- Dashboards, users and alert rules are in the database. At every start Grafana downloads the Prometheus, Loki, PostgreSQL and MySQL data sources (about a minute); for the others, take the name off the GF_PLUGINS_DISABLE_PLUGINS list.
- Grafana is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Grafana has its own licence: AGPL-3.0.
