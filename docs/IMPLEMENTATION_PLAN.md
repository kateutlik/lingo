# Implementation Plan

A phased, iterative implementation plan for Lingo. Each phase produces a deployable, testable increment. Later phases build on earlier ones, and the system is wired together gradually.

---

## Phasing Strategy

Each phase ends with a **verification checkpoint** — something you can run, click, or curl to prove it works before moving on. The dependency chain is strict: the API must exist before any channel can consume it, and the database must exist before the API can query it.

```mermaid
graph LR
    P1["Phase 1\nFoundation"] --> P2["Phase 2\nAPI Read-Only"]
    P2 --> P3["Phase 3\nWeb Read-Only"]
    P2 --> P4["Phase 4\nAPI Writes + Auth"]
    P4 --> P5["Phase 5\nWeb Contributions\n+ Admin"]
    P4 --> P6["Phase 6\nMCP Server"]
    P4 --> P7["Phase 7\nTeams Bot"]
```

Phases 3 and 4 can overlap (read-only web work can start before auth is ready). Phases 5, 6, 7 are independent of each other once Phase 4 is complete — but note that Phase 5's contribution flow (suggest term, suggest edit) has a hard dependency on Phase 4 auth being fully deployed first.

---

## Phase 1: Project Foundation

**Goal:** Monorepo scaffold, shared types, database schema with seed data. Nothing runs yet, but everything compiles and migrations execute locally.

**Tasks:**
- Initialize Turborepo monorepo at repo root with `apps/` and `packages/` workspaces
- Create `packages/shared` — TypeScript types for the domain model:
  - `Term` (id, term, createdAt, updatedAt)
  - `Definition` (id, termId, definition, context/department, createdBy, status, createdAt, updatedAt)
  - `Suggestion` (id, termId, definitionId nullable, type: "new_term" | "new_definition" | "edit", payload, status: "pending" | "approved" | "rejected", createdBy, reviewedBy, createdAt)
  - Role enum: `user`, `admin`
  - API response/request types
- Create `packages/db` — Drizzle ORM schema mirroring the shared types, D1 adapter config, migration generation
- Write a seed script (`packages/db/seed.ts`) that inserts ~20-30 realistic glossary terms with multiple definitions (e.g., PM, SLA, API, CI, OKR, etc.)
- Configure `tsconfig` paths so `@lingo/shared` and `@lingo/db` resolve across all apps
- Add root-level scripts: `turbo dev`, `turbo build`, `turbo test`

**Verification:** `turbo build` succeeds. `wrangler d1 migrations apply` runs locally. Seed script populates local D1.

---

## Phase 2: Core API (Read-Only) + First Deploy

**Goal:** Hono API with read-only endpoints, running locally and deployed to Cloudflare Workers with a live D1 database.

**Tasks:**
- Scaffold `apps/api` — Hono app on Cloudflare Workers, `wrangler.toml` with D1 binding
- Implement endpoints:
  - `GET /api/terms?q=<term>` — exact case-insensitive search, returns term + all its definitions
  - `GET /api/terms` — list/browse all terms (paginated)
  - `GET /api/terms/:id` — single term with its definitions
  - `GET /api/health` — healthcheck
- Use Drizzle from `@lingo/db` for all queries
- Add request validation (Zod or Hono's built-in validator)
- Write Vitest tests against local D1 (using `wrangler d1` or Miniflare)
- Create Cloudflare D1 database via Wrangler CLI
- Deploy API Worker + run migrations + seed the remote D1
- Verify with `curl` against the live URL

**Verification:** `curl https://<api>.workers.dev/api/terms?q=PM` returns JSON with multiple definitions.

---

## Phase 3: Web App (Read-Only) + Deploy

**Goal:** A clean, functional search-and-browse UI deployed to Cloudflare Pages.

**Tasks:**
- Scaffold `apps/web` — React + Vite + Tailwind CSS + React Router
- Build pages:
  - **Home / Search** — prominent search bar, type a term, see results. This is the primary UX surface.
  - **Browse** — paginated list of all terms, alphabetically sorted
  - **Term detail** — shows one term with all its definitions, each with context/department
- API client module in `apps/web/src/api/` using `fetch` — points at the deployed API (or local proxy in dev via Vite config)
- Handle empty states ("no results found"), loading states, and error states
- Responsive layout (mobile-friendly — people will check terms on their phone)
- Deploy to Cloudflare Pages (connect to Git or use `wrangler pages deploy`)
- Configure CORS on the API Worker to allow the Pages domain

**Verification:** Open `https://<project>.pages.dev`, search for "PM", see results rendered in the UI.

---

## Phase 4: API Write Operations + Auth

**Goal:** Authenticated write endpoints for creating terms, suggesting edits, and admin approval.

**Tasks:**
- Set up Auth0 tenant — create application, configure callback URLs for the web app
- Add JWT verification middleware to Hono (using `hono/jwt` or `jose` library). Read-only endpoints remain public; write endpoints require valid JWT.
- Implement a `role` claim in the JWT (via Auth0 rules/actions) — `user` or `admin`
- Implement endpoints:
  - `POST /api/terms` — create a new term + definition (admin: instant, user: creates a suggestion)
  - `POST /api/terms/:id/definitions` — add a definition to existing term (same logic)
  - `PUT /api/definitions/:id` — suggest edit to a definition (user: creates suggestion, admin: direct edit)
  - `GET /api/suggestions` — list pending suggestions (admin only)
  - `POST /api/suggestions/:id/approve` — approve a suggestion (admin only)
  - `POST /api/suggestions/:id/reject` — reject a suggestion (admin only)
- Write Vitest tests for both authenticated and unauthenticated paths
- Redeploy API Worker

**Verification:** Using a test JWT, `curl -X POST` a new term. Verify it appears as a pending suggestion. Approve it via the admin endpoint. Verify it now appears in search results.

---

## Phase 5: Web App — Contributions + Admin Panel

**Goal:** Logged-in users can suggest terms/edits. Admins can manage the glossary.

**Tasks:**
- Integrate Auth0 SPA SDK (`@auth0/auth0-react`) — login/logout buttons, auth context provider
- Add "Suggest a term" form — accessible to any logged-in user
- Add "Suggest an edit" affordance on each definition in the term detail view
- Build admin section (route-guarded by role):
  - **Pending suggestions list** — shows all suggestions with status "pending"
  - **Approve / Reject actions** — with a preview of what changes
  - **Direct CRUD** — admins can create/edit/delete terms and definitions directly
- Redeploy to Cloudflare Pages

**Verification:** Log in as a user, submit a new term suggestion. Log in as admin, see it in the pending list, approve it. Verify it now appears in search.

---

## Phase 6: MCP Server

**Goal:** GitHub Copilot can look up glossary terms via MCP. Initial implementation uses stdio transport (runs locally on each developer's machine). Org-wide rollout will require migrating to HTTP/SSE transport as a hosted service.

**Tasks:**
- Scaffold `apps/mcp-server` using the MCP TypeScript SDK (`@modelcontextprotocol/sdk`)
- Implement tools:
  - `lookup` — takes a term string, calls `GET /api/terms?q=<term>`, returns formatted definitions
  - `browse` — lists available terms (optional, useful for discovery)
- Configure as a stdio-based MCP server (standard for Copilot/Cursor integration)
- Add an `mcp.json` or equivalent config for easy installation into Copilot / Cursor
- Test locally by connecting from Cursor or Copilot

**Verification:** In Cursor/Copilot, invoke the `lookup` tool with "SLA" and see definitions returned in the chat.

**Future (rollout):** Migrate to HTTP/SSE transport and deploy as a hosted Worker so users don't need to install anything locally. At that point, add auth so the MCP server can pass user identity to the API.

---

## Phase 7: MS Teams Bot

**Goal:** Users can type `/lingo PM` in Teams and get results as an Adaptive Card.

**Tasks:**
- Scaffold `apps/teams-bot` using Bot Framework SDK for TypeScript
- Register a bot in Azure Bot Service (free tier) — get app ID and password
- Implement message handler: parse incoming text, extract term, call the API, format response as an Adaptive Card
- Handle edge cases: no results found, multiple definitions, error states
- Deploy as a Cloudflare Worker (or Azure Function if Worker is incompatible with Bot Framework SDK)
- Create a Teams app manifest and sideload for testing
- Test in Teams by sending `/lingo PM`

**Verification:** In MS Teams, type `/lingo PM`, receive an Adaptive Card showing all definitions.

---

## Cross-Cutting Concerns (addressed throughout)

- **Error handling:** Consistent error response format from the API (`{ error: string, status: number }`). All channels translate this into their medium.
- **Logging:** Use `console.log` in Workers (available in Cloudflare dashboard tail). Structured where possible.
- **TypeScript strictness:** `strict: true` in all `tsconfig.json` files. Shared types ensure API contract is enforced at compile time.
- **Testing:** Vitest for all packages. API tests run against local D1 via Miniflare. Frontend tests with React Testing Library where valuable.
- **CI:** GitHub Actions workflow added in Phase 1 or 2 — runs `turbo build` and `turbo test` on every push.
