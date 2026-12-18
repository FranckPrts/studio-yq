# Deployment

Production is **Vercel + Neon** (Neon added through the Vercel Marketplace).

- Vercel runs `npm run vercel-build`: generate the client, apply migrations, build.
  Migrations run on **production deployments only** — previews would otherwise
  migrate production's database. Set `MIGRATE_ON_BUILD=1` on a preview that has
  its own Neon branch.
- Environment variables:

  | Variable | |
  | --- | --- |
  | `DATABASE_URL` | Neon, **pooled** — the app at runtime (set by the integration) |
  | `DATABASE_URL_UNPOOLED` | Neon, direct — migrations (set by the integration) |
  | `APP_MASTER_KEY` | Production's own, never the local one. Keep a copy outside Vercel |
  | `SUPABASE_OAUTH_CLIENT_ID`, `SUPABASE_OAUTH_CLIENT_SECRET` | The Supabase OAuth app |
  | `SUPABASE_OAUTH_REDIRECT_URI` | `https://<domain>/api/connect/supabase/callback`, registered byte for byte |
  | `APP_BASE_URL` | `https://<domain>` — invitation links and OAuth redirects |

- The first production administrator is created from a trusted machine — see
  [docs/administration.md](administration.md#in-production).
- If `APP_MASTER_KEY` is ever lost, set a new one: every Supabase connection then
  reads as **reconnect needed**, an owner reconnects it, and nothing in the
  tenant's Supabase is affected.
