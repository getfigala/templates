# RSS-Bridge on Figala

Makes RSS and Atom feeds for websites that have none.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=rss-bridge)

- With the CLI: `npx figala templates deploy rss-bridge`
- With your AI agent: "Put RSS-Bridge on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/rss-bridge

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Make it public (`figala protection off`) only if others have to reach it as well.
- A feed reader can fetch the feeds only from a public address. Before you make it public, set RSSBRIDGE_authentication_token to a value of your own: without it anyone could fetch pages through your bridge.
- It stores nothing: the feeds are made on request, with a short cache.
- RSS-Bridge is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. RSS-Bridge has its own licence: Unlicense.
