# Kutt on Figala

Link shortener with your own links, statistics and an API, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=kutt)

- With the CLI: `npx figala templates deploy kutt`
- With your AI agent: "Put Kutt on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/kutt

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create the admin account; sign-ups and anonymous links are off.
- Short links work for others only after you make the address public.
- On the free plan the app sleeps after 15 minutes without requests; the first short link after that opens in about half a minute. On Pro it is always awake.
- Kutt is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Kutt has its own licence: MIT.
