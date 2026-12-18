# Development

Running studio-yq locally, and the commands the repository ships.

## Local setup

Requires **Node 24** (`.nvmrc`) — Prisma 7 refuses older versions — and a local
Postgres.

```sh
nvm use
cp .env.example .env          # then fill it in; APP_MASTER_KEY: openssl rand -base64 32
npm install                   # also generates the Prisma client
npx prisma migrate dev        # creates the tables
npm run admin -- --email you@example.com   # first administrator, password printed once
npm run dev                   # http://localhost:3100
```

## Commands

| Command | Does |
| --- | --- |
| `npm run dev` | Dev server on port 3100 |
| `npm run build` | Generates the Prisma client, then builds |
| `npm run admin` | Create or recover a platform administrator |
| `npm run invite` | Create an invitation from the terminal |
| `npm run project:create` | Create a project from the terminal |
| `npm run visual:check` | Validate a visual's parameter declaration |
| `npm run connection:verify` | Prove a project's stored Supabase secret decrypts |

## Development benches

`/dev/sketch` and `/dev/primitives` are development benches; production serves
neither.

## Visuals

`visuals/` holds avatar sketches (`starter`, `fish-school`, `nowadays-star`, …),
each a p5 `sketch.js` with its `parameters.json` declaration. Check one with
`npm run visual:check`.
