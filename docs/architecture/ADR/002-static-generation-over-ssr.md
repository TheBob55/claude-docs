# ADR 002 — Static Generation Over Server-Side Rendering

**Status:** Proposed  
**Date:** 2026-04-28  
**Author:** Rob T

---

## Context

Next.js supports multiple rendering modes: Static Site Generation (SSG), Server-Side Rendering (SSR), and Incremental Static Regeneration (ISR). For a documentation site, the rendering model affects: hosting cost, performance, deployment complexity, and cache invalidation behavior.

---

## Decision

**Use Static Site Generation (SSG) exclusively for all documentation pages.**

All pages are generated at build time via `generateStaticParams` and exported as static HTML. The site is deployed as a static asset bundle to Vercel's CDN.

---

## Rationale

1. Documentation content changes only on deploy — there is no dynamic per-request data
2. Static pages are served from CDN edge nodes globally, with sub-50ms TTFB for most users
3. No server infrastructure to manage or pay for beyond Vercel's free tier
4. Crawlers and search engines see complete HTML — no hydration required for indexing
5. If Vercel is unavailable, the static bundle can be hosted anywhere (GitHub Pages, Netlify, S3)

---

## Consequences

**Positive:**
- Zero server costs
- Maximum performance (edge-cached HTML)
- No runtime failure modes (no server to crash)
- Simple deployment: `next build && next export`

**Negative:**
- Content updates require a full rebuild (acceptable — doc sites don't need live updates)
- Search index is stale until next deploy (acceptable for docs)
- No personalization or per-user features possible without client-side JS additions

**Not Applicable:**
- ISR is not needed — docs aren't fetched from a CMS with unpredictable update cadences
