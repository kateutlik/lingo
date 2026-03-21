# Lingo — Claude Code Rules

## Diagrams
- Use Mermaid for all diagrams and charts in Markdown.
- Do not use custom background colors in Mermaid diagrams — the developer uses a dark theme. Use Mermaid's default theme colors only.

## Architecture
- **Cloudflare-first:** If a problem can be solved within the Cloudflare ecosystem (Workers, D1, Pages, Cache API, Rate Limiting), prefer that over introducing an external service.
- **API-first:** All features live in `apps/api`. Channel adapters (web, Teams bot, MCP server) must call the REST API — they must never import from `packages/db` directly.
- **Shared types gate:** Any new field in an API request or response must be defined in `packages/shared` first, not inline in `apps/api` or any app.

## Database
- Write SQL and Drizzle queries that are compatible with SQLite/D1. Do not use Postgres-only syntax or features (e.g. `RETURNING` with complex clauses, `gen_random_uuid()`, `LISTEN/NOTIFY`).
- Do not use SQLite FTS5 queries until full-text search has been explicitly added to the schema.

## Commits
- Use short imperative commit messages, e.g. "Add search endpoint" or "Fix cache invalidation on approval".
- No emoji in commit messages.
