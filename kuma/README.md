# Uptime Kuma on Figala

Self-hosted uptime monitoring with status pages; its data in SQLite on a volume.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=kuma)

- With the CLI: `npx figala templates deploy kuma`
- With your AI agent: "Put Uptime Kuma on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/kuma

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the admin account.
- HTTP, keyword, TCP and DNS monitors work; the ping monitor (ICMP) and the Docker container monitor do not run on Figala.
- Email notifications: in Uptime Kuma choose SMTP with security TLS (465); the SMTP values are in the service variables.

## Licence

The template (this folder) is MIT. Uptime Kuma has its own licence: MIT.
