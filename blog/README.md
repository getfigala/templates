# Ghost on Figala

Hosting for Ghost: the publishing platform with its own MySQL 8.4 database and email through Figala. Ghost is a trademark of Ghost Foundation - https://ghost.org

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=blog)

- With the CLI: `npx figala templates deploy blog`
- With your AI agent: "Put Ghost on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/blog

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open /ghost and create the owner account.
- Newsletters need your own Mailgun account (a Ghost requirement); sign-in and member emails go through Figala.
- Ghost is your own installation; updating it is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Ghost has its own licence: MIT.
