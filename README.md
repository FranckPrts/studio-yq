# studio-yq

A multi-tenant studio for live [YouQuantified](https://github.com/mindhiveproject/You-Quantified)
experiences. A research or event team (a *tenant*) sets up a project; participants
open its link on their phone, with no account, and design a parameterizable p5
avatar; the team stages avatars two at a time into a live YouQuantified scene,
whose scores come back to a console and a leaderboard; afterwards each participant
can get a report by email.

It grew out of **Planet Sync**, the single-tenant app that ran at CCN 2026 —
that one's record lives at
[mindhiveproject/nowadays-ccn-2026](https://github.com/mindhiveproject/nowadays-ccn-2026).

A visual overview for any audience: [What studio-yq is](https://claude.ai/artifact/1eYFPD24L13CoHRrsLBJSV).

## How it fits together

```mermaid
flowchart LR
  team["Tenant team"] -- "sets up, stages, sends" --> studio["studio-yq"]
  phone["Participants"] -- "opens link" --> studio
  phone -- "saves avatar" --> supa[("Tenant's Supabase")]
  studio -- "stages a pair" --> supa
  scene["YouQuantified scene"] -- "reads pair, writes score" --> supa
  supa -- "scores" --> studio
  studio --- db[("Studio Postgres<br/>setup only")]
```

- **Studio Postgres** holds how projects are set up: people, sessions, invitations,
  projects, their look and wording, p5 scripts, and *encrypted* credentials for
  the tenant's Supabase. No participant data, ever.
- **The tenant's own Supabase** holds participants, avatars, scores and, when a
  project asks, email addresses, under anonymous auth and RLS that the studio
  provisions.
- **The scene** meets the studio only in that database, through a pasted `CONFIG`
  snippet.

Full map, routes and the sequence of a run: [docs/architecture.md](docs/architecture.md).

## Quick start

Node 24 and a local Postgres.

```sh
nvm use
cp .env.example .env          # APP_MASTER_KEY: openssl rand -base64 32
npm install
npx prisma migrate dev
npm run admin -- --email you@example.com
npm run dev                   # http://localhost:3100
```

All commands: [docs/development.md](docs/development.md).

## Stack

Next.js 16 (App Router, Server Actions) · React 19 · Prisma 7 + Postgres (Neon) ·
Supabase on the tenant side · p5 1.11.3 in a sandboxed iframe · Vercel.

## Documentation

| | |
| --- | --- |
| [Architecture](docs/architecture.md) | System map, data, routes, stack |
| [Development](docs/development.md) | Local setup and commands |
| [Deployment](docs/deployment.md) | Vercel + Neon, environment variables |
| [Administration](docs/administration.md) | Roles, invitations, recovery |
| [Participant styling](docs/participant-styling.md) | Palette rules for participant pages |
| [Getting started for tenants](docs/getting-started-for-tenants.md) | The tenant's guide |

Index of everything in `docs/`: [docs/README.md](docs/README.md).

## What's next

Both still to be decided.

1. **Research data layer.** Research data collection (demographics,
   questionnaires; not physiological data) in a database the studio runs, not
   the tenant's Supabase. The scores CSV export moves here.
2. **Device layer on `yq-data`.** The studio manages devices and data streams
   itself, so an experience no longer depends on the YouQuantified platform.
