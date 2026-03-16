# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

---

## Architecture Deep Dive

### Two Independent tRPC Systems

There are two completely separate tRPC instances that share no types:

**1. Cloud tRPC (`packages/trpc`)** — HTTP-based, served by `apps/api`
- Router root: `packages/trpc/src/root.ts`
- HTTP handler: `apps/api/src/app/api/trpc/[trpc]/route.ts`
- Context: `apps/api/src/trpc/context.ts` — establishes session via `auth.api.getSession()`
- Web client (RSC): `apps/web/src/trpc/server.tsx` (uses `httpBatchLink`)
- Web client (React): `apps/web/src/trpc/react.tsx` (uses `httpBatchStreamLink`)
- Desktop uses it as `apiTrpcClient` at `apps/desktop/src/renderer/lib/api-trpc-client.ts` — for mutations only (Electric handles reads)

**2. Desktop IPC tRPC (`apps/desktop/src/lib/trpc`)** — Electron IPC-based, no HTTP
- Router root: `apps/desktop/src/lib/trpc/routers/index.ts` (local `AppRouter` type)
- Transport: `trpc-electron` via `ipcMain`/`ipcRenderer` — subscriptions must use `observable()` pattern, NOT async generators
- Preload: `apps/desktop/src/preload/index.ts` calls `exposeElectronTRPC()`
- Renderer hook: `apps/desktop/src/renderer/lib/electron-trpc.ts` (`createTRPCReact<AppRouter>()`)
- Renderer client: `apps/desktop/src/renderer/lib/trpc-client.ts` (uses `ipcLink`)

### Authentication (`packages/auth`)

Built on **better-auth** v1.4. Auth is hosted at `apps/api`, not `apps/web` — cross-subdomain cookies are enabled.

- **Web**: cookie-based sessions
- **Desktop**: bearer token auth — `apps/desktop/src/renderer/lib/auth-client.ts` sends `Authorization: Bearer <token>`
- **Session enrichment**: `customSession` plugin adds `activeOrganizationId`, `organizationIds`, `role`, and `plan` (Stripe tier) to every session — available as `ctx.session` in all tRPC procedures
- **API keys**: prefix `sk_live_*`; **JWT**: RS256 JWKS endpoint
- On signup: auto-enrolls user into org by email domain (or creates personal org), creates Stripe customer, seeds default task statuses

### Desktop Architecture

The desktop is Electron with three layers:
- **Main process** (`apps/desktop/src/main/`) — Node.js, handles IPC, manages child processes
- **Preload** (`apps/desktop/src/preload/`) — bridge between main and renderer
- **Renderer** (`apps/desktop/src/renderer/`) — React app using TanStack Router with file-based routing (auto-generated `routeTree.gen.ts`)

**Host Service**: A per-organization Hono HTTP server (port 4879) spawned as a child process by `HostServiceManager` (`apps/desktop/src/main/lib/host-service-manager.ts`). It handles git operations and authentication. The renderer discovers its port via IPC then communicates with it directly over HTTP.

**Desktop routing**: Uses `persistent-hash-history` so URL state survives Electron window reloads. Routes follow a `_authenticated/_dashboard` nesting pattern.

### Agent System

**Cloud agent** (`packages/agent/src/superagent.ts`): Mastra-based agent using the internal `mastracode` fork (pinned via `resolutions` in root `package.json` to a GitHub release tarball — not on npm). Exports `superagent`, `planningAgent`, and OAuth token injection helpers.

**Desktop chat agent** (`packages/chat-mastra`):
- `ChatMastraService` (`packages/chat-mastra/src/server/trpc/service.ts`) manages `Map<sessionId, RuntimeSession>`, calls `createMastraCode()` to boot agent runtimes with MCP servers, and injects Superset MCP tools that call back to the cloud API
- Wired into desktop IPC router at `apps/desktop/src/lib/trpc/routers/chat-mastra-service/`

**Classic CLI agent** (`packages/chat`):
- `@superset/chat/host` — `ChatService` managing Anthropic/OpenAI credentials (keychain → env config file → OAuth flow)
- `@superset/chat/shared` — slash command matching/parsing
- `@superset/chat/client` — React hooks

### Real-Time Data

- **ElectricSQL**: Syncs Postgres tables to desktop client. `electric-proxy` (Cloudflare Worker) authenticates JWTs and forwards to ElectricSQL. Desktop uses `@tanstack/react-db` with `useLiveQuery()`. Caddy reverse proxy used in dev to avoid HTTP/1.1 SSE connection limits.
- **Durable Streams** (`@durable-streams/client`): One-directional streaming for chat/agent events. API proxies at `apps/api/src/app/api/chat/[sessionId]/stream/route.ts`.

### Two Databases

**Cloud Postgres** (`packages/db`):
- Schema: `packages/db/src/schema/schema.ts` + `packages/db/src/schema/auth.ts`
- Migrations: modify schema then run `bunx drizzle-kit generate --name="<name>"`. **Never manually edit `packages/db/drizzle/`**.

**Local SQLite** (`packages/local-db`):
- Used exclusively by the desktop main process via `better-sqlite3`
- Schema: `packages/local-db/src/schema/schema.ts`
- Migrations: `bun run db:generate:desktop`

### MCP Server

Superset exposes itself as an MCP server at `apps/api/src/app/api/agent/[transport]/route.ts`. Auth order: session cookie → API key (`sk_live_*`) → OAuth access token (JWKS).

## Running Tests

```bash
# Run all tests
bun test

# Run tests for a specific package
turbo test --filter=@superset/desktop

# Run a single test file (from within the package directory)
bun test <path-to-file>
```

Desktop tests use Bun's built-in runner. Global mocks for Electron APIs, `better-sqlite3`, and `@superset/local-db` are configured in `apps/desktop/test-setup.ts` via `apps/desktop/bunfig.toml`.

## `bun dev` Scope

`bun dev` starts only: `@superset/api`, `@superset/web`, `@superset/desktop`, `electric-proxy`, and the root Caddy reverse proxy — not all apps in the monorepo.
