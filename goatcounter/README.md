# GoatCounter on Figala

Simple web statistics without cookies or tracking of people, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=goatcounter)

- With the CLI: `npx figala templates deploy goatcounter`
- With your AI agent: "Put GoatCounter on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/goatcounter

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the first site with your email address and a password.
- Then add the count.js snippet from the settings to your website, and make the address public: visitors' browsers have to reach it.
- GoatCounter is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. GoatCounter has its own licence: EUPL-1.2.
