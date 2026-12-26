<div align="center">

<img src="docs/assets/virtual-office-logo.png" alt="Virtual Office isometric studio logo" width="120">

# <img src="docs/assets/vo-heading.svg" alt="" width="36">Virtual Office

*A local 3D virtual office and multi-provider workspace for orchestrating AI coding agents.*

![Node.js >=22.13](https://img.shields.io/badge/node-%3E%3D22.13-c46d49) ![Fastify 5](https://img.shields.io/badge/fastify-5-c46d49) ![React 19 + Three.js](https://img.shields.io/badge/react%2019-three.js-8c6b4f) ![SQLite node:sqlite](https://img.shields.io/badge/storage-node%3Asqlite-8c6b4f)

</div>

Virtual Office (`virtualoffice`) is a local-first TypeScript web application that turns AI coding sessions into an interactive 3D studio and multi-agent control room. Instead of juggling separate terminal tabs across Claude, Codex, OpenCode, and Gemini/Antigravity, developers can hire specialist agents, review tool approvals, share attachments or voice recordings, open embedded CLI terminals, and watch live tool activity from one browser workspace.

## <img src="docs/assets/vo-heading.svg" alt="" width="28">Contents

- [Features](#features)
- [Architecture & Tech Stack](#architecture--tech-stack)
- [Prerequisites & Environment Variables](#prerequisites--environment-variables)
- [Local Development Setup](#local-development-setup)
- [API Endpoints & Key Workflows](#api-endpoints--key-workflows)
- [Testing & Deployment](#testing--deployment)
- [Troubleshooting](#troubleshooting)
- [Contributing & Support](#contributing--support)

## <img src="docs/assets/vo-heading.svg" alt="" width="28">Features

- **Multi-provider orchestration**: Built-in Claude adapter (`@anthropic-ai/claude-agent-sdk`) plus automatic binary detection for Codex (`codex`), OpenCode (`opencode`), Antigravity (`agy`), and Gemini CLI (`gemini`), with automatic provider session synchronization every 30 seconds.
- **Dual synchronized views**: Run conversations, approval cards, slash commands, model/mode/effort controls, and file or audio attachments in `/workspace`, or monitor animated agent desks and tool activity in the Three.js 3D studio at `/office` via `BroadcastChannel("virtual-office")`.
- **Embedded agent terminals**: Attach directly to an employee's interactive provider CLI over WebSocket (`/ws/terminal/:employeeId`) powered by `node-pty` and `@xterm/xterm`.
- **World themes & lighting moods**: Switch between four built-in 3D environments (`Virtual Office`, `Western Camp`, `Horror Office`, and `Metal Concert`) with day and evening palettes defined in [registry.ts](apps/web/src/scene/themes/registry.ts).
- **Office Media TV**: Play Spotify, YouTube / YouTube Music, or Apple Music embeds and save reusable media presets directly on the in-office screen.
- **Local-first security**: Binds to `127.0.0.1` by default, validates `Host` and `Origin` headers on requests, and enforces a 32-byte hex auth token with constant-time comparison.

## <img src="docs/assets/vo-heading.svg" alt="" width="28">Architecture & Tech Stack

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#c46d49", "primaryTextColor": "#fffaf4", "primaryBorderColor": "#c46d49", "lineColor": "#8c6b4f"}}}%%
flowchart LR
  Web["Web Client (React 19, Three.js, xterm.js)"] -->|"HTTP /api & WS /ws"| Server["Fastify Server (apps/server)"]
  Web -->|"WS /ws/terminal/:employeeId"| PTY["Terminal Manager (node-pty)"]
  Server --> Service["OfficeService (Domain & Sync)"]
  Service --> DB["SQLite (node:sqlite)"]
  Service --> Adapters["Agent Adapters (Claude, Codex, OpenCode, Gemini/Agy)"]
  PTY --> Adapters
```

Virtual Office is organized as an npm workspace with two packages:

| Path | Role | Key Technologies |
| :--- | :--- | :--- |
| [apps/server/src/http](apps/server/src/http) | Fastify REST API, WebSocket streams, static SPA hosting, and token/host guards | Fastify 5, `@fastify/websocket`, `@fastify/static` |
| [apps/server/src/agents](apps/server/src/agents) | Provider adapters, binary availability checks, session catalogs, and usage parsers | `@anthropic-ai/claude-agent-sdk`, CLI JSONL adapters |
| [apps/server/src/office](apps/server/src/office) | Core office domain types, application service, attachment handling, and ports | TypeScript 7, Zod 4 |
| [apps/server/src/persistence](apps/server/src/persistence) | Local persistence for agents, employees, messages, approvals, projects, and media | Built-in `node:sqlite` (`DatabaseSync`) |
| [apps/server/src/terminal](apps/server/src/terminal) | PTY lifecycle and protocol bridge for embedded agent CLIs | `node-pty` |
| [apps/web/src/views](apps/web/src/views) | Workspace chat, sidebar, modals, media drawer, toolbox, and terminal panel | React 19, `react-markdown`, `remark-gfm`, `@xterm/xterm` |
| [apps/web/src/scene](apps/web/src/scene) | Interactive 3D office room, character species, lighting moods, and world themes | Three.js, `@react-three/fiber`, `@react-three/drei` |
| [apps/web/src/state](apps/web/src/state) | Client state reducer, WebSocket sync, catalog store, and cross-window routing | React Context, `BroadcastChannel` |

Further design documentation lives in [docs/architecture/api-contract.md](docs/architecture/api-contract.md), [docs/superpowers/specs](docs/superpowers/specs), and [docs/userstories](docs/userstories).

## <img src="docs/assets/vo-heading.svg" alt="" width="28">Prerequisites & Environment Variables

### <img src="docs/assets/vo-heading.svg" alt="" width="22">Prerequisites

- **Node.js `>=22.13`** (required by `package.json` and the built-in `node:sqlite` module).
- **Native build tools (`g++`, `make`, `python3`)** if `node-pty` needs to compile on your platform during `npm ci`.
- **Provider CLIs (optional)**: Claude runs via the bundled SDK (and uses `claude` for embedded terminal sessions). Install `codex`, `opencode`, `agy`, or `gemini` on your `PATH` to enable those providers.

### <img src="docs/assets/vo-heading.svg" alt="" width="22">Environment Variables

| Variable | Description | Default |
| :--- | :--- | :--- |
| `OFFICE_HOST` | Network interface the Fastify server binds to | `127.0.0.1` |
| `OFFICE_PORT` | HTTP/WebSocket port (also read by Vite's dev proxy in [vite.config.ts](apps/web/vite.config.ts)) | `4317` |
| `OFFICE_DB` | Path to the SQLite database file (attachments are stored beside it in `attachments/`) | `./data/office.sqlite` |
| `OFFICE_TOKEN` | Explicit authentication token; when unset, a random 32-byte hex token is generated at startup | Auto-generated |
| `OFFICE_DEV_ORIGIN` | Additional allowed `Origin` header for CORS during frontend hot-reload development | Unset |
| `VO_VERSION` | Image tag referenced by [docker-compose.yml](docker-compose.yml) | `dev` |

> [!IMPORTANT]
> Never commit, paste into pull requests, or share screenshots containing the startup `?token=<token>` URL or `OFFICE_TOKEN` value.

## <img src="docs/assets/vo-heading.svg" alt="" width="28">Local Development Setup

Install locked workspace dependencies from the repository root:

```bash
npm ci
```

Build the web client and start the local server:

```bash
npm start
```

Open the startup URL printed in the terminal (for example, `http://127.0.0.1:4317/?token=<token>`).

### <img src="docs/assets/vo-heading.svg" alt="" width="22">Frontend Hot Reload

Run the server and Vite dev server in two separate terminals:

```bash
# Terminal 1: Fastify API and WebSocket server
OFFICE_DEV_ORIGIN=http://localhost:5173 npm run start -w apps/server
```

```bash
# Terminal 2: Vite dev server (proxies /api and /ws to OFFICE_PORT)
npm run dev -w apps/web
```

Open `http://localhost:5173/?token=<token>` using the token printed by Terminal 1.

### <img src="docs/assets/vo-heading.svg" alt="" width="22">Workspace Scripts

| Command | Description |
| :--- | :--- |
| `npm start` | Builds `apps/web` into `apps/web/dist/` and starts `apps/server` via `tsx src/main.ts` |
| `npm run build` | Builds the React + Three.js web client into `apps/web/dist/` |
| `npm run typecheck` | Runs `tsc --noEmit` across `apps/server` and `apps/web` |
| `npm test` | Runs Vitest suites in both `apps/server` and `apps/web` |

## <img src="docs/assets/vo-heading.svg" alt="" width="28">API Endpoints & Key Workflows

### <img src="docs/assets/vo-heading.svg" alt="" width="22">Client Routes

- `/` redirects to `/workspace` while preserving query parameters (`?token=...`).
- `/workspace` opens the chat, sidebar, approvals, and embedded terminal interface (supports `?employee=<id>`).
- `/office` opens the 3D Virtual Office view.

### <img src="docs/assets/vo-heading.svg" alt="" width="22">Authentication

Protected `/api/*` endpoints require `Authorization: Bearer <token>`. WebSocket connections (`/ws`, `/ws/terminal/:employeeId`) and inline attachment downloads (`GET /api/attachments/:id`) accept `?token=<token>` or the `Authorization` header.

<details>
<summary>HTTP and WebSocket Endpoint Reference (from apps/server/src/http/app.ts)</summary>

| Method & Path | Purpose |
| :--- | :--- |
| `GET /api/state` | Fetch current bosses, agents, employees, projects, media state, and pending approvals |
| `POST /api/sync` | Trigger provider session synchronization across installed CLIs |
| `GET /api/models` | List discovered provider models |
| `GET /api/agents` | List configured team agents |
| `POST /api/agents` | Create a team agent profile |
| `PATCH /api/agents/:id` | Update a team agent's name, species, role, job title, model, mode, or effort |
| `DELETE /api/agents/:id` | Remove a team agent |
| `POST /api/employees` | Hire/start a new employee session in a working directory |
| `PATCH /api/employees/:id` | Update an employee's profile or model/mode/effort settings |
| `DELETE /api/employees/:id` | Delete an employee session |
| `GET /api/employees/:id/messages` | List messages with provider catch-up sync |
| `POST /api/employees/:id/messages` | Send a user message (with optional attachments) to an employee |
| `POST /api/employees/:id/stop` | Stop an active employee run |
| `GET /api/catalog` | Fetch slash commands and specialist roles for a `workingDirectory` |
| `GET /api/employees/:id/catalog` | Fetch slash commands and specialist roles for a specific employee |
| `GET /api/attachments/:id` | Stream a stored image, audio, or file attachment |
| `POST /api/bosses/:id/resume` | Resume a provider boss currently on break |
| `POST /api/approvals/:id/decision` | Approve, approve for session, or reject a pending tool/plan/question approval |
| `GET /api/media` | Fetch Office Media TV playback state and presets |
| `PUT /api/media/playback` | Start or update Office Media TV playback |
| `DELETE /api/media/playback` | Clear active Office Media TV playback |
| `POST /api/media/presets` | Save a media preset |
| `DELETE /api/media/presets/:id` | Delete a media preset |
| `WS /ws` | Subscribe to real-time office events (`employee_updated`, `message_delta`, `approval_requested`, etc.) |
| `WS /ws/terminal/:employeeId` | Attach an interactive PTY terminal to an employee's provider CLI |

</details>

See [docs/architecture/api-contract.md](docs/architecture/api-contract.md) for payload types and error codes.

## <img src="docs/assets/vo-heading.svg" alt="" width="28">Testing & Deployment

### <img src="docs/assets/vo-heading.svg" alt="" width="22">Running Tests and Type Checks

Run full type checks and Vitest suites across both workspaces:

```bash
npm run typecheck
npm test
```

Run a focused server test file:

```bash
npm test -w apps/server -- test/http/api.test.ts
```

### <img src="docs/assets/vo-heading.svg" alt="" width="22">Running with Docker

A multi-tool container image is defined in [Dockerfile](Dockerfile) (Node 24 slim with `@anthropic-ai/claude-code` and `@openai/codex` installed globally) alongside [docker-compose.yml](docker-compose.yml):

```bash
docker compose up --build
```

> [!TIP]
> [docker-compose.yml](docker-compose.yml) binds `127.0.0.1:4317`, mounts host provider config directories (`~/.claude`, `~/.codex`, `~/.gemini`, `~/.config/opencode`), and includes a host projects volume path (`/run/media/pumba/Proyects`). Update those volume mounts and optionally set `OFFICE_TOKEN` to match your environment before running `docker compose up`.

## <img src="docs/assets/vo-heading.svg" alt="" width="28">Troubleshooting

- **"Open the office using the link printed in the terminal."**: The web client requires the session token in the URL query string (`?token=<token>`) on first load ([App.tsx](apps/web/src/App.tsx)). Copy the full startup URL printed by the server.
- **`403 forbidden_host` or `403 forbidden_origin`**: Requests must target `127.0.0.1:<port>` or `localhost:<port>`. When running Vite in dev mode, start the server with `OFFICE_DEV_ORIGIN=http://localhost:5173` ([security.ts](apps/server/src/http/security.ts)).
- **A provider boss is unavailable**: Non-Claude bosses are enabled automatically only when their executable (`codex`, `opencode`, `agy`, or `gemini`) is found on `PATH` ([binary-availability.ts](apps/server/src/agents/binary-availability.ts)).
- **`409 terminal_active` when sending a chat message**: Close the employee's embedded terminal session before resuming chat-driven turns so the two interfaces do not contend over the same provider session.

## <img src="docs/assets/vo-heading.svg" alt="" width="28">Contributing & Support

- **Maintainer**: [ronald32acunadev](https://github.com/ronald32acunadev)
- **Bug Reports & Help**: Open an issue on the [GitHub issue tracker](https://github.com/ronald32acunadev/virtualoffice/issues).
- **Pull Requests**: Contributions are welcome. Follow [AGENTS.md](AGENTS.md): use Conventional Commits (for example, `fix(web): bind controls to active theme variables`), add Vitest regression tests for changed behavior, verify with `npm run typecheck` and `npm test`, and include screenshots or a short recording for visible UI changes.
