# System Architecture Overview — claude-docs

<!-- SPECULATIVE: No implementation exists. This design reflects the recommended architecture for a Next.js MDX documentation site. -->

---

## High-Level Architecture

```mermaid
C4Context
    title claude-docs — System Context

    Person(dev, "Developer", "Uses Claude Code; reads docs for reference")
    Person(contributor, "Contributor", "Submits documentation PRs on GitHub")

    System(claudeDocs, "claude-docs", "Static documentation site for Claude Code — content, search, navigation")

    System_Ext(github, "GitHub", "Source repository, PR workflow, issue tracker")
    System_Ext(vercel, "Vercel", "CDN hosting, PR preview deployments, edge functions")
    System_Ext(algolia, "Algolia DocSearch", "Hosted search index (Phase 2)")

    Rel(dev, claudeDocs, "Reads documentation", "HTTPS")
    Rel(contributor, github, "Opens PRs with doc changes", "HTTPS")
    Rel(github, vercel, "Triggers deploy on push to main", "GitHub Actions / Vercel webhook")
    Rel(vercel, claudeDocs, "Serves the built static site", "CDN")
    Rel(claudeDocs, algolia, "Queries search index", "HTTPS API")
```

---

## Container Diagram

```mermaid
C4Container
    title claude-docs — Container View

    Person(dev, "Developer")

    Container(nextApp, "Next.js App", "Next.js 14, App Router", "Handles routing, page rendering, MDX processing")
    Container(mdxContent, "MDX Content Layer", "MDX + gray-matter", "Markdown source files with frontmatter; compiled to React at build time")
    Container(searchIdx, "Search Index", "Fuse.js (v1) / Algolia (v2)", "Full-text search across all doc pages")
    Container(uiComponents, "UI Component Library", "React + Tailwind CSS", "Layout, nav, sidebar, code blocks, callouts, search modal")

    System_Ext(vercel, "Vercel CDN")
    System_Ext(github, "GitHub")

    Rel(dev, vercel, "GET /docs/...", "HTTPS")
    Rel(vercel, nextApp, "Serves static HTML + JS", "CDN edge")
    Rel(nextApp, mdxContent, "Reads at build time", "fs")
    Rel(nextApp, uiComponents, "Renders", "React")
    Rel(nextApp, searchIdx, "Generates index at build time; queries at runtime", "JSON / API")
    Rel(github, vercel, "Push to main triggers rebuild", "Webhook")
```

---

## Component Breakdown

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| **App Router** | URL routing, page file layout, metadata | Next.js App Router |
| **MDX Pipeline** | Compile `.mdx` files to React components | `@next/mdx`, `remark`, `rehype` |
| **Content Layer** | Frontmatter parsing, page hierarchy, nav generation | `gray-matter`, custom scripts |
| **Search** | Full-text page search (Phase 1: client-side; Phase 2: Algolia) | `fuse.js` → Algolia DocSearch |
| **UI Components** | Shared layout, sidebar, code highlighting, callouts | React, Tailwind CSS, `shiki` |
| **Theme System** | Dark/light mode, CSS custom properties | Tailwind `darkMode: 'class'` + `next-themes` |
| **Build Pipeline** | Static generation, link checking, sitemap | Next.js SSG, `linkinator` |
| **Deployment** | Hosting, PR previews, CDN | Vercel |

---

## Data Flow — Request Lifecycle

```mermaid
sequenceDiagram
    participant Browser
    participant VercelCDN
    participant NextApp
    participant MDXFiles

    Note over VercelCDN,NextApp: Build time (on git push)
    MDXFiles->>NextApp: Read all .mdx files
    NextApp->>NextApp: Parse frontmatter, compile MDX to HTML
    NextApp->>NextApp: Generate search index JSON
    NextApp->>VercelCDN: Upload static assets

    Note over Browser,VercelCDN: Runtime (user visits)
    Browser->>VercelCDN: GET /docs/hooks
    VercelCDN->>Browser: Return pre-built HTML (< 50ms edge)
    Browser->>Browser: Hydrate React for search modal, theme toggle
    Browser->>VercelCDN: GET /search-index.json (on first search open)
    Browser->>Browser: Run Fuse.js query client-side
```

---

## External Dependencies and Integrations

| Service | Purpose | Required? | Notes |
|---------|---------|-----------|-------|
| **Vercel** | Hosting, CDN, PR previews | Yes | Free tier sufficient for public OSS site |
| **GitHub** | Source control, PR workflow, issue tracking | Yes | Repo already exists |
| **Algolia DocSearch** | Search (Phase 2) | No (Phase 1 uses Fuse.js) | Free for OSS docs; apply at algolia.com/docsearch |

---

## Security Model

**No authentication required.** This is a public, read-only documentation site. There are no user accounts, no database writes, and no sensitive data.

**Secrets management:**
- Vercel deployment tokens stored in GitHub Actions secrets
- Algolia API key (when added) is a **public search-only key** — safe to expose client-side
- No private API keys in the application at runtime

**Content security:**
- All content is static HTML served from a CDN
- No user-generated content
- CSP headers configured at Vercel edge (`X-Content-Type-Options`, `X-Frame-Options`)
- MDX compilation happens at build time — no runtime eval of user input
