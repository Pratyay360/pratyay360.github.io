---
title: "Drawy: Self Hostable Excalidraw Whiteboard"
description: >-
  Drawy is a self hostable, collaborative Excalidraw whiteboard with live
  cursors Cloudflare Workers.
date: 2026-11-19T14:41:56.828Z
updated: 2026-12-02T00:00:00Z
weight: 1
draft: false
slug: drawy
taxonomies:
  tags:
    - excalidraw
    - self-hosting
    - drawy
    - collaboration
    - whiteboard
    - open-source
    - cloudflare
extra:
  software:
    name: Drawy
    category: ProductivityApplication
    os: Web, Cloudflare Workers
    url: https://drawy.pratyay.online
    repo: https://github.com/Pratyay360/drawy
    license: https://github.com/Pratyay360/drawy
  faq:
    - q: Does Drawy require an email address to sign up?
      a: No. Accounts use only a username and password with no email confirmation or password reset emails.
    - q: How many canvas snapshots does Drawy version history keep?
      a: Drawy automatically keeps up to the 50 most recent snapshots per canvas with one click rollback.
headless: false
isCJKLanguage: false
---

Drawy is a shared, self hostable drawing workspace powered by Excalidraw. It includes the full Excalidraw editor an infinite canvas, shapes, arrows, freehand tools, frames, and images—alongside team collaboration features: live cursors, shared canvases, version history, and reusable shape libraries.

For step by step user walkthroughs, see the [Drawy Guides](@/guides/drawy/_index.md). If you want an offline desktop app instead of a web workspace, check out [DrawX](@/guides/drawx.md).

## Quick Start (5 Minutes)

### 1. Create an Account

No email required—just pick a username and password.

```bash
# Open the hosted version
open https://drawy.pratyay.online/login

# Or self-host (see Self-Hosting section below)
```

- Usernames : letters, numbers, underscores, and hyphens (lowercased automatically)

### 2. Start a canvas

Click New canvas in the sidebar. Canvases group by last edit date so recent work stays visible.

Drawy autosaves as you draw. After a short pause the header shows Saved The Save button in the editor header forces an immediate save. See [Getting Started with Drawy](@/guides/drawy/getting-started.md) for exporting `.excalidraw`, PNG, and SVG files.

### 3. Share & collaborate

Open Share canvas to choose access (see the [Sharing & Collaboration guide](@/guides/drawy/sharing.md) for full details):

| Option                 | Who can open         | Best for                                          |
| ---------------------- | -------------------- | ------------------------------------------------- |
| Private (default)  | Only you             | Work in progress                                  |
| Invite by username | Specific Drawy user  | Editing together in real time                     |
| Read-only link     | Anyone with the link | Publishing finished drawings, collecting feedback |

Revoke access anytime without deleting the canvas.

## Core Features

### Real time collaboration

Multiple people can edit the same canvas simultaneously. Live cursors, selections, and strokes appear as they happen so you can point at a shape instead of describing it.

Powered by Cloudflare Durable Objects, the Worker relays Yjs updates between connected users.

### Version history

Drawy keeps the 50 most recent snapshots per canvas. Open History, click a snapshot, and roll back with one click.

### Libraries

Reusable shape collections (icons, diagram pieces, UI mockups) work across all your canvases. Read the full [Libraries guide](@/guides/drawy/libraries.md) or browse directly:

- Public catalog: Browse [libraries.excalidraw.com](https://libraries.excalidraw.com) from the Libraries sidebar, preview items, and click Save to keep them.
- Personal library: Saved libraries live in browser local storage—available across canvases in the same browser, not tied to your account.
- From canvas: Select shapes in the editor and add them via Excalidraw's library panel.
- Import from Excalidraw.com: "Add to library" links on `excalidraw.com` open directly in Drawy.

## Self Hosting Drawy

Drawy is primarily built around the cloudflare ecosystem. All deploy together via `wrangler deploy`. For an expanded deployment walkthrough, see [Self-Hosting Drawy](@/guides/drawy/selfhost.md).

### Prerequisites

- mise (version/task manager) — [mise.run](https://mise.jdx.dev)
- Cloudflare account — Durable Objects live in the same Worker as the app

### 1. Clone & install

```bash
git clone https://github.com/Pratyay360/drawy.git
cd drawy
mise trust && mise deps
```

### 2. Configure environment

| Variable            | Required | Purpose                                                             |
| ------------------- | -------- | ------------------------------------------------------------------- |
| `SESSION_SECRET`    | yes      | Signs session cookie — generate with `openssl rand -hex 32`         |
| `VITE_SITE_URL`     | no       | Canonical app URL (defaults to `https://drawyparty.pratyay.online`) |
| `SENTRY_AUTH_TOKEN` | no       | Uploads source maps during build (optional)                         |

Copy `.env.example` to `.env` and fill in the values.

### 3. Create database tables

```bash
bun run db:generate
bun run db:migrate
bun run db:push
```

Applies `src/lib/db/schema.ts` and creates `app_users`, `canvases`, and `canvas_versions`.

### 4. Run locally

```bash
bun run dev          # Frontend on http://localhost:3000
bun run cf:dev       # Built worker on http://localhost:8787 (app + rooms)
```

### 5. Deploy to Cloudflare Workers

```bash
bun run build              # Writes .output/server and .output/public
bun run deploy:dry-run     # Packages worker without uploading
bun run deploy             # Builds and uploads to Cloudflare
```

`wrangler.jsonc` is the single source of truth for worker config: name, compatibility date/flags, `ASSETS` binding, and `Main`/`Rooms` Durable Object bindings.

Secrets (set in Cloudflare dashboard or via CLI):

```bash
bunx wrangler secret put DATABASE_URL
bunx wrangler secret put SESSION_SECRET
```

Operational notes:

- Your reverse proxy must forward WebSocket upgrades on `/parties`.
- Image uploads go through `src/lib/s3.ts` — replace this function if you want your own storage.
- Session cookies are marked `Secure` only when `NODE_ENV=production` — serve over HTTPS.
- Lint/format: `mise run lint`, `mise run format`.

---

## Architecture (for developers)

| Layer                   | Technology                                | Role                                           |
| ----------------------- | ----------------------------------------- | ---------------------------------------------- |
| Canvas & editor         | Excalidraw                                | Drawing surface, tools, element model          |
| App shell & routing     | TanStack Start + Router                   | Application framework & routes                 |
| API                     | oRPC                                      | Typed API between client & server              |
| Realtime                | PartyServer on Cloudflare Durable Objects | Presence & Yjs sync for live collaboration     |
| UI                      | Astryx                                    | Component library & theming                    |

Data flow:

1. Client renders Excalidraw inside the TanStack Start app.
2. Live cursors, selections, and strokes sync via Cloudflare Durable Objects.
3. Canvases persist to Postgres, enabling autosave and version history.

---

## Privacy & Security

### What Drawy Stores

- Account: Username + salted password hash.
- Canvas data: Content, title, version history (50 snapshots max per canvas).
- Sharing settings: Usernames with access and read-only link status.

### What Drawy does NOT store

- No email addresses
- No advertising cookies
- No third-party ad profiles
- No analytics or user tracking

### Images

Pasted or uploaded images may go to an external host (imgbb.com by default). The saved URL stays with the canvas. Once uploaded, the image lives on that host.

### Sessions & error tracking

May use Sentry (when enabled) for error tracking, which collects technical details per its own policy.

### Data removal

- Delete canvas: Remove from the sidebar to delete the canvas and its version history.
- Uploaded images: May persist on the external host until removed there.
- Account removal: [Contact page](https://drawy.pratyay.online/contact) — or read the dedicated [Drawy Privacy & Security guide](@/guides/drawy/privacy-and-security.md).

## Resources & Links

- Hosted instance: [https://drawy.pratyay.online](https://drawy.pratyay.online)
- GitHub: [https://github.com/Pratyay360/drawy](https://github.com/Pratyay360/drawy)
- DrawX desktop app: [DrawX offline whiteboard](@/guides/drawx.md) ([GitHub](https://github.com/Pratyay360/drawx))
- Self-hosting walkthrough: [Self-Hosting Drawy](@/guides/drawy/selfhost.md)
- Issues: [https://github.com/Pratyay360/drawy/issues](https://github.com/Pratyay360/drawy/issues)
