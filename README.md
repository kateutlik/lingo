# Lingo

An enterprise glossary and terminology management system. One place to look up internal abbreviations, acronyms, and jargon — searchable from the web, MS Teams, and GitHub Copilot.

## What it does

Large organisations accumulate hundreds of internal terms that mean different things to different teams. Lingo gives employees a single, searchable glossary with multi-context definitions (e.g. "PM" = Project Manager in Engineering, Product Manager in Product, Post Meridiem in General).

Anyone can suggest a new term or edit. Admins approve or reject suggestions and manage entries directly.

## Channels

| Channel | How |
|---------|-----|
| Web app | Search and browse at `https://<project>.pages.dev` |
| MS Teams | `/lingo <term>` returns an Adaptive Card |
| GitHub Copilot | MCP server exposes `lookup` and `browse` tools |

All channels consume the same REST API.

## Tech stack

| Layer | Technology |
|-------|-----------|
| Language | TypeScript (end-to-end) |
| Frontend | React + Vite + Tailwind CSS → Cloudflare Pages |
| API | Hono on Cloudflare Workers |
| Database | Cloudflare D1 (SQLite) + Drizzle ORM |
| Auth | Auth0 (prototype) |
| Teams bot | Bot Framework SDK |
| MCP server | MCP TypeScript SDK (stdio) |
| Monorepo | Turborepo |

## Project structure

```
lingo/
├── apps/
│   ├── web/          # React frontend → Cloudflare Pages
│   ├── api/          # Hono REST API → Cloudflare Workers
│   ├── teams-bot/    # MS Teams bot → Cloudflare Worker
│   └── mcp-server/   # MCP server for GitHub Copilot (stdio)
├── packages/
│   ├── db/           # Drizzle schema, migrations, D1 client
│   └── shared/       # Shared TypeScript types and constants
└── docs/             # Architecture, system design, implementation plan
```

## Documentation

- [Solution Architecture](docs/SOLUTION_ARCHITECTURE.md)
- [System Design](docs/SYSTEM_DESIGN.md)
- [Implementation Plan](docs/IMPLEMENTATION_PLAN.md)
- [Refined Requirements](docs/REFINED_REQUIREMENTS.md)
