# Data Model Documentation — claude-docs

<!-- SPECULATIVE: No database exists. claude-docs is a static site. The "data model" here describes the content schema — MDX frontmatter, page hierarchy, and the search index shape. -->

---

## Content Architecture

This is a static site. There is no relational database. All "data" is:
1. **MDX files** — the canonical source of truth for all documentation content
2. **Frontmatter** — structured metadata embedded in each MDX file
3. **`nav.config.ts`** — the sidebar/navigation hierarchy (proposed file)
4. **`search-index.json`** — a build-time-generated JSON file consumed by the search UI

---

## MDX Page Schema

Every documentation page is an `.mdx` file with YAML frontmatter.

```
<!-- PROPOSED SCHEMA -->
```

```yaml
---
title: string           # Page title (used in <title>, sidebar, search results)
description: string     # One-sentence description (used in <meta description> and search snippets)
section: string         # Top-level nav section (e.g., "Getting Started", "Reference", "Guides")
order: number           # Sort order within its section (lower = higher in sidebar)
tags: string[]          # Optional: search tags (e.g., ["hooks", "automation", "settings"])
updated: string         # ISO date of last meaningful content update (e.g., "2026-04-28")
---
```

### Field Rules
- `title` — required; max 60 characters; used in `<title>` and `<h1>`
- `description` — required; max 160 characters; used in `<meta description>`
- `section` — required; must match a key in `nav.config.ts`
- `order` — required; integer; determines sidebar sort position within section
- `tags` — optional; lowercase, hyphenated strings
- `updated` — required; ISO 8601 date string; displayed as "last updated" footer

---

## Navigation Config Schema

`nav.config.ts` defines the sidebar tree. Shape:

```
<!-- PROPOSED SCHEMA -->
```

```typescript
type NavSection = {
  title: string;        // Section heading in sidebar
  slug: string;         // URL prefix (e.g., "getting-started")
  pages: NavPage[];
};

type NavPage = {
  title: string;        // Display title (overrides frontmatter title if set)
  slug: string;         // Page slug (e.g., "installation")
  // Full URL = /docs/{section.slug}/{page.slug}
};
```

---

## Search Index Schema

Generated at build time by `scripts/build-search-index.ts`. Consumed client-side by Fuse.js.

```
<!-- PROPOSED SCHEMA -->
```

```typescript
type SearchRecord = {
  id: string;           // Unique: section-slug + "/" + page-slug
  title: string;        // Page title
  description: string;  // Page description (from frontmatter)
  section: string;      // Section title
  url: string;          // Absolute path: /docs/{section}/{page}
  content: string;      // Plain text content (stripped of MDX/HTML, for full-text search)
  headings: string[];   // Array of h2/h3 text for section-level search
};
```

---

## Entity Relationship (Conceptual)

```mermaid
erDiagram
    NAV_SECTION {
        string title
        string slug
    }
    MDX_PAGE {
        string title
        string description
        string section
        int order
        string[] tags
        date updated
        string content
    }
    SEARCH_RECORD {
        string id
        string title
        string description
        string section
        string url
        string content
        string[] headings
    }

    NAV_SECTION ||--o{ MDX_PAGE : "contains"
    MDX_PAGE ||--|| SEARCH_RECORD : "generates"
```

---

## File System Layout (Content)

```
content/
├── getting-started/
│   ├── installation.mdx
│   ├── first-run.mdx
│   └── key-concepts.mdx
├── reference/
│   ├── settings.mdx
│   ├── slash-commands.mdx
│   ├── hooks.mdx
│   └── keybindings.mdx
├── guides/
│   ├── mcp-servers.mdx
│   ├── memory-system.mdx
│   ├── worktrees.mdx
│   └── ide-integrations.mdx
└── agent-sdk/
    ├── overview.mdx
    ├── tools.mdx
    ├── agent-types.mdx
    └── patterns.mdx
```

Each directory maps to a nav section. Each file maps to a page within that section.
