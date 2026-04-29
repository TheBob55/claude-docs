# Dependency Inventory — claude-docs

<!-- SPECULATIVE: No package.json exists yet. This inventory lists the planned production and development dependencies for the Next.js MDX docs site. Update this file immediately after running the initial scaffold command and installing packages. -->

---

## Runtime / Production Dependencies

| Package | Version (planned) | Purpose | License | Health | Notes |
|---------|------------------|---------|---------|--------|-------|
| `next` | `^14.x` | Framework — App Router, SSG, MDX pipeline | MIT | Active | Core dependency; pin minor version |
| `react` | `^18.x` | UI runtime | MIT | Active | Required by Next.js |
| `react-dom` | `^18.x` | DOM renderer for React | MIT | Active | Required by Next.js |
| `@next/mdx` | `^14.x` | MDX support for Next.js App Router | MIT | Active | Medium risk — App Router MDX support is newer; test carefully |
| `@mdx-js/react` | `^3.x` | MDX React context provider | MIT | Active | Enables custom components in MDX |
| `gray-matter` | `^4.x` | YAML frontmatter parsing from MDX files | MIT | Active | Stable, widely used |
| `next-themes` | `^0.x` | Dark/light mode with SSR flash prevention | MIT | Active | Small, focused library |
| `fuse.js` | `^7.x` | Client-side fuzzy search (Phase 1 only) | Apache-2.0 | Active | Replaced by Algolia in Phase 2 |
| `shiki` | `^1.x` | Server-side syntax highlighting for code blocks | MIT | Active | Produces accessible HTML; large package — tree-shake carefully |
| `remark-gfm` | `^4.x` | GitHub Flavored Markdown (tables, strikethrough, etc.) | MIT | Active | — |
| `rehype-slug` | `^6.x` | Auto-generates `id` attributes for headings | MIT | Active | Required for anchor links |
| `rehype-autolink-headings` | `^7.x` | Adds anchor links to headings | MIT | Active | Use with `rehype-slug` |

---

## Development Dependencies

| Package | Version (planned) | Purpose | License | Health | Notes |
|---------|------------------|---------|---------|--------|-------|
| `typescript` | `^5.x` | Type checking | Apache-2.0 | Active | Required |
| `tailwindcss` | `^3.x` | Utility-first CSS framework | MIT | Active | v4 not yet stable for production |
| `postcss` | `^8.x` | Required by Tailwind | MIT | Active | — |
| `autoprefixer` | `^10.x` | CSS vendor prefixes (required by Tailwind) | MIT | Active | — |
| `eslint` | `^8.x` | Linting | MIT | Active | — |
| `eslint-config-next` | `^14.x` | Next.js ESLint rules | MIT | Active | Includes React + TypeScript rules |
| `prettier` | `^3.x` | Code formatting | MIT | Active | Opinionated; configure once and don't fight it |
| `vitest` | `^1.x` | Unit test runner | MIT | Active | Fast; native ESM |
| `@testing-library/react` | `^14.x` | React component testing utilities | MIT | Active | — |
| `@testing-library/user-event` | `^14.x` | User interaction simulation | MIT | Active | — |
| `@playwright/test` | `^1.x` | E2E browser testing | Apache-2.0 | Active | — |
| `linkinator` | `^5.x` | Broken link checker for CI | Apache-2.0 | Active | Run against built output |
| `@types/react` | `^18.x` | TypeScript types for React | MIT | Active | — |
| `@types/node` | `^20.x` | TypeScript types for Node.js | MIT | Active | — |

---

## License Summary

All planned dependencies use MIT or Apache-2.0 licenses. No GPL, LGPL, or proprietary licenses in the dependency tree. This is appropriate for an MIT-licensed open-source project.

---

## Flags

- `fuse.js` — Apache-2.0 license is compatible with MIT. No issue.
- `shiki` — Large bundle. Ensure only needed language grammars are imported (not the entire 100+ language set).
- `@next/mdx` — Watch for breaking changes between Next.js minor versions. The App Router MDX integration has changed between 13.x and 14.x. Pin exact Next.js version and upgrade intentionally.

---

## How to Update This File

After running `pnpm install`, update this file with:
1. Actual installed versions (replace "planned" with exact version)
2. Run `pnpm audit` and note any vulnerabilities here
3. Remove any packages listed here that weren't actually installed
