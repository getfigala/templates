# Password Pusher on Figala

Send a password or a note as a link that expires after a few views or days, with a PostgreSQL database.

[![Deploy to Figala](https://figala.dev/button.svg)](https://figala.dev/deploy?template=password-pusher)

- With the CLI: `npx figala templates deploy password-pusher`
- With your AI agent: "Put Password Pusher on Figala for me." ([connect it](https://figala.dev/docs/agents))
- By hand: copy [`figala.toml`](figala.toml) into an empty folder, change what you need, then `npx figala login` and `npx figala deploy`

The smallest plan it fits: Pro ([prices](https://figala.dev/pricing)). More about the template: https://figala.dev/templates/password-pusher

## Worth knowing

- Open /first_run on the address, then read the boot code in the app's log (figala logs, or the Logs tab) and create the admin account with it.
- Only signed-in users can create links; anyone who gets a link can open it. Sign-ups are off: to add people, set PWP__DISABLE_SIGNUPS to false in figala.toml until they have an account.
- Keep PWPUSH_MASTER_KEY: without it the stored secrets cannot be read. File pushes are off.
- Password Pusher is your own installation; updating it to a new version is yours (change the image tag in figala.toml).

## Licence

The template (this folder) is MIT. Password Pusher has its own licence: Apache-2.0.
