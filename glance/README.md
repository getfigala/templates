# Glance on Figala

A dashboard of your feeds on one page: news, RSS, weather, calendar, videos, releases.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=glance)

- With the CLI: `npx figala templates deploy glance`
- With your AI agent: "Put Glance on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/glance

## Worth knowing

- The whole page is the GLANCE_YML variable: change it (or let your agent do it) and deploy again.
- The dashboard is public; to close it, add the auth section from the Glance documentation, or turn on Figala sign-in (figala protection).
- Glance is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Glance has its own licence: AGPL-3.0.
