# Deploying to Render and Neon

The live app uses a Render Static Site for the React/Vite frontend, a Render Free Web Service for the Spring Boot API,
and Neon PostgreSQL for data. The database contains the demo dataset from `db/seed*.sql`.

## Neon database

Create a Neon project and run these files in the Neon SQL Editor in order:

1. `db/schema.sql`
2. `db/seed.sql`
3. `db/seed-itunes.sql`
4. `db/seed-albums-extra.sql`
5. `db/seed-users.sql`
6. `db/seed-reviews.sql`

Use Neon’s pooled connection host for the backend. The JDBC URL format is
`jdbc:postgresql://<pooled-host>/<database>?sslmode=require`. Store the password only in Render’s backend environment
settings. Neon Free currently includes 1 GB storage and 100 compute hours per project each month; compute scales to
zero when idle. Check [current Neon limits](https://neon.com/pricing).

## Render backend

Create a **Web Service** connected to this repository and branch `main`:

- Root Directory: `backend`
- Runtime: Docker
- Plan: Free

Set these environment variables in the backend service:

| Key | Value |
| --- | --- |
| `DB_URL` | Neon pooled JDBC URL, with `sslmode=require` |
| `DB_USERNAME` | Neon role name |
| `DB_PASSWORD` | Neon role password |
| `JWT_SECRET` | A long, random signing secret |
| `APP_CORS_ALLOWED_ORIGINS` | The exact public URL of the Render static site, with no trailing slash |

The backend Docker image exposes port 8080; Render detects it from the running container. Do not include the password in
`DB_URL` or the repository. The service has JWT-protected write endpoints; its public read endpoints are available
without login.

## Render frontend

Create a **Static Site** from the same repository and branch:

- Root Directory: `frontend`
- Build Command: `npm ci && npm run build`
- Publish Directory: `dist`
- Environment variable `VITE_API_URL`: the backend service URL, with no trailing slash

Add a rewrite rule so React Router paths continue to work on refresh:

- Source: `/*`
- Destination: `/index.html`
- Action: Rewrite

The API base URL is embedded during the Vite build. Redeploy the static site after changing `VITE_API_URL`.

## Free tier notes

- Render Free Web Services use 0.1 CPU and 512 MB RAM, spin down after 15 minutes without traffic, and can take about a
  minute to wake. Free web services share 750 instance hours per workspace per month; exceeding the allowance suspends
  them until the next month. Static Sites do not use web-service instance hours.
- Render Free Postgres expires after 30 days; this deployment uses Neon instead.
- Neon Free suspends database compute after its monthly compute or transfer allowance is exhausted. Keep an independent
  SQL export if you care about the demo data.
- Render free services can restart, and Java has limited CPU and memory on this plan. These services suit a hobby/demo
  deployment, not an uptime commitment.

See [Render Free plan details](https://render.com/docs/free) and [Neon pricing](https://neon.com/pricing).
