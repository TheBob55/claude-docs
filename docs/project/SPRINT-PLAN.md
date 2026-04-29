# Sprint Plan — claude-docs

---

## Current Sprint: Sprint 1 — Foundation

**Sprint Goal:** A deployable Next.js scaffold with the layout shell live on Vercel, and the Getting Started section written and rendering correctly.

**Definition of Done:** The site is live at a Vercel URL. A visitor can navigate from the homepage to all three Getting Started pages. Dark mode works. CI is green.

**Capacity:** Solo developer, evenings and weekends. Estimated 8–12 hours available this sprint.

---

## Sprint Backlog

| # | Task | Assignee Role | Size | Status | Dependencies |
|---|------|--------------|------|--------|--------------|
| 1 | Initialize Next.js 14 scaffold with TypeScript, Tailwind, ESLint | Engineering | S | To Do | — |
| 2 | Configure Tailwind dark mode (`darkMode: 'class'`), install `next-themes` | Engineering | S | To Do | Task 1 |
| 3 | Build `NavBar` component (logo, theme toggle, search button placeholder) | Engineering + Design | M | To Do | Task 2 |
| 4 | Build `Sidebar` component (static nav config, active page highlight) | Engineering + Design | M | To Do | Task 3 |
| 5 | Build `DocLayout` (composes sidebar + content area) | Engineering | S | To Do | Task 4 |
| 6 | Wire up `@next/mdx` pipeline; configure `shiki` for syntax highlighting | Engineering | M | To Do | Task 5 |
| 7 | Create `nav.config.ts` with full planned content hierarchy (stubs) | Engineering | S | To Do | Task 6 |
| 8 | Write `content/getting-started/installation.mdx` | Product/Engineering | M | To Do | Task 7 |
| 9 | Write `content/getting-started/first-run.mdx` | Product/Engineering | M | To Do | Task 8 |
| 10 | Write `content/getting-started/key-concepts.mdx` | Product/Engineering | M | To Do | Task 9 |
| 11 | Build `Callout` and `CodeBlock` MDX components; register in `mdx-components.tsx` | Engineering | S | To Do | Task 6 |
| 12 | Connect Vercel project; first production deploy | DevOps | S | To Do | Task 7 |
| 13 | Set up GitHub Actions CI workflow (lint → typecheck → validate → test → build) | DevOps | S | To Do | Task 1 |
| 14 | Verify Getting Started section works end-to-end | QA | S | To Do | Tasks 8–10, 12 |

---

## Carry-Over / Not This Sprint

The following are planned but deferred to Sprint 2:
- Search implementation (needs content to index)
- Reference section content (Settings, Hooks, Slash Commands)
- TableOfContents component
- Custom 404 page
- `PageNav` (previous/next) component

---

## Capacity Notes

This is a solo project worked in off-hours. A realistic sprint velocity is 3–4 medium tasks per week. At this pace:
- Sprint 1 (scaffold + Getting Started) = ~2 weeks
- Sprint 2 (core reference content) = ~3 weeks
- Sprint 3 (remaining content + search) = ~3 weeks

Don't treat these sprints as hard deadlines — use them to stay focused on one phase at a time.
