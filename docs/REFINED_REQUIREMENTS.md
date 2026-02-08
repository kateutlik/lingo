# Refined Requirements

This document captures decisions and refinements made on top of the [original ideation](./APPLICATION_IDEATION.md).

---

## Scope & Identity

- **Lingo is an enterprise glossary, not just an abbreviation decoder.** It is a broader enterprise dictionary that covers abbreviations, terms, jargon, project codenames, internal naming conventions, and any other vocabulary that employees need to look up.
- **Competitive positioning:** Existing solutions (Confluence pages, SharePoint lists, shared spreadsheets) fail because information gets buried, scattered, and stale. Lingo is a simple, elegant, always-available tool focused on one thing — helping people understand the language of their organization.

## Data Model

- A single term can have **multiple meanings**. For example, "PM" might mean _Project Manager_, _Product Manager_, or _Post Meridiem_ depending on context. The data model must support this as a first-class concept — one term, many definitions, each potentially scoped to a department or context.

## Features — In Scope for Prototype

- **Search**: Exact, case-insensitive match. Free-form / fuzzy / prompt-style searches are out of scope for now.
- **Browse**: Users can look through entries.
- **Suggest**: Any user can suggest a new entry or an edit to an existing one.
- **Admin management**: Admins can add, edit, and approve/reject user suggestions.
- **Approval workflow**: Kept deliberately primitive for the prototype. Will be elaborated once the product is proven with real end users.
- **API**: A public API that enables integrations (MCP, Teams bot, etc.).
- **MCP integration**: To bring glossary lookups into GitHub Copilot workflows.
- **MS Teams bot**: A key interaction channel. Users should be able to run `/lingo <term>` in Teams and get results. This is not just a nice-to-have — it is part of the product vision.

## Features — Explicitly Out of Scope for Now

- **Frequently searched terms**: Not building this for the prototype.
- **Free-form / fuzzy / prompt-style search**: Only exact case-insensitive matching for now.
- **Bulk import**: Not in the prototype, but acknowledged as important for production seeding.
- **Browse by category / department**: Deferred; may revisit once the data model matures.

## Authentication

- **Prototype only**: Auth0 (free tier) will be used for the initial prototype. No real company data will be involved — this is a side project to validate UX, tested only by the author.
- **Production**: If Lingo is adopted as an internal tool, authentication will be revisited (likely Azure AD / Entra ID or whatever the organization uses). This is a known gap and intentionally deferred.

## Hosting & Infrastructure

- **Prototype stack**: Cloudflare Pages + Workers + D1.
  - Pages for the frontend.
  - Workers for the API / backend logic.
  - D1 (SQLite-based) for the database.
- **Cost**: Expected to be within Cloudflare's free tier for prototype-level traffic.
- **Production**: If this becomes an internal project, hosting and storage will be reconsidered to fit corporate infrastructure requirements.

## Key Decisions Log

| # | Decision | Rationale |
|---|----------|-----------|
| 1 | Broader glossary, not just abbreviations | Maximizes value for the organization |
| 2 | Multiple meanings per term | Reflects real-world usage in large orgs |
| 3 | Auth0 for prototype only | Side project; production auth TBD |
| 4 | Primitive approval workflow | Prove the product first, elaborate later |
| 5 | No frequently-searched feature | Not essential for prototype validation |
| 6 | Exact case-insensitive search only | Keep it simple; no fuzzy/prompt search yet |
| 7 | Cloudflare Pages + Workers + D1 | Free/cheap, modern, sufficient for prototype |
| 8 | Teams bot is part of the vision | `/lingo <term>` in Teams is a core use case |
