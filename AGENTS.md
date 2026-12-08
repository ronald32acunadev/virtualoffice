# Repository Guidelines

## Project Structure

Virtual Office is a TypeScript npm workspace with two applications:

- `apps/server/src/`: Fastify HTTP and WebSocket endpoints in `http/`, provider integrations in `agents/`, office domain and application logic in `office/`, and SQLite storage in `persistence/`. Server tests live in `apps/server/test/`.
- `apps/web/src/`: React screens in `views/`, state in `state/`, and Three.js scenes, themes, and textures in `scene/`. Web tests are colocated with source.

## Build and Develop

From the repository root, use Node.js 22.13 or later and install the locked dependencies with `npm ci`.

- `npm start` — builds the web client and starts the local server. Open the URL printed at startup.
- `npm run build` — builds the web client into `apps/web/dist/`.
- `npm run typecheck` — checks TypeScript in both workspaces without emitting files.

For frontend hot reload, run `OFFICE_DEV_ORIGIN=http://localhost:5173 npm run start -w apps/server` and `npm run dev -w apps/web` in separate terminals. Open the Vite URL with the token from the server's startup URL. Keep that token out of commits, PRs, and screenshots.

## Style and Testing

Follow the surrounding TypeScript style: two-space indentation, double quotes, and semicolons. Use PascalCase for React components and kebab-case for server modules such as `office-service.ts`. Keep provider-specific behavior in its adapter rather than in shared office logic.

Use Vitest and name new tests `*.test.ts`. Run `npm test` for both suites, or focus a server test with `npm test -w apps/server -- test/http/api.test.ts`. Add regression coverage for changed behavior and run type checks and tests before opening a PR.

## Commits and Pull Requests

Use Conventional Commits with an optional scope, as in `fix(web): bind controls to active theme variables`. In the PR description, explain the change and list the checks you ran. Link the issue when one exists, and include screenshots or a short recording for visible UI changes.
