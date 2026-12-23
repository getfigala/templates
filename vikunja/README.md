# Vikunja on Figala

Tasks and projects as lists, boards, tables and Gantt charts, with PostgreSQL and file attachments.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=vikunja)

- With the CLI: `npx figala templates deploy vikunja`
- With your AI agent: "Put Vikunja on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Free ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/vikunja

## Worth knowing

- The app starts private: only your team can open it, after Figala sign-in. Finish the setup, then make it public (`figala protection off`).
- Open the address and create your account. When everybody has one, set VIKUNJA_SERVICE_ENABLEREGISTRATION to false in figala.toml.
- Attachments go to the project's file storage.
- Email reminders are off at first. To turn them on, connect a sending domain and set VIKUNJA_MAILER_ENABLED to true; new accounts then confirm their address by email.
- Vikunja is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Vikunja has its own licence: AGPL-3.0.
