# Agent notes

- Nuxt 4 (app/ directory) with server routes in server/api; built with `nuxt build`, started with `node .output/server/index.mjs`.
- Add a database: `[databases.db]` in figala.toml and read `process.env.DATABASE_URL` in a server route.
- Deployed on Figala; `figala.toml` is the configuration. Health: `GET /api/health` answers 200.
- Never commit secrets or `.env` files; set variables with `figala env set` (secrets are encrypted).
- Deploy: push to the default branch. Logs: `figala logs`; status: `figala status`.
