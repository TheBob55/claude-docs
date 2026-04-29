# Feature Catalog — claude-docs

All features and documentation sections tracked here. Derived from the intended Claude Code feature surface and planned site structure.

<!-- SPECULATIVE: No source code exists yet. This catalog reflects the planned content architecture. -->

| Feature Name | Status | Module / Route | Owner Role | Notes |
|---|---|---|---|---|
| Site scaffold & layout | Planned | `/` (root layout) | Engineering | Next.js app router, shared nav/sidebar |
| Homepage / landing | Planned | `/` | Design + Product | Entry point, quick-start CTA |
| Getting Started guide | Planned | `/docs/getting-started` | Product + Engineering | Install → first run → mental model |
| Settings reference | Planned | `/docs/settings` | Engineering | `settings.json` schema, all keys documented |
| Slash commands reference | Planned | `/docs/slash-commands` | Engineering | All `/command` entries with args and examples |
| Hooks reference | Planned | `/docs/hooks` | Engineering | Hook events, payload shapes, script examples |
| Agent SDK reference | Planned | `/docs/agent-sdk` | Engineering | Tools, agent types, parameters, patterns |
| MCP servers guide | Planned | `/docs/mcp-servers` | Engineering | What MCP is, builtin + custom servers |
| Skills documentation | Planned | `/docs/skills` | Engineering | Built-in skills, custom skill authoring |
| Memory system guide | Planned | `/docs/memory` | Engineering | Memory types, MEMORY.md, when to use |
| Keybindings reference | Planned | `/docs/keybindings` | Engineering | Default bindings, `keybindings.json` |
| Worktrees guide | Planned | `/docs/worktrees` | Engineering | What they are, use cases, limitations |
| IDE integrations guide | Planned | `/docs/ide-integrations` | Engineering | VS Code, JetBrains differences |
| Search | Planned | Global (all pages) | Engineering | Client-side first, Algolia later |
| Dark / light mode toggle | Planned | Global (nav component) | Design | System-preference default |
| Versioned docs | Planned | `/docs/[version]/...` | Engineering | Phase 2; `latest` alias always points to current |
| 404 / error page | Planned | `/not-found` | Design | Custom, helpful error page |
| Changelog page | Planned | `/changelog` | Product | Phase 3 |
| Contributing guide | Planned | `/contributing` | Engineering | Phase 3, for community PRs |
| CI / deployment pipeline | Planned | N/A (infra) | DevOps | Vercel deploy, PR previews, link checker |
| PR preview deployments | Planned | N/A (infra) | DevOps | Auto-deploy each PR to unique URL |
