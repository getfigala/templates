# Waline on Figala

Comments and reactions for a blog or a documentation site, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=waline)

- With the CLI: `npx figala templates deploy waline`
- With your AI agent: "Put Waline on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/waline

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open /ui/register and create your account: the first one is the administrator.
- Then make the address public and put it into the Waline client on your site as serverURL.
- Comments are not sent to the Akismet spam filter; to use it, set AKISMET_KEY to your own key.
- Waline is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Waline has its own licence: GPL-2.0.
