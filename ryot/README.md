# Ryot on Figala

Track the books, films, shows, games and workouts of your life in one place, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=ryot)

- With the CLI: `npx figala templates deploy ryot`
- With your AI agent: "Put Ryot on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/ryot

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create your account: the first one is the admin. When everybody has one, set USERS_ALLOW_REGISTRATION to false in figala.toml.
- Anime, manga, podcasts and books from Open Library work at once. Films and shows need a free TMDB token (MOVIES_AND_SHOWS_TMDB_ACCESS_TOKEN), games a Twitch client, Google Books its own key.
- Ryot is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Ryot has its own licence: GPL-3.0.
