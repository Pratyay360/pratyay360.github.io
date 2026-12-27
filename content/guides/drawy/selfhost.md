---
title: Self-Hosting Drawy on Cloudflare Workers
description: Deploy your own Drawy instance with TanStack Start, Cloudflare Durable Objects, Wrangler, and a Postgres database.
date: 2026-11-04T18:43:35.221Z
updated: 2026-12-02T00:00:00Z
draft: false
tags:
  - self-hosting
  - drawy
  - partyserver
  - cloudflare
  - wrangler
isCJKLanguage: false
headless: false
---

Drawy has three components: the frontend, the real-time backend, and a PostgreSQL data store. This page walks through deploying all three together.

## What you need

- [mise](https://mise.jdx.dev/) (the version and task manager) — optional
- A Cloudflare account. The entire app runs on Cloudflare's edge network; it is planned and built to be 100% Cloudflare native.

## 1. Install

```bash
git clone https://github.com/Pratyay360/drawy.git
cd drawy
mise deps
```

mise is optional. `mise install` pulls in the pinned dependencies from `mise.toml`, and `mise run <task>` gives you the same commands the maintainers use.

## 2. Configure the environment

| Variable            | Required | Purpose                                                                     |
| ------------------- | -------- | --------------------------------------------------------------------------- |
| `DATABASE_URL`      | yes      | Postgres connection string; prefer a pooled URL if your provider offers one |
| `SESSION_SECRET`    | yes      | Signs the session cookie — generate one with `openssl rand -hex 32`         |
| `VITE_SITE_URL`     | no       | Canonical app URL; defaults to `https://drawy.pratyay.online`               |
| `SENTRY_AUTH_TOKEN` | no       | Uploads source maps during the build (optional)                             |

The repository's `.env.example` can be used as a reference.

## 3. Apply the database schema

This applies `src/lib/db/schema.ts` to `DATABASE_URL` and creates `app_users`, `canvases`, and `canvas_versions`. If you prefer versioned migrations, run `bun run db:generate` and then `bun run db:migrate`.

## 4. Realtime ships with the app

There is no separate realtime deployment: `src/party/index.ts` is the worker entry and routes `/parties/*` to two Durable Objects declared in `wrangler.jsonc`:

- `Main` — the editor rooms, at `/parties/main/:room`
- `Rooms` — the occupancy singleton, at `/parties/rooms/:room`

`bun run deploy` publishes both together.

The worker relays Yjs updates but stores nothing. The browser saves each canvas to Postgres, which stays the source of truth.

## 5. Run locally

```bash
wrangler dev
```

## 6. Deploy the app to Cloudflare Workers

By targeting the `cloudflare_module` Nitro preset, the application is packaged as a Cloudflare Worker, with the client bundle delivered as static assets.

```bash
wrangler deploy     # builds and uploads to Cloudflare
```

`wrangler.jsonc` in the repository root is the worker configuration: the worker name, the compatibility date and flags, the `ASSETS` binding the generated server reads its public files from, and the `Main` / `Rooms` Durable Object bindings the realtime rooms run in. Nitro's generated `.output/server/wrangler.json` redirect is switched off (`cloudflare: { deployConfig: false }` in `vite.config.ts`), so this root file stays the one place to change things. Its `main` points at `src/party/index.ts`, which wraps the Nitro bundle.

Secrets live in the worker, not in the repository:

```bash
bunx wrangler secret put SESSION_SECRET
```

Both values are read at runtime from the worker bindings, so the app talks to Neon over its HTTP API and signs sessions with the same secret as your local `.env`. `bun run cf:dev` runs the built worker locally; put the two values in `.dev.vars` (git-ignored) so the local run has them too.

Variables prefixed with `VITE_` are inlined into the bundle during the build, so they must be defined before running `bun run build`. Use `VITE_SITE_URL` to define the canonical URL that appears in the sitemap and `robots.txt`.

## Operational notes

- Your reverse proxy must forward WebSocket upgrades on `/parties`; the browser connects there directly for real-time sync.
- Image uploads go to Cloudflare R2, which is free for the first 10 GB.
- The session cookie is only marked `Secure` when `NODE_ENV=production`, so serve the app over HTTPS.
- Lint and format are mise tasks: `mise run lint` (oxlint) and `mise run format`.

## Related

- [Drawy privacy and security](/guides/drawy/privacy-and-security) — what your instance stores
- [Getting started with Drawy](/guides/drawy/getting-started) — using Drawy as an end user
