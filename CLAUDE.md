# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**Primary authoritative source**: [AGENTS.md](./AGENTS.md) contains the full contribution guidelines (RSN, ESLint, DCO sign-off, challenge-development constraints, skills) shared by all AI assistants working on this repo. Read it first. This file adds Claude Code-specific command references and architecture notes that AGENTS.md doesn't spell out.

**Skill Discovery**: Before performing any task, check if a matching skill exists by reading the `Skills` section of [AGENTS.md](./AGENTS.md). If a relevant skill is found, read and follow its `SKILL.md` from `.ai/skills/` before proceeding.

## Commands

```bash
npm install              # also builds frontend + server once (postinstall)
npm run serve:dev        # dev mode: tsx watch (server) + ng serve (frontend), concurrently, hot reload
npm start                # runs the compiled build (node build/app) — requires `npm run build` first
npm run build             # build:frontend (ng build) + build:server (tsc)

npm run lint              # server ESLint + config lint + frontend ng lint + stylelint (scss)
npm run lint:fix

npm test                  # test:frontend && test:server && test:api, in that order
npm run test:frontend     # Angular/Vitest unit tests (cd frontend && ng test)
npm run test:server       # Node built-in test runner over test/server/**/*.unit.test.ts
npm run test:api          # Supertest integration tests over test/api/**/*.test.ts (spins up app in-memory)
npm start & npm run test:e2e   # Cypress E2E — needs the server already running on :3000

npm run rsn                # Refactoring Safety Net check (required after touching challenge-related code)
npm run rsn:update         # regenerate the RSN cache after an intentional challenge-code change
```

Running a single test:
```bash
# one server unit test file
node --import ./test/server/helpers/test-env.mjs --import tsx --test --test-force-exit test/server/insecurity.unit.test.ts

# one API integration test file
node --import ./test/api/helpers/test-env.mjs --import tsx --test --test-force-exit test/api/deluxe.test.ts

# one frontend unit test
cd frontend && npx vitest run src/app/login/login.component.spec.ts

# one Cypress spec (server must already be running)
npx cypress run --spec test/cypress/e2e/login.spec.ts
```

## Architecture

Juice Shop is a single deployable: an **Angular SPA** served as static assets by an **Express/Node API server**, backed by **SQLite via Sequelize** for relational data and an in-process **MarsDB** (Mongo-like) store for a few NoSQL-flavored collections (product reviews, memories).

- `server.ts` is the real entry point (`app.ts` just calls its `start()`). It builds the Express app in one large `configureApp()` function: security headers → i18n → auth middleware → route mounting → error handling, then calls `sequelize.sync({ force: true })` and `datacreator()` to rebuild and reseed the DB **on every startup** — there is no persistent DB state between runs.
- Two API styles coexist:
  - **Hand-written REST endpoints** under `/rest/*`, implemented one-file-per-endpoint in `routes/` (`login.ts`, `basket.ts`, `search.ts`, `2fa.ts`, `chat.ts`, ...).
  - **Auto-generated CRUD** under `/api/*`, produced by `finale-rest` directly from the Sequelize models (see the `autoModels` loop in `server.ts`). Per-route authorization (`security.isAuthorized()`, `security.denyAll()`, etc.) and `.before`/`.after` hooks (e.g. on-the-fly i18n translation of product/challenge/hint text) are bolted onto these generated resources individually — when changing access rules for `/api/*`, look at the route-guard block above the `autoModels` loop, not inside the model files.
- `models/` — Sequelize models plus `relations.ts` (associations) and `index.ts` (Sequelize instance bootstrap). `data/datacreator.ts` seeds all tables from `data/static/*.yml` (`users.yml`, `challenges.yml`, `deliveries.yml`, `securityQuestions.yml`) on startup.
- `lib/insecurity.ts` is the (intentionally weak in places) auth/JWT module used throughout `routes/` and `server.ts` middleware — check it before changing anything auth-related.
- `config/*.yml` — deployment flavors (`default.yml`, `ctf.yml`, `juicebox.yml`, `defcon33.yml`, ...) loaded via the `config` npm package; `lib/config.schema.ts` is the Zod schema for it.
- `frontend/src/app/` — standard Angular app, one folder per feature/route (`basket/`, `login/`, `administration/`, `score-board/`, ...), with `Services/` wrapping REST calls and `Models/` for API-payload interfaces. `app.routing.ts` / `app.guard.ts` define routes and guards.

### The challenge/CTF layer

This is what makes Juice Shop more than a shop app, and it cuts across almost every backend file:

- `data/static/challenges.yml` is the single source of truth for every challenge (key, difficulty, hints, category).
- Solve-detection is spread across `routes/verify.ts` (middleware that checks requests against challenge conditions), `lib/challengeUtils.ts` / `lib/codingChallenges.ts`, and the `ChallengeModel` — a challenge is "solved" by flipping a DB row, which the frontend picks up via `challenge-solved-notification` / `score-board`.
- Vulnerable code is annotated inline with `// vuln-code-snippet start|vuln-line|neutral-line|hide-line|end <challengeKey>` markers (see `server.ts` for many examples). These markers are what feed the "View/Fix It" coding challenges in `data/static/codefixes/`.
- **The Refactoring Safety Net (`rsn/`)** snapshots the vuln-code-snippet-marked code so unrelated refactors don't silently break a challenge. Any change touching code inside a `vuln-code-snippet` block requires `npm run rsn`; if it fails and the change was intentional, run `npm run rsn:update` **and** manually mirror the change into the matching file(s) under `data/static/codefixes/` (per AGENTS.md).

### Testing layout

- `test/server/**/*.unit.test.ts` — Node built-in test runner, unit-level, no HTTP.
- `test/api/**/*.test.ts` — Supertest against a full in-memory app instance (`createApp({ inMemoryDb: true })` in `server.ts`).
- `frontend/src/**/*.spec.ts` — Vitest, run through Angular's `ng test`.
- `test/cypress/e2e/**.spec.ts` — Cypress E2E, generally one spec per challenge; requires the app running on `localhost:3000`.
