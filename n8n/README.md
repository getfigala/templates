# n8n on Figala

Workflow automation with a PostgreSQL database, webhooks on your own address and email through Figala.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=n8n)

- With the CLI: `npx figala templates deploy n8n`
- With your AI agent: "Put n8n on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/n8n

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the owner account.
- The n8n licence allows your own internal use; it does not allow offering n8n as a service to others.
- n8n is your own installation; updating it is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. n8n has its own licence: Sustainable Use License (fair-code): your own internal use only.
