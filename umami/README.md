# Umami on Figala

Privacy-focused web analytics without cookies, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=umami)

- With the CLI: `npx figala templates deploy umami`
- With your AI agent: "Put Umami on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/umami

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Sign in with admin / umami and change the password at once.
- Umami is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Umami has its own licence: MIT.
