# System Design — Lingo

This document covers the system design aspects that go beyond the [solution architecture](./SOLUTION_ARCHITECTURE.md): capacity estimation, detailed data model, API contracts, caching, trade-offs, failure modes, security, observability, and the scaling path.

---

## 1. Requirements Summary

### Functional

- Users search for a term and see all its definitions (exact, case-insensitive match)
- Users browse all terms
- Authenticated users suggest new terms or edits to existing definitions
- Admins approve/reject suggestions and manage entries directly
- Three interaction channels: Web UI, MS Teams bot (`/lingo`), MCP (GitHub Copilot)
- All channels consume a single REST API

### Non-Functional

| Attribute | Target | Rationale |
|-----------|--------|-----------|
| **Search latency (p95)** | < 100ms | Glossary lookup should feel instant; users type a term and expect immediate results |
| **Availability** | 99.9% | Cloudflare Workers have a published SLA of 99.9%; we inherit it |
| **Consistency** | Strong for writes, eventual-ok for reads | Admins approving a term should see it immediately; a few seconds of propagation delay to edge caches is acceptable for read channels |
| **Data durability** | D1 replication (Cloudflare-managed) | SQLite with automatic replication; no user-managed backups needed at prototype scale |

---

## 2. Capacity Estimation

Assumptions for a medium-large enterprise (~10,000 employees):

| Metric | Estimate | Reasoning |
|--------|----------|-----------|
| Total terms | ~2,000 | Typical large org has 1,000–5,000 internal terms, abbreviations, project names |
| Definitions per term (avg) | ~1.5 | Most terms have 1 meaning; some have 2–4 |
| Total definitions | ~3,000 | 2,000 x 1.5 |
| Daily active users | ~500 | ~5% of org on any given day |
| Searches per user per day | ~3 | Quick lookups, not browsing sessions |
| **Read requests / day** | ~1,500 | 500 users x 3 searches |
| **Read requests / second (avg)** | ~0.02 | 1,500 / 86,400 — very low |
| **Read requests / second (peak)** | ~5 | Monday morning, onboarding day, etc. |
| Write requests / day | ~5–10 | Suggestions and admin actions are rare |
| **Read:write ratio** | ~200:1 | Overwhelmingly read-heavy |
| Database size | < 5 MB | 3,000 definitions x ~500 bytes avg — tiny |
| API response size (search) | ~1–3 KB | JSON with term + definitions |

**Conclusion:** This is a low-traffic, read-heavy, small-data system. D1 (SQLite on the edge) is massively over-provisioned for this workload. The system could comfortably serve 100x this traffic without architectural changes.

---

## 3. Data Model

### Entity-Relationship Diagram

```mermaid
erDiagram
    terms {
        text id PK "ULID"
        text term "UNIQUE, indexed"
        text term_normalized "LOWER(term), indexed"
        text created_at "ISO 8601"
        text updated_at "ISO 8601"
    }

    definitions {
        text id PK "ULID"
        text term_id FK "references terms.id"
        text definition "The explanation text"
        text context "e.g. Engineering, Finance, General"
        text created_by "user ID"
        text status "active | archived"
        text created_at "ISO 8601"
        text updated_at "ISO 8601"
    }

    suggestions {
        text id PK "ULID"
        text type "new_term | new_definition | edit"
        text term_id FK "nullable — null for new_term"
        text definition_id FK "nullable — only for edits"
        text payload "JSON — proposed term/definition data"
        text status "pending | approved | rejected"
        text created_by "user ID"
        text reviewed_by "admin user ID, nullable"
        text review_note "optional reason for rejection"
        text created_at "ISO 8601"
        text reviewed_at "ISO 8601, nullable"
    }

    terms ||--o{ definitions : "has many"
    terms ||--o{ suggestions : "may have"
    definitions ||--o{ suggestions : "may have edit"
```

### Key Indexes

| Table | Index | Purpose |
|-------|-------|---------|
| `terms` | `UNIQUE(term_normalized)` | Enforce one canonical term entry; primary search index |
| `definitions` | `(term_id, status)` | Fast lookup of active definitions for a term |
| `suggestions` | `(status, created_at)` | Admin queue: list pending suggestions, newest first |

### Why ULIDs over auto-increment?

ULIDs are sortable by time, globally unique without coordination, and safe to expose in URLs/APIs. Auto-increment IDs leak information about row count and creation order.

---

## 4. API Contract

Base URL: `https://lingo-api.<account>.workers.dev`

### Search

```
GET /api/terms?q=PM
```

```json
{
  "data": {
    "id": "01HXYZ...",
    "term": "PM",
    "definitions": [
      {
        "id": "01HXYZ...",
        "definition": "Project Manager — person responsible for planning and executing a project",
        "context": "Engineering",
        "createdBy": "user_abc",
        "createdAt": "2025-11-01T10:00:00Z"
      },
      {
        "id": "01HXYZ...",
        "definition": "Product Manager — person responsible for product strategy and roadmap",
        "context": "Product",
        "createdBy": "user_def",
        "createdAt": "2025-11-02T14:30:00Z"
      }
    ]
  }
}
```

Returns `404` with `{ "error": "Term not found" }` if no match.

### Browse

```
GET /api/terms?page=1&limit=50
```

```json
{
  "data": [
    { "id": "01HXYZ...", "term": "API", "definitionCount": 2 },
    { "id": "01HXYZ...", "term": "CI", "definitionCount": 1 }
  ],
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 127,
    "totalPages": 3
  }
}
```

### Get Single Term

```
GET /api/terms/:id
```

Same shape as the search result `data` object.

### Suggest New Term (authenticated)

```
POST /api/terms
Authorization: Bearer <JWT>

{
  "term": "OKR",
  "definition": "Objectives and Key Results — a goal-setting framework",
  "context": "Management"
}
```

- If role is `admin`: creates term + definition directly, returns `201`.
- If role is `user`: creates a suggestion with status `pending`, returns `202`.

### Suggest Edit (authenticated)

```
PUT /api/definitions/:id
Authorization: Bearer <JWT>

{
  "definition": "Updated explanation...",
  "context": "Engineering"
}
```

Same admin/user split as above.

### Admin: List Suggestions

```
GET /api/suggestions?status=pending
Authorization: Bearer <JWT> (admin)
```

### Admin: Approve / Reject

```
POST /api/suggestions/:id/approve
POST /api/suggestions/:id/reject

Authorization: Bearer <JWT> (admin)

{ "note": "Optional reason" }
```

### Error Format (all endpoints)

```json
{
  "error": "Human-readable message",
  "status": 400
}
```

---

## 5. Caching Strategy

This is a read-heavy system (~200:1 read:write ratio) with a small dataset that changes rarely. Caching is the single biggest lever for performance.

```mermaid
flowchart LR
    Client["Client Request"] --> CFCache["Cloudflare CDN Cache"]
    CFCache -->|"HIT"| Client
    CFCache -->|"MISS"| Worker["Hono API Worker"]
    Worker --> CacheAPI["Cache API\n(per-Worker)"]
    CacheAPI -->|"HIT"| Worker
    CacheAPI -->|"MISS"| D1["D1 Database"]
    D1 --> CacheAPI
    CacheAPI --> Worker
    Worker --> CFCache
    CFCache --> Client
```

### Layer 1: Cloudflare CDN Cache

- `GET /api/terms?q=...` and `GET /api/terms` responses include `Cache-Control: public, s-maxage=300` (5 minutes).
- Cloudflare's edge caches the response globally. Subsequent requests from any edge location hit cache without reaching the Worker.
- 5-minute TTL means newly approved terms take at most 5 minutes to appear globally — acceptable for a glossary.

### Layer 2: Cloudflare Cache API (in-Worker)

- For requests that bypass CDN cache (e.g., different query strings), the Worker checks the Cache API before hitting D1.
- Same TTL as CDN (5 min). Acts as a warm fallback.

### Cache Invalidation

- When an admin approves a suggestion or directly edits a term, the API Worker purges the relevant cache keys:
  - `PURGE /api/terms?q=<term>` (the specific search)
  - `PURGE /api/terms` (the browse list)
  - `PURGE /api/terms/<id>` (the specific term)
- Cloudflare Cache API supports targeted purging by key. CDN cache can be purged via the Cloudflare API.
- **Trade-off accepted:** Purging is best-effort. In the worst case, stale data serves for up to 5 minutes. This is fine for a glossary.

---

## 6. Key Trade-Offs

| Decision | Alternative Considered | Why We Chose This | What We Give Up |
|----------|----------------------|-------------------|-----------------|
| **D1 (SQLite)** over Cloudflare KV | KV is simpler for key-value lookups | D1 supports relational data (terms + definitions + suggestions), SQL queries, indexes, and is portable to Postgres later | KV would be faster for single-key lookups (~1ms vs ~5ms), but can't do JOINs or complex queries |
| **D1 (SQLite)** over centralized Postgres | Neon, Supabase, Planetscale | Zero network latency (D1 is colocated with Worker), zero cost, zero ops. Postgres would add a cross-network hop and a separate managed service | Limited to SQLite feature set. No full-text search, no LISTEN/NOTIFY, 10GB max DB size |
| **Hono** over itty-router / raw fetch handler | itty-router is smaller; raw fetch is zero-dependency | Hono provides middleware, validation, OpenAPI support, and a large community. itty-router is too minimal; raw fetch means reinventing routing | Slightly larger bundle (~14KB), one more dependency |
| **Monorepo** over separate repos | Separate repos per service | Shared types across API/web/bot/MCP prevent contract drift. Single PR can update type + all consumers. Turborepo makes builds fast | Monorepo complexity (workspace config, dependency hoisting). Deployment boundaries need discipline |
| **Auth0** over custom auth / Cloudflare Access | Cloudflare Access is free and built-in | Auth0 gives standard OIDC/JWT flow usable from any client (SPA, bot, MCP). Cloudflare Access is tied to Cloudflare's proxy and harder to use from non-browser clients | Auth0 free tier has a 7,500 MAU cap. Must be swapped for production. **Risk:** If the target org already uses Azure AD / Entra ID, validate Auth0 federation with it during Phase 4 setup — do not defer this to the pilot. Discovering incompatibility during rollout is a significant blocker. |
| **Exact match** over full-text search | SQLite FTS5 | Exact match is simpler, predictable, and covers the core use case. FTS adds query complexity, relevance scoring, and edge cases | Users can't find "Project Manager" by searching "project" — they must know the abbreviation "PM". This is likely to be the first real user complaint; SQLite FTS5 on D1 should be treated as an early follow-up (not a distant future option) once pilot feedback comes in. |
| **Edge caching (5 min TTL)** over real-time invalidation | WebSocket push, Server-Sent Events | Simple, stateless, no persistent connections. A glossary doesn't need real-time updates | Newly approved terms take up to 5 minutes to appear across all edge locations |

---

## 7. Failure Modes and Resilience

| Failure | Impact | Mitigation |
|---------|--------|------------|
| **D1 unavailable** | All read and write operations fail | Cloudflare manages D1 replication and failover. If D1 is down, Cloudflare edge cache still serves stale reads (best-effort). Writes return 503 with a retry-after header. |
| **Auth0 unavailable** | Users cannot log in; write operations fail | Read endpoints are public and unaffected. JWT verification can use cached JWKS (Auth0 keys change rarely). Login flow fails gracefully with an error message — users can still search. |
| **Worker crash / unhandled exception** | Single request fails, auto-restarts | Workers are stateless and isolated per request. A crash affects only that request. Cloudflare automatically handles restarts. No cascading failures. |
| **Teams bot webhook failure** | `/lingo` command fails in Teams | Bot returns a generic error card. The API is unaffected — other channels continue working. Teams has built-in retry on webhook failures. |
| **MCP server unreachable** | Copilot cannot look up terms | Copilot degrades gracefully (it simply cannot use the tool). No impact on other channels. |
| **Cache poisoning / stale data** | Users see outdated definitions | 5-minute max TTL limits blast radius. Admin approval triggers targeted purge. Worst case: user refreshes after 5 minutes. |
| **Concurrent suggestion conflicts** | Two users suggest edits to the same definition | Both suggestions are stored independently. Admin reviews each and decides. No data loss — suggestions are append-only. |

### Graceful Degradation Hierarchy

```mermaid
flowchart TD
    Normal["Everything healthy\nFull read + write"] --> AuthDown["Auth0 down"]
    AuthDown --> ReadOnly["Read-only mode\nSearch and browse still work\nLogin and suggestions fail"]
    ReadOnly --> D1Down["D1 down"]
    D1Down --> CacheOnly["Cache-only mode\nStale results served from edge\nAll writes fail"]
    CacheOnly --> WorkerDown["Worker down"]
    WorkerDown --> Unavailable["Service unavailable\n503"]
```

---

## 8. Security

### Input Validation

- All user input validated with Zod schemas before reaching the database.
- Term and definition fields: trimmed, max length enforced (term: 100 chars, definition: 2,000 chars), no HTML allowed.
- Search query parameter: sanitized, limited to 100 chars. Parameterized queries via Drizzle ORM prevent SQL injection.

### Authentication and Authorization

| Endpoint Pattern | Auth Required | Role |
|------------------|---------------|------|
| `GET /api/terms*` | No | Public |
| `GET /api/health` | No | Public |
| `POST /api/terms` | Yes | user, admin |
| `PUT /api/definitions/:id` | Yes | user, admin |
| `GET /api/suggestions` | Yes | admin |
| `POST /api/suggestions/:id/*` | Yes | admin |

- JWTs verified on every authenticated request using Auth0's JWKS endpoint (public keys cached in-worker).
- Role extracted from JWT claims. Middleware rejects before handler executes.

### Rate Limiting

- Cloudflare Workers supports rate limiting via the Rate Limiting API (or a simple in-memory counter per IP for the prototype).
- Targets:
  - Read endpoints: 60 requests/minute per IP
  - Write endpoints: 10 requests/minute per user
- Protects against abuse without impacting normal usage (a user doing 3 searches/day is nowhere near 60/min).

### Content Security

- User-submitted definitions stored as plain text, never rendered as HTML.
- Frontend renders definitions with React (auto-escapes), preventing XSS.
- CORS configured to allow only the Pages domain (`https://<project>.pages.dev`). Bot and MCP server calls are server-to-server (no CORS needed).

---

## 9. Observability

### What to Monitor

| Signal | How | Alert Threshold |
|--------|-----|-----------------|
| **Request latency (p95)** | Cloudflare Workers analytics (built-in) | > 200ms |
| **Error rate (5xx)** | Cloudflare Workers analytics | > 1% of requests |
| **D1 query latency** | Custom timing in Worker (`console.log` + Cloudflare Logpush) | > 50ms |
| **Suggestion queue depth** | Periodic check: `SELECT COUNT(*) FROM suggestions WHERE status = 'pending'` | > 50 pending (admin might not be reviewing) |
| **Auth failures** | Count of 401/403 responses | Spike > 10x baseline (possible token misconfiguration or attack) |
| **Cache hit rate** | Cloudflare Cache analytics | < 80% (investigate if cache is being bypassed) |

### Logging

- Workers log to `console.log`, viewable via `wrangler tail` (real-time) or Cloudflare dashboard (last 24 hours).
- Structured JSON logs: `{ "event": "search", "term": "PM", "results": 3, "latencyMs": 12, "cached": false }`.
- No PII logged (no user names, emails, or IPs in application logs).

### Tracing (future)

- If needed, add a `X-Request-Id` header generated at the edge and propagated to all internal calls (API, D1, cache). Enables end-to-end request tracing across channels.

---

## 10. Scaling Path

The prototype architecture handles the current workload with massive headroom. Here is how each component evolves if Lingo grows from a side project to a company-wide tool.

| Scale | Users | Terms | Changes Required |
|-------|-------|-------|-----------------|
| **Prototype** | 1 (author) | ~30 (seed) | Current architecture. D1, free tier everything. |
| **Pilot** | 50–200 | ~500 | No changes. D1 and Workers handle this easily. Add Cloudflare Access or swap Auth0 for Azure AD. |
| **Department-wide** | 1,000–5,000 | ~2,000 | Add CDN caching (Layer 1). Consider full-text search (SQLite FTS5 on D1). Add bulk import. |
| **Company-wide** | 10,000–50,000 | ~5,000 | Migrate D1 to managed Postgres (Neon/Supabase) for full-text search, better concurrency, and larger storage. Add Redis/KV cache layer. Move auth to corporate Azure AD. |
| **Multi-org / SaaS** | 100,000+ | ~50,000+ | Multi-tenant data isolation. Per-org databases or row-level security. Move off Cloudflare to a dedicated cloud (AWS/Azure) with proper VPC, WAF, and compliance controls. |

### What stays the same at every scale

- **API-first architecture**: All channels still consume the same REST API.
- **Channel adapters are unchanged**: Web, Teams bot, MCP server — none of them care where the API runs or what database backs it.
- **TypeScript end-to-end**: The language and type system scale with the codebase.
- **Drizzle ORM**: Supports both SQLite and Postgres with the same schema definitions. Migration is a config change, not a rewrite.
