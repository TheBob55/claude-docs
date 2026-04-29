# Technology Decisions Log — claude-docs

<!-- SPECULATIVE: No package.json exists. This log reflects the recommended stack decisions for the planned Next.js MDX documentation site. -->

| Technology | Category | Why Chosen | Alternatives Considered | Risk Level |
|---|---|---|---|---|
| **Next.js 14** | Framework | App Router, zero-config Vercel deploy, excellent MDX support, React ecosystem familiarity | Docusaurus, VitePress, Astro | Low — industry standard |
| **React 18** | UI Runtime | Required by Next.js; concurrent features available if needed | Vue, Svelte | Low |
| **TypeScript** | Language | Type safety for nav config, frontmatter schemas, search index shape; catches content schema drift at build time | Plain JavaScript | Low |
| **Tailwind CSS v3** | Styling | Utility-first enables rapid UI iteration; no CSS-in-JS runtime cost; excellent dark mode support via `darkMode: 'class'` | CSS Modules, styled-components, Emotion | Low |
| **MDX (`@next/mdx`)** | Content | Write docs as Markdown + embed React components inline (callouts, code tabs, API reference tables) | Contentlayer (deprecated), plain Markdown | Medium — `@next/mdx` App Router support is newer; pin version |
| **gray-matter** | Frontmatter parsing | De facto standard for YAML frontmatter in JS; zero dependencies | js-yaml directly | Low |
| **shiki** | Syntax highlighting | Server-side highlighting (no client JS cost); 100+ languages; VS Code theme compatible; produces accessible HTML | Prism.js, highlight.js | Low |
| **next-themes** | Theme toggle | Handles SSR flash of unstyled content; simple API; Tailwind `class` strategy compatible | Manual `localStorage` approach | Low |
| **Fuse.js** | Search (Phase 1) | Client-side, zero-server fuzzy search; simple to configure; works offline | Pagefind, MiniSearch | Low — replaced by Algolia in Phase 2 |
| **Algolia DocSearch** | Search (Phase 2) | Free for OSS documentation sites; excellent relevance; accessible UI component | Meilisearch, Typesense | Medium — requires application/approval |
| **pnpm** | Package manager | Faster installs than npm; strict dependency resolution; disk-efficient via content-addressable store | npm, yarn, bun | Low |
| **Vitest** | Unit testing | Fast; native ESM; compatible with React Testing Library; shares config with Vite toolchain used by Next.js | Jest | Low |
| **Playwright** | E2E testing | Cross-browser; excellent for static site navigation tests; built-in accessibility checks | Cypress, Puppeteer | Low |
| **linkinator** | Link checking | Crawls built site for broken internal/external links; runs in CI | broken-link-checker, lychee | Low |
| **Vercel** | Hosting / CDN | Zero-config Next.js deploy; automatic PR previews; global edge CDN; free tier sufficient | Netlify, Cloudflare Pages, GitHub Pages | Low |
| **ESLint + Prettier** | Code quality | Standard toolchain; `eslint-config-next` includes React and TypeScript rules | Biome | Low |
