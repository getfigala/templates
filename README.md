# Figala templates

Ready applications for [Figala](https://figala.dev), the European app platform. Each folder is one `figala.toml`: the services,
the PostgreSQL database, the volume and the generated secrets, with a pinned image tag. Every template was started on Figala and
its main feature was used before it joined the list.

```bash
npx figala templates list
npx figala templates deploy umami
```

## Applications

| Template | What it is | Plan |
|---|---|---|
| [Ghost](blog) | Hosting for Ghost: the publishing platform with its own MySQL 8.4 database and email through Figala. Ghost is a trademark of Ghost Foundation - https://ghost.org | Pro |
| [CommaFeed](commafeed) | RSS reader in the style of Google Reader, with a PostgreSQL database. | Free |
| [Directus](directus) | Headless CMS and data studio on a PostgreSQL database, uploads on a volume, email through Figala. | Free |
| [Docmost](docmost) | Collaborative wiki and documentation with PostgreSQL, a Valkey queue inside the project, and email through Figala. | Pro |
| [FreshRSS](freshrss) | Self-hosted RSS reader with its own API for mobile apps; its data in SQLite on a volume. | Free |
| [Glance](glance) | A dashboard of your feeds on one page: news, RSS, weather, calendar, videos, releases. | Free |
| [GoatCounter](goatcounter) | Simple web statistics without cookies or tracking of people, with a PostgreSQL database. | Free |
| [Gotify](gotify) | Push messages from your own scripts and servers to the browser and Android, with a PostgreSQL database. | Pro |
| [Grafana](grafana) | Dashboards and alerts from your data sources; its own data in PostgreSQL. | Pro |
| [IT-Tools](it-tools) | A page of tools for developers: tokens, hashes, UUIDs, converters, QR codes; everything runs in the browser. | Free |
| [Uptime Kuma](kuma) | Self-hosted uptime monitoring with status pages; its data in SQLite on a volume. | Pro |
| [Kutt](kutt) | Link shortener with your own links, statistics and an API, with a PostgreSQL database. | Free |
| [Memos](memos) | Quick notes in Markdown with tags and attachments; everything in a PostgreSQL database. | Free |
| [Metabase](metabase) | Business intelligence and dashboards; its own data in PostgreSQL, email through Figala. | Business |
| [n8n](n8n) | Workflow automation with a PostgreSQL database, webhooks on your own address and email through Figala. | Pro |
| [NocoDB](nocodb) | Spreadsheet-style tables, forms and views on a PostgreSQL database, with attachments in file storage. | Pro |
| [Password Pusher](password-pusher) | Send a password or a note as a link that expires after a few views or days, with a PostgreSQL database. | Pro |
| [PrivateBin](privatebin) | Share a text that expires; it is encrypted in the browser, the server never sees it. With a PostgreSQL database. | Free |
| [RSS-Bridge](rss-bridge) | Makes RSS and Atom feeds for websites that have none. | Free |
| [Ryot](ryot) | Track the books, films, shows, games and workouts of your life in one place, with a PostgreSQL database. | Pro |
| [SearXNG](searxng) | Your own search page that asks many search engines, without a profile of you. | Free |
| [Umami](umami) | Privacy-focused web analytics without cookies, with a PostgreSQL database. | Free |
| [Vikunja](vikunja) | Tasks and projects as lists, boards, tables and Gantt charts, with PostgreSQL and file attachments. | Free |
| [Waline](waline) | Comments and reactions for a blog or a documentation site, with a PostgreSQL database. | Free |
| [wallabag](wallabag) | Save articles from the web and read them later without the clutter, with a PostgreSQL database. | Free |
| [Wiki.js](wikijs) | Wiki with a visual and a Markdown editor, search and user groups; pages and uploads in PostgreSQL. | Free |
| [WordPress](wordpress) | WordPress with a MariaDB database, a real cron and your uploads on a volume. Figala Sites adds the AI agent tools on top of it. | Pro |

## Frameworks

These are repositories of their own, so that the deploy button can create yours from them.

| Template | What it is | Plan |
|---|---|---|
| [Astro](https://github.com/getfigala/templates-astro) | Astro 7 with server rendering through the Node adapter (standalone). | Free |
| [Django](https://github.com/getfigala/templates-django) | Django 6.1 with PostgreSQL, gunicorn, WhiteNoise for static files and migrations before every deployment. | Free |
| [Express](https://github.com/getfigala/templates-express) | Express 5 with PostgreSQL through node-postgres on Node 24, and a migration before every deployment. | Free |
| [FastAPI](https://github.com/getfigala/templates-fastapi) | FastAPI 0.168 with PostgreSQL through asyncpg, uvicorn, and a migration before every deployment. | Free |
| [Flask](https://github.com/getfigala/templates-flask) | Flask 3.1 with PostgreSQL through psycopg 3, gunicorn, and a migration before every deployment. | Free |
| [Go](https://github.com/getfigala/templates-go) | Go 1.27 with net/http and PostgreSQL through pgx: one binary that also runs the migration before every deployment. | Free |
| [Laravel](https://github.com/getfigala/templates-laravel) | Laravel 13 with PostgreSQL on FrankenPHP: Vite assets, a generated app key, HTTPS behind the proxy and migrations before every deployment. | Free |
| [Next.js](https://github.com/getfigala/templates-nextjs) | Next.js 16 with Drizzle ORM and PostgreSQL: a guestbook with migrations that run before every deployment. | Free |
| [Nitro](https://github.com/getfigala/templates-nitro) | Nitro server routes on the node-server preset: a small, fast server with file-based routing. | Free |
| [Nuxt](https://github.com/getfigala/templates-nuxt) | Nuxt 4 with server rendering on the Nitro node server, with a server API route. | Free |
| [React Router](https://github.com/getfigala/templates-react-router) | React Router 8 in framework mode with server rendering (react-router-serve). | Free |
| [SvelteKit](https://github.com/getfigala/templates-sveltekit) | SvelteKit with server rendering through adapter-node. | Free |

## Do you maintain one of these applications?

If something in the template should be different (the image, a setting, the wording), open an issue here or write to
support@figala.dev. If you do not want your project on the list, tell us and we remove it.

## Licence

The templates are MIT. The applications keep their own licences; each folder names it. The files here are generated from the
template catalogue of Figala.
