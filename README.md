# Two Lanterns

A cooperative detective game for exactly two players. Each player sees half of
the case and neither can finish alone: the evidence, the briefings and the
answers are split so that the only way through is to talk to each other.

Built with Next.js, React, TypeScript, Tailwind, Socket.IO, PostgreSQL and
Prisma, in a Clean Architecture layout.

## Layout

```
prisma/          schema and migrations
server.ts        entry point: Next.js and Socket.IO on one port
src/
  domain/        rules: rooms, the game engine, cases, puzzle checkers
  application/   use cases and the ports they depend on
  infrastructure/ Prisma, sockets, HTTP, configuration, content catalog
  content/cases/ the cases themselves, as data
  presentation/  React components and hooks
  shared/        the typed contract between browser and server
tests/           integration tests: a real server, database and sockets
```

The domain layer has no dependencies. Everything outside it depends inwards.

## Running it

Requires Node (see `.nvmrc`) and PostgreSQL.

```bash
npm install
cp .env.example .env     # then set SESSION_SECRET and DATABASE_URL
npx prisma migrate deploy
npm run dev
```

The game is at `http://localhost:3000`. To play, open it in two different
browsers, or one normal and one private window, so each gets its own session.

## Tests

```bash
npm run typecheck
npm test                 # unit tests: rules, engine, content
npm run test:integration # starts a real server and plays the game over sockets
```

The integration suite needs its own database, created once:

```sql
CREATE DATABASE detective_test OWNER detective;
```

It wipes whatever it is pointed at, so it refuses to run unless the database
name contains `test` and differs from `DATABASE_URL`. Override the address with
`TEST_DATABASE_URL`.

## Deploying

This needs a host that keeps a process alive. The game serves WebSockets, and
presence, command ordering and per-connection rate limiting all live in the
running process, so a serverless platform will not work. Any container host
will: the `Dockerfile` builds a production image.

Set these in the environment:

| Variable | |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `SESSION_SECRET` | 32+ random characters; changing it signs every player out |
| `APP_ORIGIN` | the public origin, e.g. `https://example.com`. Required in production: it is what lets the server refuse cross-site socket connections |
| `PORT`, `HOST` | default to `3000` and `0.0.0.0` in the image |

Run migrations as a release step, before the new version starts serving:

```bash
npm run migrate:deploy
```

`GET /api/health` returns 200 when the process can reach its database and 503
when it cannot. Point the host's health check at it.

The server handles `SIGTERM`: it stops accepting connections, closes the open
sockets and releases the database before exiting, so a deploy does not cut a
game off mid-write.

One thing to know before scaling past a single instance: presence, command
ordering and rate limiting are per-process, so two instances would each see
half the picture. Running more than one means moving those to Redis and adding
sticky sessions first.

### Free hosting: Render and Neon

This costs nothing and needs no card. The trade is that a free Render service
spins down after 15 minutes without traffic and takes about a minute to wake,
so whoever arrives first waits. Nothing is lost: game state lives in Postgres
and clients resync when their socket reconnects.

1. **Database.** Create a free project at [Neon](https://neon.com), region
   AWS Singapore (`aws-ap-southeast-1`), the nearest one to South Asia. Copy
   the direct connection string, the one whose host does NOT contain `-pooler`.
   Prisma takes an advisory lock when it migrates, which the pooler does not
   support, and one long-running server does not need pooling anyway. The free
   plan is permanent and needs no card, but a project left untouched for 90
   days may be deleted.
2. **Migrate it**, from your machine, once per schema change:

   ```bash
   DATABASE_URL="<your Neon string>" npm run migrate:deploy
   ```

   Render's free plan has no pre-deploy hook, so migrations are run by hand.
3. **Service.** At [Render](https://render.com): New → Blueprint, point it at
   this repository. `render.yaml` sets up a free Docker web service in
   Singapore with a health check on `/api/health`.
4. **Two variables** in the Render dashboard: `DATABASE_URL`, the Neon string;
   and `APP_ORIGIN`, the URL Render gives the service, e.g.
   `https://two-lanterns.onrender.com`. `SESSION_SECRET` is generated for you.

Do not use Render's own free Postgres: it is deleted 30 days after creation.

### Fly.io

Fly is not free. A personal account gets $5 of usage a month, which one small
always-on machine fits inside at the time of writing, but a card must be on
file and anything beyond the allowance is billed.

Install the CLI first. On Windows the command is `flyctl`; macOS and Linux also
alias it to `fly`.

```bash
winget install Fly-io.flyctl    # Windows; or: brew install flyctl
flyctl auth login               # or `flyctl auth signup` for a new account
```

`fly.toml` is set up for this: one machine that is never parked, a health check
on `/api/health`, and migrations as the release command. Change `app` to a name
you own and `primary_region` to the region nearest your players.

```bash
flyctl launch --no-deploy          # claims the app name, keeps this fly.toml
flyctl postgres create             # or bring your own database
flyctl postgres attach <db-name>   # sets DATABASE_URL for you
```

Then set the two secrets Fly cannot work out for you, and deploy:

```bash
flyctl secrets set SESSION_SECRET="$(node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))")"
flyctl secrets set APP_ORIGIN="https://<your-app>.fly.dev"
flyctl deploy
```

Keep it at a single machine (`flyctl scale count 1`), for the reason given just above.

## Branches

`main` is production, `develop` is integration, and features land on
`feature/*` branches that merge into `develop`.
