# wallabag on Figala

Save articles from the web and read them later without the clutter, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=wallabag)

- With the CLI: `npx figala templates deploy wallabag`
- With your AI agent: "Put wallabag on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/wallabag

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Sign in with wallabag / wallabag and change the password at once (Config, Password).
- Sign-ups are off; the admin adds the users.
- Make the address public for the browser extension and the mobile apps.
- wallabag is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. wallabag has its own licence: MIT.
