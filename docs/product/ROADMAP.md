# Product Roadmap — claude-docs

## Overview
This roadmap tracks the three-phase build-out of the claude-docs site from scaffold to full reference. Dates are relative to project kickoff (Week 1 = first week of active development).

---

## Now — Phase 1: Foundation (Weeks 1–4)

*Goal: A deployable site with the highest-traffic documentation sections live.*

| Feature | Description | Priority | Dependencies |
|---------|-------------|----------|--------------|
| Site scaffold | Next.js + MDX setup, Tailwind, routing, layout components | P0 | — |
| Getting Started guide | Installation, first run, basic mental model | P0 | Scaffold |
| Settings reference | Complete `settings.json` schema with defaults and examples | P0 | Scaffold |
| Slash commands reference | All `/commands` documented with usage and examples | P0 | Scaffold |
| Hooks reference | All hook events, payload shapes, example scripts | P0 | Scaffold |
| Search (basic) | Client-side full-text search across all pages | P0 | Content exists |
| Dark/light mode | Respects system preference, user-toggleable | P1 | Scaffold |
| Deployment pipeline | Vercel deploy on push to `main`, PR previews | P0 | Scaffold |

---

## Next — Phase 2: Complete Reference (Weeks 5–10)

*Goal: 100% feature coverage. Agent SDK documented. Navigation polished.*

| Feature | Description | Priority | Dependencies |
|---------|-------------|----------|--------------|
| Agent SDK reference | All tools, parameters, agent types, patterns | P0 | Phase 1 complete |
| MCP servers guide | What MCP is, available servers, how to add custom ones | P0 | Phase 1 complete |
| Skills documentation | Built-in skills, how to create custom skills, skill creator | P1 | Agent SDK docs |
| Memory system guide | Types of memory, MEMORY.md format, when to use | P1 | Phase 1 complete |
| Keybindings reference | Default bindings, `keybindings.json` customization | P1 | Phase 1 complete |
| Worktrees guide | What worktrees are, when to use, limitations | P1 | Phase 1 complete |
| IDE integration guide | VS Code, JetBrains setup and feature differences | P1 | Phase 1 complete |
| Algolia DocSearch | Replace client-side search with Algolia for better relevance | P2 | Phase 1 search live |
| Versioned docs | `/latest` and version switcher in nav | P2 | Full content coverage |

---

## Later — Phase 3: Polish & Growth (Week 11+)

*Goal: Community contribution flywheel, advanced content, site quality.*

| Feature | Description | Priority | Dependencies |
|---------|-------------|----------|--------------|
| Contributing guide (external) | How community members can submit doc improvements | P1 | Phase 2 complete |
| Changelog page | Auto-generated or curated release notes per version | P2 | Versioned docs |
| Advanced patterns guide | Real-world hook scripts, MCP compositions, workflows | P2 | Phase 2 complete |
| Interactive examples | Runnable code snippets in the browser (sandboxed) | P3 | — |
| Localization scaffolding | i18n framework in place, no translations yet | P3 | Phase 2 complete |
| Analytics dashboard | Internal view of what pages/searches are most used | P2 | Algolia + analytics |

---

## Milestones

| Milestone | Target | Description |
|-----------|--------|-------------|
| M1: First deploy | Week 2 | Empty scaffold live at production URL |
| M2: Core reference live | Week 4 | Getting Started + Settings + Hooks + Slash Commands |
| M3: Full coverage | Week 10 | All Claude Code features documented |
| M4: v1.0 launch | Week 12 | Polished, searched, versioned, announced |

---

## Cut / Won't Do
- Video content (out of scope, see PRD)
- Comment system (no plans)
- Translations for v1 (scaffolding only if it's free)
