<div align="center">

# Virtual Office

*A local-first 3D office and workspace for orchestrating multi-provider AI coding agents from one browser hub.*

![Node >=22.13](https://img.shields.io/badge/Node-%3E%3D22.13-c46d49)
![TypeScript 7](https://img.shields.io/badge/TypeScript-7.0-8c6b4f)
![Fastify 5](https://img.shields.io/badge/Fastify-5-c46d49)
![React 19 + Three.js](https://img.shields.io/badge/React_19_+_Three.js-WebGL-8c6b4f)

</div>

**Virtual Office** (`virtualoffice`) runs a local Node.js server and React/Three.js client that turns your installed AI coding CLIs—**Claude Code**, **Codex**, **OpenCode**, and **Antigravity / Gemini CLI**—into a team of interactive agents working across your repositories. Instead of juggling disconnected terminal tabs, you manage tasks, approvals, embedded PTY terminals, voice/file attachments, usage limits, and live 3D agent activity from a single token-authenticated local workspace.

## Contents

- [Key Features](#key-features)
- [Architecture & Tech Stack](#architecture--tech-stack)
- [Prerequisites & Environment Variables](#prerequisites--environment-variables)
- [Getting Started](#getting-started)
- [Usage & API Overview](#usage--api-overview)
- [Testing & Development](#testing--development)
- [Documentation](#documentation)
- [Troubleshooting & Support](#troubleshooting--support)
- [Maintainer & Contributing](#maintainer--contributing)

## Key Features

- **Multi-provider agent orchestration**: Automatically detects available local binaries (`claude` via `@anthropic-ai/claude-agent-sdk`, `codex`, `opencode`, and `agy` or `gemini`) and routes tasks, models, execution modes, and reasoning effort per provider.
- **Dual synchronized views**: Manage conversations, approvals, slash commands, attachments, and terminals in `/workspace`, and watch live agent states and tool activities unfold in the 3D `/office` view—synced across browser windows via `BroadcastChannel`.
- **Two-way provider session auto-sync**: Periodically imports and reconciles local provider sessions every 30 seconds (or on demand via `POST /api/sync`), grouping projects across providers.
- **Interactive approvals & embedded terminals**: Approve or reject tool permissions, plans, and structured agent questions in real time, or drop straight into a live `node-pty` CLI session via xterm.js (`/ws/terminal/:employeeId`).
- **Voice notes, file attachments & Office Media TV**: Record inline audio, attach images/files (served safely with `nosniff`), and stream Spotify, YouTube Music, or Apple Music presets on the in-office TV.
- **Customizable 3D worlds & avatars**: Switch between four themed 3D environments (`office`, `western`, `horror`, `metal`) with day/evening moods and six agent species (`wolf`, `dog`, `fox`, `cat`, `bear`, `human`).

## Architecture & Tech Stack

The repository is an npm workspace monorepo containing two packages:

- [`apps/server`](apps/server/package.json) (`@virtualoffice/server`): Fastify 5 HTTP and WebSocket API, SQLite persistence via Node's built-in `node:sqlite`, `node-pty` terminal sessions, Zod validation, and provider adapters.
- [`apps/web`](apps/web/package.json) (`@virtualoffice/web`): Vite 8 + React 19 SPA with React Three Fiber (`@react-three/fiber`, `@react-three/drei`, Three.js), xterm.js (`@xterm/xterm`), and Markdown rendering (`react-markdown`, `remark-gfm`).

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#c46d49", "primaryTextColor": "#fffaf4", "primaryBorderColor": "#8c6b4f", "lineColor": "#8c6b4f"}}}%%
flowchart LR
  User["Browser (/workspace & /office)"] -->|"HTTP + WS"| Server["Fastify Server (apps/server)"]
  Server -->|"node:sqlite"| DB[("SQLite + Attachments")]
  Server -->|"SDK / CLI"| Agents["AI Providers (Claude, Codex, OpenCode, Antigravity/Gemini)"]
  Server -->|"node-pty"| PTY["Embedded Terminal (/ws/terminal)"]
  Server -->|"30s Auto-Sync"| Sessions["Local Provider Session Catalogs"]
```

## Prerequisites & Environment Variables

### Requirements

- **Node.js `>=22.13`** (required by `package.json` `engines` and `node:sqlite`) and **npm**.
- Native build toolchain (`g++`, `make`, `python3`) for compiling `node-pty` during `npm install`.
- At least one supported AI CLI authenticated on your machine:
  - **Claude Code** (`claude`, backed by `@anthropic-ai/claude-agent-sdk`)
  - **OpenAI Codex** (`codex`)
  - **OpenCode** (`opencode`)
  - **Antigravity** (`agy`) or **Gemini CLI** (`gemini`)
- **Docker** and **Docker Compose** (optional, for containerized execution).

### Environment Variables

| Variable | Description | Default |
| :--- | :--- | :--- |
| `OFFICE_HOST` | Network interface the Fastify server binds to | `127.0.0.1` (`0.0.0.0` in Docker) |
| `OFFICE_PORT` | HTTP/WebSocket port (also used by Vite's dev proxy) | `4317` |
| `OFFICE_DB` | Path to the SQLite database file (attachments are stored alongside it in `attachments/`) | `./data/office.sqlite` (`/app/data/office.sqlite` in Docker) |
| `OFFICE_TOKEN` | Fixed bearer/query auth token; when omitted, a random 32-byte hex token is generated on startup | Random per launch |
| `OFFICE_DEV_ORIGIN` | Optional extra allowed `Origin` (enables CORS preflight for Vite dev server) | Unset |
| `VO_VERSION` | Image tag suffix used by [`docker-compose.yml`](docker-compose.yml) | `dev` |

> [!IMPORTANT]
> Every request (including static assets) must use `Host: 127.0.0.1:<port>` or `localhost:<port>`. Protected `/api/*` and `/ws*` endpoints also enforce an `Origin` allowlist and constant-time token verification (`Authorization: Bearer <token>` for HTTP, or `?token=<token>` for WebSockets and `GET /api/attachments/:id`).

## Getting Started

### Run Locally from Source

```bash
git clone https://github.com/ronald32acunadev/virtualoffice.git
cd virtualoffice
npm install
npm start
```

`npm start` builds the web client (`apps/web/dist`) and starts the server. Copy the printed URL (which includes the session token) into your browser:

```text
Virtual Office: http://127.0.0.1:4317/?token=<session-token>
```

### Local Development Mode (Hot Reload)

Run the API server and Vite dev server in separate terminals:

```bash
# Terminal 1: start the backend allowing Vite's origin
OFFICE_DEV_ORIGIN=http://localhost:5173 npm run start -w apps/server

# Terminal 2: start the Vite frontend (proxies /api and /ws to OFFICE_PORT)
npm run dev -w apps/web
```

Then open `http://localhost:5173/?token=<token-printed-by-server>`.

### Run with Docker Compose

The [`Dockerfile`](Dockerfile) installs `@anthropic-ai/claude-code` and `@openai/codex` inside a `node:24-bookworm-slim` image, while [`docker-compose.yml`](docker-compose.yml) binds port `127.0.0.1:4317`, persists `./data`, and mounts host CLI configs/binaries.

> [!TIP]
> Before starting the container, review the host volume mounts in [`docker-compose.yml`](docker-compose.yml) (such as `/run/media/pumba/Proyects` and local `agy`/`opencode` binaries) and adjust them to match your local paths. Stop any bare-metal server on port `4317` first.

```bash
docker compose up -d --build --force-recreate
docker logs virtualoffice 2>&1 | grep "Virtual Office:" | tail -n 1
```

## Usage & API Overview

### Client Routes

- **`/workspace?token=<token>`**: Default view (`/` redirects here). Manage team agents, create or resume tasks, answer approval cards, upload/record attachments, browse slash commands, and open embedded terminals. Pass `&employee=<id>` to preselect an agent session.
- **`/office?token=<token>`**: Interactive 3D office view showing agents at their stations, live tool activities, theme/mood controls, and the Office Media TV.

### HTTP & WebSocket Endpoints

<details>
<summary>Complete HTTP & WebSocket API Reference (verified from apps/server/src/http/app.ts)</summary>

| Method & Path | Purpose |
| :--- | :--- |
| `GET /api/state` | Returns full office snapshot (bosses, agents, employees, pending approvals, projects, media) |
| `POST /api/sync` | Triggers an immediate sync across available provider session catalogs |
| `GET /api/models` | Lists discovered models per provider |
| `GET /api/agents` | Lists configured team agents |
| `POST /api/agents` | Creates a team agent (`bossId`, `name`, `species`, `role`, `jobTitle`, `model`, `mode`, `effort`) |
| `PATCH /api/agents/:id` | Updates a team agent's profile or defaults |
| `DELETE /api/agents/:id` | Deletes a team agent |
| `POST /api/employees` | Hires an employee / starts a task in a working directory |
| `PATCH /api/employees/:id` | Updates an employee's profile, model, mode, or effort |
| `DELETE /api/employees/:id` | Deletes an employee session |
| `GET /api/employees/:id/messages` | Lists messages for an employee (with provider catch-up) |
| `POST /api/employees/:id/messages` | Sends a text message and optional attachments to an employee |
| `POST /api/employees/:id/stop` | Stops an active employee run |
| `GET /api/catalog` | Reads slash commands and specialist agents for a `workingDirectory` |
| `GET /api/employees/:id/catalog` | Reads the live or folder catalog for a specific employee |
| `GET /api/attachments/:id` | Serves a stored attachment (`inline` for safe image/audio MIME types, else `attachment`) |
| `POST /api/bosses/:id/resume` | Resumes a provider boss that is on break |
| `POST /api/approvals/:id/decision` | Submits an approval decision (`approve`, `approve_for_session`, `reject`) and optional answers |
| `GET /api/media` | Returns current Office Media TV playback state and presets |
| `PUT /api/media/playback` | Starts or updates media playback (Spotify, YouTube Music, Apple Music) |
| `DELETE /api/media/playback` | Clears current media playback |
| `POST /api/media/presets` | Saves a media preset |
| `DELETE /api/media/presets/:id` | Removes a saved media preset |
| `WS /ws?token=<token>` | Server-to-client real-time event stream (`employee_updated`, `message_delta`, `approval_requested`, etc.) |
| `WS /ws/terminal/:employeeId?token=<token>` | Bidirectional PTY terminal stream (`input`, `resize`, `kill`, `output`, `exit`) |

</details>

## Testing & Development

Run static typechecking, unit/integration tests (Vitest), and production builds from the repository root:

```bash
npm run typecheck
npm test
npm run build
```

Workspace structure:

```text
virtualoffice/
├── apps/
│   ├── server/          # Fastify API, provider adapters, SQLite repo, node-pty terminal manager
│   └── web/             # React 19 UI, Three.js 3D scenes & themes, xterm.js terminal panel
├── docs/
│   ├── architecture/    # Shared API contract notes
│   ├── superpowers/     # Feature design specifications
│   └── userstories/     # Feature user stories and acceptance notes
├── Dockerfile
├── docker-compose.yml
└── package.json
```

## Documentation

- [API Contract](docs/architecture/api-contract.md) — Core security model, types, and client route conventions.
- [Design Specifications](docs/superpowers/specs) — Architecture and feature specs (MVP, workspace sync, skills/specialists, tool animations, world themes).
- [User Stories](docs/userstories) — Detailed stories covering multi-agent bosses, 3D redesign, embedded terminals, media TV, and model/mode/audio controls.
- [Agent & Deployment Rules](AGENTS.md) — Mandatory verification and Docker deployment workflow for this repository.

## Troubleshooting & Support

- **Blank page saying *"Open the office using the link printed in the terminal."*:** The client requires `?token=<token>` in the URL on first load (stored in `sessionStorage` afterward). Copy the exact URL printed by `npm start` or `docker logs virtualoffice`.
- **`403 forbidden_host` or `403 forbidden_origin`:** Access the app only via `http://127.0.0.1:<port>` or `http://localhost:<port>`. In Vite dev mode, ensure the server starts with `OFFICE_DEV_ORIGIN=http://localhost:5173`.
- **Provider shows unavailable:** The server checks your `PATH` at startup (`claude`, `codex`, `opencode`, `agy`, `gemini`). Verify the CLI binary is installed, executable, and mounted if running in Docker.
- **Port `4317` already in use:** Stop any running bare-metal server before running `docker compose up`, or override `OFFICE_PORT`.
- **Need help?** Open an issue on the [GitHub issue tracker](https://github.com/ronald32acunadev/virtualoffice/issues).

## Maintainer & Contributing

Maintained by [@ronald32acunadev](https://github.com/ronald32acunadev). Bug reports and pull requests are welcome via [GitHub Issues](https://github.com/ronald32acunadev/virtualoffice/issues) and pull requests—please run `npm run typecheck` and `npm test` before submitting changes.
