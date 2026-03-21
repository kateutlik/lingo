# Solution Architecture

High-level architecture for Lingo — the enterprise glossary prototype.

---

## Tech Stack

| Layer | Technology | Justification |
|-------|-----------|---------------|
| **Language** | TypeScript (end-to-end) | Single language across frontend, API, bot, and MCP server. Type safety across the entire stack with shared types/interfaces. |
| **Frontend** | React + Vite | Vite gives fast dev experience and optimized production builds. React is mature, has a huge ecosystem, and deploys as static assets to Cloudflare Pages. |
| **Styling** | Tailwind CSS | Utility-first CSS — fast to prototype, no custom CSS files to manage, produces small bundles with purging. |
| **API / Backend** | Hono (on Cloudflare Workers) | Lightweight, fast, TypeScript-native web framework built for edge runtimes. First-class Cloudflare Workers support. Express-like DX without the Node.js baggage. |
| **Database** | Cloudflare D1 (SQLite) | Zero-cost at prototype scale. SQL-based, so the schema is portable if we ever migrate to Postgres or similar. Sits in the same Cloudflare ecosystem — no network hops between Worker and DB. |
| **ORM / Query builder** | Drizzle ORM | Lightweight, TypeScript-first ORM with excellent D1 support. Provides type-safe queries without the overhead of Prisma. Generates migrations. |
| **Auth** | Auth0 (free tier) | Prototype only. Gives us JWT-based auth with minimal setup. Swappable for Azure AD / Entra ID later. |
| **MS Teams Bot** | Bot Framework SDK (TypeScript) | Microsoft's official SDK for Teams bots. Runs as a Cloudflare Worker (or separate small service) responding to Teams activity. Handles `/lingo` command. |
| **MCP Server** | Model Context Protocol SDK (TypeScript) | Exposes glossary lookups as MCP tools for GitHub Copilot. Thin wrapper over the same API. |
| **Deployment** | Cloudflare (Pages + Workers + D1) | Single platform for everything. Free tier covers prototype needs. Global edge network means low latency everywhere. |
| **Monorepo tooling** | Turborepo | Manages the multi-package repo (frontend, API, bot, MCP, shared types). Fast incremental builds, task caching, simple config. |

## Project Structure (Monorepo)

```
lingo/
├── apps/
│   ├── web/              # React + Vite frontend (→ Cloudflare Pages)
│   ├── api/              # Hono API on Workers (→ Cloudflare Workers)
│   ├── teams-bot/        # MS Teams bot (→ Cloudflare Worker or separate service)
│   └── mcp-server/       # MCP server for GitHub Copilot
├── packages/
│   ├── db/               # Drizzle schema, migrations, D1 client
│   └── shared/           # Shared TypeScript types, constants, utils
├── docs/                 # Architecture, requirements, decisions
├── turbo.json
├── package.json
└── wrangler.toml         # Cloudflare config (or per-app wrangler configs)
```

## Deployment Story

```mermaid
graph TD
    subgraph Clients
        Browser["Browser"]
        Teams["MS Teams"]
        Copilot["GitHub Copilot"]
    end

    subgraph Cloudflare Edge
        Pages["Cloudflare Pages<br/><i>apps/web</i><br/>(static HTML/JS/CSS)"]
        API["Cloudflare Worker<br/><i>apps/api</i><br/>(Hono REST API)"]
        Bot["Cloudflare Worker<br/><i>apps/teams-bot</i><br/>(Bot Framework)"]
        D1[("Cloudflare D1<br/>(SQLite)")]
    end

    MCP["MCP Server<br/><i>apps/mcp-server</i><br/>(stdio — runs locally)"]
    Auth0["Auth0<br/>(JWT issuer — external)"]

    Browser -->|"HTTPS"| Pages
    Pages -->|"API calls"| API
    Teams -->|"Bot Framework"| Bot
    Bot -->|"internal call"| API
    Copilot -->|"MCP protocol"| MCP
    MCP -->|"HTTPS"| API
    API -->|"read / write"| D1
    Auth0 -.->|"JWT verify"| API
```

**How it works:**

1. `apps/web` is built by Vite into static HTML/JS/CSS and deployed to **Cloudflare Pages**.
2. `apps/api` is the Hono-based REST API deployed as a **Cloudflare Worker**. It owns all business logic: search, CRUD, suggestions, approval. It reads/writes **D1**.
3. `apps/teams-bot` receives activity from MS Teams (via Bot Framework), translates `/lingo <term>` into an API call, and returns formatted results to the user in Teams.
4. `apps/mcp-server` exposes glossary tools via the MCP protocol using stdio transport. It runs locally on each developer's machine (spawned by Copilot/Cursor), and calls the hosted API over HTTPS. For org-wide rollout, this will be migrated to HTTP/SSE transport and deployed as a hosted service.
5. **Auth0** issues JWTs. The API Worker verifies them on each request. The Teams bot and MCP server authenticate via service tokens (or skip auth for read-only lookups in the prototype).

**Deployment commands (via Wrangler):**

```bash
# Deploy the API
npx wrangler deploy --config apps/api/wrangler.toml

# Deploy the frontend
npx wrangler pages deploy apps/web/dist

# Deploy the Teams bot worker
npx wrangler deploy --config apps/teams-bot/wrangler.toml
```

## User Request Flow

The following diagram traces a lookup for **"PM"** through every interaction channel.

```mermaid
sequenceDiagram
    actor User

    box Channels
        participant Web as Web App<br/>(Browser)
        participant Teams as MS Teams<br/>(/lingo PM)
        participant IDE as GitHub Copilot<br/>(IDE)
    end

    box Channel Adapters
        participant SPA as React SPA<br/>(Pages)
        participant Bot as Teams Bot<br/>(Worker)
        participant MCP as MCP Server
    end

    box Backend
        participant API as Hono API<br/>(Worker)
        participant D1 as Cloudflare D1<br/>(SQLite)
    end

    Note over User: User wants to look up "PM"

    alt Via Web App
        User ->> Web: types "PM" in search bar
        Web ->> SPA: triggers search
        SPA ->> API: GET /api/terms?q=PM
    else Via MS Teams
        User ->> Teams: /lingo PM
        Teams ->> Bot: bot activity
        Bot ->> API: GET /api/terms?q=PM
    else Via GitHub Copilot
        User ->> IDE: asks about "PM"
        IDE ->> MCP: invoke lookup("PM")
        MCP ->> API: GET /api/terms?q=PM
    end

    API ->> API: 1. Verify auth (JWT / service token)
    API ->> API: 2. Normalize query → LOWER("PM")
    API ->> D1: SELECT * FROM definitions<br/>WHERE LOWER(term) = 'pm'

    D1 -->> API: 3 rows:<br/>• Project Manager (Engineering)<br/>• Product Manager (Product)<br/>• Post Meridiem (General)

    API -->> API: Format JSON response

    alt Response to Web
        API -->> SPA: JSON
        SPA -->> Web: render results in UI
        Web -->> User: sees result page
    else Response to Teams
        API -->> Bot: JSON
        Bot -->> Teams: Adaptive Card
        Teams -->> User: sees card in chat
    else Response to Copilot
        API -->> MCP: JSON
        MCP -->> IDE: structured content
        IDE -->> User: sees definitions in IDE
    end
```

### Flow Summary (step by step)

1. **User initiates lookup** via one of three channels: the web app, `/lingo PM` in Teams, or a Copilot interaction in the IDE.
2. **Channel adapter** (React SPA, Teams Bot, or MCP Server) translates the user's intent into a standard API call: `GET /api/terms?q=PM`.
3. **Hono API Worker** receives the request, verifies authentication, normalizes the query to lowercase, and queries D1.
4. **D1** performs an exact case-insensitive match and returns all definitions associated with the term.
5. **API** returns a JSON response containing the term and its definitions.
6. **Channel adapter** formats the response for its medium — HTML in the browser, an Adaptive Card in Teams, or structured content for Copilot — and presents it to the user.

---

## Key Architectural Principles

- **API-first**: Every feature is available through the REST API. All channels (web, Teams, MCP) are thin clients over the same API.
- **Edge-native**: Everything runs on Cloudflare's edge. No origin servers, no cold starts (Workers), no regions to pick.
- **Single language**: TypeScript everywhere — frontend, API, bot, MCP server, shared types, database schema.
- **Shared nothing between channels**: Each channel adapter is independently deployable. Adding a new channel (e.g., a browser extension) means writing a new thin client, not touching the API.
- **Portable data layer**: D1 is SQLite. The schema and Drizzle ORM layer can migrate to Postgres with minimal changes if the project outgrows Cloudflare.
