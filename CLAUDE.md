# CLAUDE.md — BookShelf API

## What this is

REST API for BookShelf: personal libraries with reading status and statistics, a
shared book catalog, a used-book marketplace with simulated payments, accounts with
roles and companies, an audit log and a playground of switchable test bugs.
Node.js + TypeScript + Express + TypeORM + PostgreSQL, JWT auth, Swagger docs.
Deployed on Render; the frontend lives in a separate repo (`bookshelf-frontend`,
GitHub Pages).

The project is intentionally **pre-1.0**.

## Layout

Code is split into bounded contexts in `src/contexts/<context>/`, each with its own `routes.ts`,
`models/` and an `index.ts` that is its public surface: other contexts import only from that `index.ts`.

## Conventions (follow these when changing code)

- **Errors:** services throw the `AppError` subclasses in `src/shared/errors.ts`. The central `errorHandler` turns them into
  `{ error, code, details? }` with `code` in `SCREAMING_SNAKE_CASE`. Never build
  error responses by hand in a controller.
- **Async route handlers:** always wrap with `asyncHandler(...)` in the route file
  so rejections reach the error handler.
- **Validation:** request shape is validated by Zod schemas via the `validate`
  middleware (`validate({ body, params })`). Services assume the input is already
  the right shape and only enforce **business rules** (uniqueness, "not in the
  future", ownership). Export input types as `z.infer<typeof schema>`.
- **Config:** read configuration only from the `env` object in `src/config/env.ts`.
  Do not sprinkle `process.env.*` elsewhere.
- **Services:** `export class XService` with `private static get repository()` and
  static async methods. They return domain data (an entity or `{ items, pagination }`),
  never HTTP concerns.
- **Controllers:** a plain object of async methods. Read the user id as
  `req.userId as string`. Shape the response: `{ message, <resource> }` for
  mutations, `{ <resource> }` / `{ <resource>s, pagination }` for reads.
- **`sortBy` / dynamic column names:** must go through an allow-list
  (`SORTABLE_COLUMNS`) before touching a query.
- **Swagger:** every route gets a `@swagger` JSDoc block above it.

## Commands

| Command | Notes |
|---|---|
| `npm run dev` | watch mode |
| `npm run build` / `npm start` | compile to `dist/` then run |
| `npm run test:unit` | unit tests only, no DB — run before every commit |
| `npm test` | full suite + coverage — **needs PostgreSQL**: `docker compose up -d db`, then `npm test -- --runInBand`, then `docker compose down` |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` / `npm run lint:fix` | ESLint over `src` + `tests` |
| `npm run format` | Prettier |

CI (`.github/workflows/ci.yml`) runs lint + typecheck + tests (Postgres service,
`--runInBand`) on every push and PR. Keep it green.

## Git & releases

- Conventional Commits (`type(scope): ...`), matching the existing history.
- `master` **auto-deploys to Render**. A breaking API change also affects the
  deployed frontend — flag it.
- Versioning: SemVer + [Keep a Changelog](https://keepachangelog.com). Keep
  `CHANGELOG.md`'s `[Unreleased]` section current; releases are cut from `v*` tags
  and published as GitHub Releases. See the `cut-release` skill.

## Gotchas

- Running the tests needs PostgreSQL; see the `db-and-tests` skill.
- `master` protection is the "Protect master" ruleset (active, mirrors `.github/rulesets/protect-master.json`):
  it blocks deletion and force-push only. Direct pushes are allowed and CI is not a required check. Keep the
  JSON in sync if the ruleset changes.
- Schema changes need a migration in `src/migrations` (`npm run migration:generate`); `DB_SYNC` no longer
  exists. Migrations run on startup outside `NODE_ENV=test`.
- Payments are **simulated only** and must stay that way: never add a real payment SDK (ESLint blocks it), never
  make the Pix code a valid BR Code, and keep production off unless `ALLOW_SIMULATED_PAYMENTS=true`.
  See `docs/architecture.md`.

## Board

Work is tracked in the Dandori project `TSD`, shared by the API and the frontend. Every card gets an `epic` saying where it lands: `API`, `Frontend` or `API + Frontend`.
