# Implementation Plan — claude-docs

Ordered build sequence. Each step depends on the previous. Start here after reading the [SYSTEM-DESIGN](../architecture/SYSTEM-DESIGN.md) and [ADR 001](../architecture/ADR/001-initial-stack-selection.md).

---

## Current State

The repository contains only a `LICENSE` file. Nothing is scaffolded.

---

## Status Key

| Symbol | Meaning |
|--------|---------|
| ⬜ Not Started | Work has not begun |
| 🔄 In Progress | Currently being worked on |
| ✅ Done | Complete — all acceptance criteria met |
| ⏸ Blocked | Cannot proceed; see notes in step |

The iterate skill (`.claude/skills/iterate/SKILL.md`) reads and updates these statuses automatically. You can also edit them manually.

---

## Build Sequence

### Step 1 — Project Scaffold
**Status:** ⬜ Not Started  
**Complexity:** S  
**What:** Initialize the Next.js 14 project with TypeScript, Tailwind CSS, and ESLint.

```bash
pnpm create next-app claude-docs --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
```

**Acceptance criteria:**
- `pnpm dev` starts successfully on port 3000
- `pnpm build` produces a static export without errors
- TypeScript strict mode is enabled in `tsconfig.json`
- Tailwind is configured with `darkMode: 'class'`

---

### Step 2 — Core Layout Components
**Status:** ⬜ Not Started  
**Complexity:** M  
**Dependencies:** Step 1  
**What:** Build the shell: top nav, sidebar, content area, mobile menu. No content yet — just the chrome.

Components to build:
- `NavBar` — top navigation with logo, search button, theme toggle
- `Sidebar` — collapsible section tree driven by `nav.config.ts`
- `DocLayout` — wraps every docs page with nav + sidebar
- `ThemeToggle` — dark/light switcher via `next-themes`

**Acceptance criteria:**
- Layout renders correctly in both dark and light mode
- Sidebar is keyboard-navigable
- Mobile layout collapses sidebar to a hamburger menu
- No content pages exist yet — sidebar renders from a stub config

---

### Step 3 — MDX Pipeline
**Status:** ⬜ Not Started  
**Complexity:** M  
**Dependencies:** Step 2  
**What:** Wire up `@next/mdx` for App Router. Configure `shiki` for syntax highlighting. Set up frontmatter parsing with `gray-matter`.

**Acceptance criteria:**
- `.mdx` files in `content/` are served as pages under `/docs/`
- Frontmatter fields (`title`, `description`, `section`, `order`, `updated`) are parsed and available to the layout
- Code blocks render with syntax highlighting (test with a TypeScript and a bash example)
- Custom MDX components (`Callout`, `CodeBlock` with filename) are registered in `mdx-components.tsx`

**Technical debt to flag:** `@next/mdx` App Router support requires a custom `withMDX` wrapper in `next.config.ts` — this adds complexity. Document the exact config in code comments.

---

### Step 4 — Navigation Config + Sidebar Wiring
**Status:** ⬜ Not Started  
**Complexity:** S  
**Dependencies:** Step 3  
**What:** Create `nav.config.ts` with the full content hierarchy. Wire it to the `Sidebar` component.

**Acceptance criteria:**
- Sidebar reflects the full planned page hierarchy from [DATA-MODEL.md](../architecture/DATA-MODEL.md)
- Active page is highlighted in the sidebar
- Section headings collapse/expand correctly
- URL changes trigger correct sidebar state

---

### Step 5 — Core Content Pages (Getting Started)
**Status:** ⬜ Not Started  
**Complexity:** M  
**Dependencies:** Step 4  
**What:** Write the Getting Started section: Installation, First Run, Key Concepts. This is the highest-priority content (see [ROADMAP.md](../product/ROADMAP.md)).

Pages:
- `content/getting-started/installation.mdx`
- `content/getting-started/first-run.mdx`
- `content/getting-started/key-concepts.mdx`

**Acceptance criteria:**
- All three pages render with correct layout
- Internal links between pages work
- "What to read next" sections point to reference pages

---

### Step 6 — Reference Section: Settings, Hooks, Slash Commands
**Status:** ⬜ Not Started  
**Complexity:** L  
**Dependencies:** Step 5  
**What:** The three highest-traffic reference pages. Each requires deep knowledge of Claude Code's feature surface.

Pages:
- `content/reference/settings.mdx` — complete `settings.json` schema
- `content/reference/hooks.mdx` — all events, payloads, examples
- `content/reference/slash-commands.mdx` — all commands with args

**Acceptance criteria:**
- Every key/event/command documented with type, default, description, and example
- Pages include a table for quick scanning plus expanded detail sections below

---

### Step 7 — Client-Side Search
**Status:** ⬜ Not Started  
**Complexity:** M  
**Dependencies:** Step 6 (needs content to index)  
**What:** Build the search index generation script. Implement the `SearchModal` component with `Fuse.js`.

Files:
- `scripts/build-search-index.ts` — reads all MDX files, strips markup, outputs `public/search-index.json`
- `components/SearchModal.tsx` — keyboard-accessible modal, `Cmd+K` trigger, Fuse.js query
- Run index generation as part of `next build`

**Acceptance criteria:**
- `Cmd+K` / `/` opens the search modal from any page
- Typing a query returns relevant results within 100ms
- Pressing `Enter` on a result navigates to that page
- `Escape` closes the modal

---

### Step 8 — Remaining Reference + Guide Pages
**Status:** ⬜ Not Started  
**Complexity:** XL  
**Dependencies:** Step 7  
**What:** Complete the content coverage. This is the largest content effort.

Pages (in priority order):
1. `content/agent-sdk/tools.mdx` — all tools with full parameter docs
2. `content/agent-sdk/agent-types.mdx`
3. `content/guides/mcp-servers.mdx`
4. `content/guides/memory-system.mdx`
5. `content/reference/keybindings.mdx`
6. `content/guides/worktrees.mdx`
7. `content/guides/ide-integrations.mdx`

**Acceptance criteria:**
- 100% of Claude Code's public features are documented
- Every page passes the link checker in CI

---

### Step 9 — CI/CD Pipeline
**Status:** ⬜ Not Started  
**Complexity:** S  
**Dependencies:** Step 1 (can be done early in parallel with content)  
**What:** GitHub Actions workflow for PRs and main branch deploys. See [CI-CD.md](../devops/CI-CD.md).

**Acceptance criteria:**
- PR: lint → typecheck → test → build → link check runs automatically
- Merge to main: same + deploy to Vercel production
- PR previews are auto-deployed to unique URLs

---

### Step 10 — Polish + Launch
**Status:** ⬜ Not Started  
**Complexity:** M  
**Dependencies:** Steps 8 + 9  
**What:** Homepage, OG images, 404 page, sitemap, robots.txt, Changelog page, final accessibility pass.

**Acceptance criteria:**
- Lighthouse score ≥ 95 across all four categories on the Getting Started page
- Zero broken links reported by linkinator
- Custom 404 page exists and is helpful
- `sitemap.xml` is generated and correct

---

## Known Technical Debt

| Item | Severity | When to Fix |
|------|----------|-------------|
| `@next/mdx` App Router wiring is verbose | Low | If Next.js simplifies it in a future release |
| Client-side search (Fuse.js) has limited relevance tuning | Medium | Replace with Algolia in Phase 2 |
| MDX `updated` date is manual — not derived from `git log` | Low | Automate with a pre-commit hook |
| No content validation (broken frontmatter catches late) | Medium | Add a Zod schema check in CI |
