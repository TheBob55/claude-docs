# Project Milestones — claude-docs

Major milestones from project inception to v1.0 launch and beyond.

---

| # | Milestone | Target (relative) | Key Deliverables | Status |
|---|-----------|------------------|-----------------|--------|
| M0 | Repository created | Week 0 (done) | LICENSE, initial commit | ✅ Done |
| M1 | Documentation suite generated | Week 0 (done) | All role docs in `docs/` | ✅ Done |
| M2 | First deploy live | Week 2 | Next.js scaffold on Vercel; empty-ish site live at production URL | ⬜ Not started |
| M3 | Getting Started section complete | Week 4 | Installation, First Run, Key Concepts pages live; CI passing | ⬜ Not started |
| M4 | Core reference live | Week 6 | Settings, Hooks, Slash Commands reference pages live | ⬜ Not started |
| M5 | Search working | Week 7 | Fuse.js search modal live; indexes all existing content | ⬜ Not started |
| M6 | Agent SDK documented | Week 9 | Tools reference, agent types, patterns pages live | ⬜ Not started |
| M7 | Full feature coverage | Week 11 | All Claude Code features documented (MCP, memory, worktrees, keybindings, IDE) | ⬜ Not started |
| M8 | v1.0 Launch | Week 12 | Polish complete; Lighthouse ≥ 95; zero broken links; announced | ⬜ Not started |
| M9 | Algolia search (Phase 2) | Week 16 | Client-side Fuse.js replaced with Algolia DocSearch | ⬜ Backlog |
| M10 | Versioned docs | Week 20 | Version switcher in nav; `/latest` alias; at least 2 versions | ⬜ Backlog |

---

## Milestone Detail

### M2 — First Deploy Live (Week 2)
The empty scaffold exists and is accessible at a Vercel URL. Layout chrome is in place (navbar, sidebar, content area). No content yet — stub pages are acceptable. This milestone proves the deployment pipeline works.

### M3 — Getting Started Complete (Week 4)
The three most important pages for new users exist and are readable. A visitor arriving for the first time can complete the Getting Started guide without any external resources. CI is passing on every PR.

### M4 — Core Reference Live (Week 6)
The three highest-traffic reference pages are live. These are the pages most likely to be linked to from external sources (GitHub issues, forum posts). Quality bar: every setting key, hook event, and slash command documented with type, default, and example.

### M8 — v1.0 Launch (Week 12)
The site covers 100% of Claude Code's public feature surface. Quality metrics are met. The v1.0 announcement can be made (GitHub release, post in relevant communities). After this milestone, the project shifts to maintenance mode with updates as Claude Code releases new features.

---

## Status Legend
- ✅ Done
- 🔄 In progress
- ⬜ Not started
- ⏸ Blocked
