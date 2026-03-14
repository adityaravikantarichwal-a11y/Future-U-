# Future-U (AI Career Operating System)

Future-U is an AI-powered career operating system for students and professionals across corporate and non-corporate careers (jobs, learning, goals, and progress tracking).

## Monorepo layout

- `apps/web`: Next.js (TypeScript, Tailwind, Framer Motion)
- `apps/api`: Express API (TypeScript)
- `packages/db`: Prisma schema + DB client (PostgreSQL)
- `packages/shared`: Shared types + validation (Zod)

## Quick start (local)

1. Create env files:
   - `apps/api/.env` (see `apps/api/.env.example`)
   - `apps/web/.env.local` (see `apps/web/.env.example`)
   - `packages/db/.env` (see `packages/db/.env.example`) or export `DATABASE_URL` in your shell
2. Install deps: `npm install`
3. Start Postgres + Elasticsearch: `docker compose up -d postgres elasticsearch`
4. Initialize DB:
   - `npm run db:generate`
   - `npm run db:migrate`
   - `npm run db:seed`
5. Run apps: `npm run dev`

Open:
- Web: `http://localhost:3000`
- API: `http://localhost:8080/health`

## Docker (all services)

`docker compose up --build`

Note: the first time you run this project, you still need to create the initial Prisma migration from your host machine (`npm run db:migrate`) after Postgres is up.

## Production deployment notes

- Use managed Postgres and Elasticsearch where possible.
- Set `JWT_SECRET` and `RESUME_ENCRYPTION_KEY` to strong secrets (and rotate via your secret manager).
- Set `OPENAI_API_KEY` + `OPENAI_MODEL` on the API service only.
- Expose `web` and `api` behind HTTPS (reverse proxy / load balancer); set CORS to your web origin.

## Render deployment (Blueprint)

This repo includes a Render Blueprint at `render.yaml`.

1. Push this repo to GitHub.
2. In Render: New -> Blueprint -> select your repo.
3. Set env vars:
   - `OPENAI_API_KEY` on `futureu-api` (optional but recommended)
   - `NEXT_PUBLIC_API_URL` on `futureu-web` to the `futureu-api` public URL (default assumes `https://futureu-api.onrender.com`)
   - (Optional) `FUTUREU_ADMIN_EMAIL` + `FUTUREU_ADMIN_PASSWORD` to bootstrap an admin user
4. Deploy. The live web link will be the `futureu-web` service URL in Render.

## Job aggregation

This repo provides an admin import endpoint (`POST /admin/jobs/import`) so you can ingest jobs from approved sources/APIs/feeds without scraping restricted sites by default.

