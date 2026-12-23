# SearXNG on Figala

Your own search page that asks many search engines, without a profile of you.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=searxng)

- With the CLI: `npx figala templates deploy searxng`
- With your AI agent: "Put SearXNG on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/searxng

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Make it public (`figala protection off`) only if others have to reach it as well.
- Keep it private: a public search page is found by bots, and the search engines then block it.
- Set it as the search engine of your browser with the address and /search?q=%s.
- SearXNG is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. SearXNG has its own licence: AGPL-3.0.
