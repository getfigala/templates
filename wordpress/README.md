# WordPress on Figala

WordPress with a MariaDB database, a real cron and your uploads on a volume. Figala Sites adds the AI agent tools on top of it.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=wordpress)

- With the CLI: `npx figala templates deploy wordpress`
- With your AI agent: "Put WordPress on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/wordpress

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and run the WordPress installer (it creates the admin account).
- WordPress is your own installation; updating WordPress, themes and plugins is yours (automatic minor updates are on).

## Licence

The template (this folder) is MIT. WordPress has its own licence: GPL-2.0-or-later.
