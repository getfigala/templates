# PrivateBin on Figala

Share a text that expires; it is encrypted in the browser, the server never sees it. With a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=privatebin)

- With the CLI: `npx figala templates deploy privatebin`
- With your AI agent: "Put PrivateBin on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/privatebin

## Worth knowing

- Anyone who has the address can create a paste; to keep it for your team, turn on Figala sign-in (figala protection).
- File uploads are off. The settings are PrivateBin's own conf.php, in the PRIVATEBIN_CONF variable.
- PrivateBin is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. PrivateBin has its own licence: zlib.
