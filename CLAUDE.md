# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Virtual Office: a local web app that runs coding agents (Claude, Codex, OpenCode, Gemini/Antigravity) as "employees" in a 3D office. Each provider is a "boss" (`BossId = "claude" | "codex" | "opencode" | "gemini"`) that hires employees. Every employee is a live agent session with chat, approvals, tool activity, usage telemetry and an embedded terminal.

npm workspaces monorepo, Node >= 22.13 (uses `node:sqlite`), ESM, TypeScript run directly via `tsx` (no server build step).

- `apps/server`: Fastify + `@fastify/websocket`, `node-pty`, `@anthropic-ai/claude-agent-sdk`, zod.
- `apps/web`: React 19 + Vite, react-three-fiber scene, xterm.js terminal.

## Commands

```bash
npm install
npm start              # builds web, then serves it from the server on 127.0.0.1:4317 (prints URL with token)
npm run typecheck      # both workspaces
npm test               # both workspaces (vitest)

# Single workspace / single file / single test
npm test -w apps/server
npm test -w apps/server -- test/office/chat.test.ts
npm test -w apps/server -- -t "test name pattern"
npm test -w apps/web -- src/state/routing.test.ts

# Web dev with HMR: run the server with OFFICE_DEV_ORIGIN, then open Vite with the printed token
OFFICE_DEV_ORIGIN=http://localhost:5173 npm run start -w apps/server
npm run dev -w apps/web   # open http://localhost:5173/?token=<token>
```

Server tests live in `apps/server/test/**/*.test.ts`. Web tests are colocated as `*.test.ts` next to the source in `apps/web/src`.

Env vars (read in `apps/server/src/server.ts`): `OFFICE_HOST` (default `127.0.0.1`), `OFFICE_PORT` (default `4317`), `OFFICE_DB` (default `data/office.sqlite`; `:memory:` disables auto-sync), `OFFICE_TOKEN` (default: random per launch), `OFFICE_DEV_ORIGIN`.

## Docker

```bash
docker compose up -d --build --force-recreate
docker logs virtualoffice 2>&1 | grep "Virtual Office:" | tail -n 1   # URL with token
```

The compose file binds `127.0.0.1:4317`, mounts the host's agent configs (`~/.claude`, `~/.codex`, `~/.gemini`, opencode dirs), the `agy`/`opencode` binaries, project folders, and `./data` for the SQLite DB. Don't run a bare-metal server on 4317 while the container is up.

## Server architecture (hexagonal)

`apps/server/src/server.ts` is the composition root. It wires every adapter into `OfficeService` and is the place to look to see what is real vs. injected.

- `office/domain/`: pure types and rules (`types.ts` is the shared model; also names, media, provider models, tool activity).
- `office/ports/`: interfaces the application depends on: `AgentAdapter` + `AgentSink` (agent-adapter.ts), `OfficeRepository`, `EventBus`, `SessionCatalog`, `CatalogProvider`, `TerminalGuard`.
- `office/application/office-service.ts`: the single application service (~1800 lines). It owns employee lifecycle, chat routing, approvals, sync with provider session stores, recovery on startup, and emits `ServerEvent`s on the event bus.
- `agents/<provider>/`: one `AgentAdapter` and one `SessionCatalog` per provider.
  - Claude uses the Agent SDK in-process (`claude-agent-adapter.ts`, with message/approval mapping and a push queue).
  - Codex, Gemini, Antigravity (`agy`) and OpenCode spawn their CLIs and parse JSONL via the shared `agents/cli-jsonl-adapter.ts`.
  - Session catalogs read each provider's on-disk session store so sessions created outside the app are imported (two-way sync, periodic auto-sync).
  - Adapters are registered only if their binary is on PATH (`binary-availability.ts`). `agy` takes precedence over `gemini` for the `gemini` boss.
- `persistence/sqlite/`: `SqliteOfficeRepository` on `node:sqlite` `DatabaseSync`, including schema migrations (see `test/persistence/migration.test.ts`).
- `http/app.ts`: REST routes under `/api/*`, the event WebSocket at `/ws`, and terminal WebSockets at `/ws/terminal/:employeeId`. Also serves `apps/web/dist`.
- `http/security.ts`: every request checks `Host`; `/api` and `/ws` check `Origin` and require the token (`Authorization: Bearer` for HTTP, `?token=` for WebSockets and attachment GETs).
- `terminal/`: `node-pty` sessions that open the provider CLI on an employee's session. `TerminalGuard` prevents chat and terminal from driving the same session at once.

Agent adapter contract: an adapter receives `StartParams` and an `AgentSink`, and reports back through the sink (`onSessionStarted`, `onMessage`, `onDelta`, `onTurnFinished`, `onFailed`, `onCatalog`, `onUsage`, `requestApproval`). `requestApproval` must resolve `expired` (never approve) when its signal aborts.

Testing: `test/helpers/harness.ts` builds an `OfficeService` with an in-memory SQLite repo, `FakeSdk` for Claude, and `fake-cli-process.ts` for CLI-based adapters. Prefer it over hand-wiring.

## Web architecture

- Two views by path (`state/routing.ts`): `/workspace` (chat/sidebar UI, `views/WorkspaceView.tsx`) and `/office` (3D scene, `views/OfficeView.tsx`). Any other path redirects to `/workspace`, keeping the query string. The token comes from `?token=` and is kept in memory/sessionStorage.
- `api/`: REST client and the client-side copy of the API types.
- `state/`: `OfficeProvider.tsx` holds the live state fed by the `/ws` event stream (reduced in `officeReducer.ts`). Logic lives in small pure modules with colocated tests (`agentView`, `activityGroups`, `catalogStore`, `routing`, ...). Keep it that way: put logic in `state/*.ts` and test it there, not in components.
- `scene/`: react-three-fiber office: characters, layout, camera, media TV, and pluggable themes under `scene/themes/` (registry + environments).
- `views/` are screens/panels; `ui/` holds small reusable components.

## Docs

- `docs/architecture/api-contract.md`: the shared server/web API contract (routes, types, events, security). Update it when changing the API.
- `docs/userstories/<feature>/README.md`: feature specs. Read the relevant one before working on that feature.
- `docs/superpowers/specs/`: dated design docs behind the larger features.
