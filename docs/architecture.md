# Architecture

How studio-yq is put together: where each piece of data lives, which routes
serve whom, how a live run moves between the studio, the tenant's Supabase and
the YouQuantified scene, and the stack underneath.

## The system at a glance

```mermaid
flowchart LR
  team["Tenant team<br/>owner · collaborator · viewer"]
  phone["Participants<br/>phones, no account"]
  subgraph studio["studio-yq (Vercel)"]
    pages["/p/[slug]<br/>participant pages"]
    console["console · board"]
    reports["conclusion · report emails"]
    db[("Studio Postgres<br/>setup only")]
  end
  supa[("Tenant's Supabase<br/>participants · avatars · scores · emails")]
  scene["YouQuantified scene<br/>live in the room"]

  team -- "sets up, stages, sends" --> studio
  phone -- "opens link" --> pages
  phone -- "saves avatar (anonymous auth, RLS)" --> supa
  console -- "stages a pair (is_staged)" --> supa
  scene -- "reads the staged pair" --> supa
  scene -- "writes score, clears the pair" --> supa
  supa -- "latest scores" --> console
  reports -- "Gmail, one email per participant" --> phone
```

The studio and the scene never call each other. The scene is configured with a
pasted `CONFIG` snippet (the tenant's Supabase URL and publishable key) and
meets the studio only in the tenant's database.

## One run on stage

```mermaid
sequenceDiagram
  participant P as Participant phone
  participant T as Tenant's Supabase
  participant C as Studio console
  participant S as YouQuantified scene
  P->>T: save avatar and parameters
  C->>T: stage two avatars
  S->>T: read the staged pair
  Note over S: the run plays live
  S->>T: insert score, clear is_staged
  T-->>C: latest scores, board
```

The tables, grants and row-level security the scene relies on are provisioned
by the studio from `src/lib/spoke/schema.ts`.

## Where data lives

- **Ours** (Postgres, via Prisma): people, sessions, invitations, projects, each
  project's look and wording, its p5 scripts, and an *encrypted* copy of the
  credentials that reach the tenant's Supabase.
- **The tenant's own Supabase**: participants, their avatars and the session
  scores — and, when a project asks for one, each participant's email address,
  readable only by that participant and the tenant — under anonymous auth and
  RLS that this app provisions. No participant
  data is ever stored here.

## Routes

| Path | Who | What |
| --- | --- | --- |
| `/p/[slug]` | Participants, no account | The experience itself |
| `/projects` | Signed-in members | Projects you belong to |
| `/projects/[slug]` | Members, by role | Overview, style & language, script & parameters, database |
| `/projects/[slug]/console` | Members; staging needs collaborator+ | Live avatar list, staging, latest scores |
| `/projects/[slug]/board` | Members | The leaderboard the room sees |
| `/admin/invitations` | Platform admins | People: invitations and administrators |
| `/account` | Signed-in members | Change your own password |
| `/invite/[token]`, `/signin` | Invitees, members | Registration is invite-only |

Roles, invitations and administrator recovery: [docs/administration.md](administration.md).

## Stack

Next.js 16 (App Router, Server Actions) · React 19 · Prisma 7 with `@prisma/adapter-pg`
· Postgres · Supabase (tenant side, OAuth + Management API) · p5 1.11.3 in a
sandboxed iframe · argon2id passwords, database-backed sessions · AES-256-GCM for
stored tenant credentials.
