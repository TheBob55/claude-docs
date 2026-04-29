# ADR 001 — Initial Stack Selection

**Status:** Proposed  
**Date:** 2026-04-28  
**Author:** Rob T

---

## Context

claude-docs needs to be a fast, maintainable, and contributor-friendly documentation site for Claude Code. The site will be content-heavy (20–50 pages at launch, growing to 100+), needs full-text search, must render code examples with syntax highlighting, and will be maintained by a single developer with occasional community PRs.

The choice of framework has downstream implications for: build performance, MDX support quality, component reusability, deployment simplicity, and contributor onboarding friction.

Three frameworks were evaluated.

---

## Options Considered

### Option A: Next.js 14 (App Router) + MDX
- **Pros:** Familiar to most React developers; excellent MDX support via `@next/mdx`; App Router enables per-page metadata and streaming; Vercel deployment is zero-config; large ecosystem; React components usable inline in content
- **Cons:** More setup than a dedicated docs framework; App Router MDX support requires some custom wiring; overkill if no interactivity is needed beyond search and theme toggle

### Option B: Docusaurus 3
- **Pros:** Purpose-built for documentation; built-in versioning, search, i18n; minimal configuration; strong community
- **Cons:** Opinionated structure limits customization; React but a specific Docusaurus flavor — harder to use arbitrary React components; slower build times for large sites; the "Docusaurus look" is hard to escape

### Option C: VitePress (Vue-based)
- **Pros:** Fastest build times; clean default theme; purpose-built for docs
- **Cons:** Vue — the rest of the Anthropic ecosystem is React; contributor friction for React developers; fewer MDX-style component options

---

## Decision

**Option A: Next.js 14 with App Router and MDX.**

Next.js is selected because:
1. The React ecosystem is the dominant context for contributors familiar with Claude Code's tooling
2. Vercel deployment is trivially zero-config for a Next.js project
3. Custom UI components (callouts, code tabs, interactive examples in Phase 3) are first-class React — no framework-specific abstractions
4. App Router's per-page `generateMetadata` enables precise SEO without a plugin
5. The codebase stays flexible: if parts of the site need server-side features in the future (auth for internal docs, API routes for a playground), Next.js can accommodate that without a rewrite

---

## Consequences

**Positive:**
- Developers familiar with React/Next.js can contribute without learning a new framework
- Vercel deploys in under 2 minutes with zero additional configuration
- Full control over styling and layout with Tailwind CSS
- MDX files are first-class: `.mdx` files in `app/docs/` are both the content and the route

**Negative:**
- More initial boilerplate than Docusaurus (sidebar config, nav generation, search wiring must be built manually)
- Built-in versioning requires custom implementation (Docusaurus gives this for free)
- Must wire up `shiki` or `rehype-highlight` manually for code syntax highlighting

**Risks:**
- Next.js App Router MDX support (`@next/mdx`) is relatively new — may encounter edge cases
- Mitigation: Pin to a specific `@next/mdx` version; write integration tests for MDX rendering
