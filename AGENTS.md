# Art In The Making (`artinthemaking.me`)

## Project Overview
- **Stack:** Pure static SPA built with Vue 3, Vite (`rolldown-vite`), Vue Router (`createWebHistory`), Pinia, and Tailwind CSS v4.
- **Node:** `^20.19.0 || >=22.12.0` (Docker builder uses `node:22-alpine`).
- **No backend / DB / env vars:** Everything is static client-side assets. Static files like the resume PDF live in `public/` and are served at `/`.

## Common Commands
- Dev server: `npm run dev`
- Production build: `npm run build` (outputs to `dist/`)
- Unit tests: `npm run test:unit`
- Lint / format: `npm run lint` / `npm run format`

## Hosting & Deployment (Fly.io)
- **App:** `artinthemaking` in Fly.io `personal` org (`https://artinthemaking.fly.dev/`, region `dfw`).
- **Container:** Multi-stage `Dockerfile` (`node:22-alpine` → `nginx:alpine`) serving `dist/` on port `8080` via `nginx.conf` with SPA fallback (`try_files $uri $uri/ /index.html;`), gzip, long-lived `/assets/` caching, and `/healthz`.
- **Cost constraints (target $0/mo alongside `headroom`):**
  - Keep **1 single machine** — always deploy with `--ha=false` (never let Fly auto-create a 2nd HA machine).
  - Keep `shared-cpu-1x` (`256mb`), `auto_stop_machines = 'stop'`, `auto_start_machines = true`, `min_machines_running = 0` in `fly.toml`.
  - Keep **shared IPv4** (`66.241.124.100`, free) + **dedicated IPv6** (`2a09:8280:1::27e:e275:0`, free) — do not allocate a paid dedicated IPv4.
- **Manual deploy:** `fly deploy --remote-only --ha=false`
- **Auto-deploy (CI/CD):** `.github/workflows/fly-deploy.yml` runs on every push to `master` (and `workflow_dispatch`) using the GitHub Actions secret `FLY_API_TOKEN` (scoped to `artinthemaking`).

## Domain & DNS
- **Domains:** `artinthemaking.me` and `www.artinthemaking.me` (TLS certs managed automatically by Fly.io via Let's Encrypt).
- **Registrar:** GoDaddy.
- **DNS host:** Cloudflare (Free plan), configured as **DNS only (grey cloud)**:
  - `A` `@` → `66.241.124.100`
  - `AAAA` `@` → `2a09:8280:1::27e:e275:0`
  - `CNAME` `www` → `artinthemaking.me`
  - `TXT` `_atproto` → `did=did:plc:mc3cmsgxup4azircqvvx2yvz` (**preserve** — verifies the `@artinthemaking.me` Bluesky handle)
- If Cloudflare proxy (orange cloud) is ever enabled, set Cloudflare SSL/TLS mode to **Full (strict)** and add Fly's `_acme-challenge` CNAME + `_fly-ownership` TXT records so cert renewals don't break.
