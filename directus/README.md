# Directus on Figala

Headless CMS and data studio on a PostgreSQL database, uploads on a volume, email through Figala.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=directus)

- With the CLI: `npx figala templates deploy directus`
- With your AI agent: "Put Directus on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/directus

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the admin account in the onboarding screen.
- The Directus Core tier allows 3 user seats; more need a licence key from Directus.
- Directus is your own installation; updating it is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Directus has its own licence: Monospace Sustainable Core License: the Core tier has 3 user seats.
