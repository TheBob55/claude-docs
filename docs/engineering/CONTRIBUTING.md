# Contributing to claude-docs

Thank you for helping make Claude Code's documentation better. This guide covers everything from setting up your environment to getting a PR merged.

---

## Quick Start

### Prerequisites
- Node.js 20+ (`node --version`)
- pnpm 8+ (`pnpm --version` — install with `npm install -g pnpm`)
- Git

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/TheBob55/claude-docs.git
cd claude-docs

# 2. Install dependencies
pnpm install

# 3. Start the dev server
pnpm dev
```

The site will be live at `http://localhost:3000`. Changes to `.mdx` content files and React components hot-reload automatically.

---

## Project Structure

```
claude-docs/
├── app/                    # Next.js App Router pages and layouts
│   ├── layout.tsx          # Root layout (nav, theme, fonts)
│   └── docs/               # Documentation pages
├── components/             # Shared React components
├── content/                # MDX documentation files (THIS IS WHERE MOST EDITS GO)
│   ├── getting-started/
│   ├── reference/
│   ├── guides/
│   └── agent-sdk/
├── lib/                    # Utilities (frontmatter parsing, nav generation)
├── scripts/                # Build-time scripts (search index, content validation)
├── public/                 # Static assets
└── docs/                   # Project documentation (you are here)
    └── architecture/       # Where to understand how this site is built
```

For the architecture overview, see [../architecture/SYSTEM-DESIGN.md](../architecture/SYSTEM-DESIGN.md).

---

## Making a Documentation Change

Most contributions are content changes in `content/`. Here's the workflow:

### 1. Find or Create the Right File

Content files live in `content/{section}/{page}.mdx`. The section must match a key in `nav.config.ts`.

### 2. Update Frontmatter

Every MDX file requires this frontmatter:

```yaml
---
title: Hooks Reference
description: Complete reference for all Claude Code hook events, payload shapes, and example scripts.
section: reference
order: 3
updated: 2026-04-28
---
```

**Update `updated` to today's date** when you make a substantive content change.

### 3. Use the Correct MDX Components

| Need | Component |
|------|-----------|
| Warning, tip, or note callout | `<Callout type="warning|tip|note">` |
| Code block with filename | `<CodeBlock filename="settings.json" language="json">` |
| Two-column comparison | `<Comparison>` |

Never use raw HTML in MDX.

### 4. Test Locally

```bash
pnpm build     # Full build — catches MDX errors and broken links
pnpm dev       # For live editing
```

---

## Running Tests

```bash
pnpm test           # Unit tests (Vitest)
pnpm test:e2e       # E2E tests (Playwright) — requires pnpm build first
pnpm lint           # ESLint
pnpm typecheck      # TypeScript
pnpm validate       # Content frontmatter validation
```

All of these run automatically on PRs. A PR cannot merge if any of these fail.

---

## Branching and Commits

```bash
# Create a feature branch from main
git checkout -b docs/add-hooks-examples

# Commit message format
git commit -m "docs(hooks): add three example scripts for common workflows"
```

**Commit message prefixes:**
- `docs(section):` — content change in a specific section
- `feat:` — new site feature (component, page)
- `fix:` — bug fix
- `chore:` — dependency update, config change

---

## Opening a Pull Request

1. Push your branch: `git push -u origin docs/add-hooks-examples`
2. Open a PR on GitHub — the PR template will ask you to:
   - Describe what changed and why
   - Confirm you've run `pnpm build` locally
   - Check that `updated` frontmatter is current
3. A Vercel preview deployment will auto-deploy your branch — include the preview URL in the PR description
4. PRs are reviewed by Rob T. Expect feedback within 48 hours.

---

## Code Review Expectations

- **For content PRs:** Review focuses on accuracy, completeness, and adherence to the MDX conventions in [CODING-STANDARDS.md](./CODING-STANDARDS.md).
- **For component PRs:** Review focuses on accessibility, TypeScript correctness, and whether the component fits the design system.
- All CI checks must pass before merge.
- Squash-merge is preferred to keep the main branch history clean.

---

## Filing Issues

Use GitHub Issues for:
- Incorrect or outdated documentation
- Missing documentation for a Claude Code feature
- Broken links or rendering bugs
- Feature requests for the site itself

Use the bug template at [../qa/BUG-TEMPLATE.md](../qa/BUG-TEMPLATE.md) as a guide for issue structure.
