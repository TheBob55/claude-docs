# API Specification — claude-docs

<!-- SPECULATIVE: No routes exist yet. This is a static site — there are no traditional REST API endpoints. This document covers: (1) Next.js App Router page routes, (2) the one internal API route for search in Phase 1, and (3) the Algolia search integration in Phase 2. -->

---

## Page Routes

All pages are statically generated. Routes are defined by the file system under `app/`.

| Method | Path | Description | Auth Required |
|--------|------|-------------|---------------|
| GET | `/` | Homepage / landing page | No |
| GET | `/docs/getting-started/[slug]` | Getting started section pages | No |
| GET | `/docs/reference/[slug]` | Reference documentation pages | No |
| GET | `/docs/guides/[slug]` | How-to guides | No |
| GET | `/docs/agent-sdk/[slug]` | Agent SDK reference pages | No |
| GET | `/changelog` | Version changelog | No |
| GET | `/contributing` | Contributor guide | No |
| GET | `*` | 404 custom not-found page | No |

---

## Internal API Routes

### `GET /api/search`

<!-- SPECULATIVE: This route may not exist in Phase 1 if search is purely client-side (Fuse.js). Include if search is moved server-side or proxied. -->

**Phase 1:** No API route — search runs client-side using a pre-built `search-index.json` served as a static asset.

**Phase 2 (Algolia):** Search queries are sent directly from the browser to Algolia's API using a public search-only API key. No server-side proxy needed.

---

## Static Assets

| Path | Description |
|------|-------------|
| `/search-index.json` | Full-text search index generated at build time |
| `/sitemap.xml` | Auto-generated sitemap for SEO crawlers |
| `/robots.txt` | Search engine directives |
| `/og/[page].png` | Open Graph images (Phase 2, auto-generated) |

---

## External API Integration — Algolia DocSearch (Phase 2)

**Endpoint:** `https://{app-id}-dsn.algolia.net/1/indexes/{index-name}/query`

| Parameter | Value |
|-----------|-------|
| Method | POST |
| Auth | `X-Algolia-API-Key: {PUBLIC_SEARCH_KEY}` (client-safe) |
| Request body | `{ "query": string, "hitsPerPage": 10 }` |
| Response | `{ hits: [{ url, title, description, content }] }` |

The Algolia API key exposed client-side is a **search-only key** with no write permissions. This is the standard Algolia DocSearch pattern.

---

## Next.js Metadata API (Per-Page SEO)

Each page exports a `generateMetadata` function. This is not a network API but documents the metadata contract.

```typescript
// Expected shape for each page's metadata
export async function generateMetadata({ params }): Promise<Metadata> {
  return {
    title: `${page.title} — claude-docs`,
    description: page.description,
    openGraph: {
      title: page.title,
      description: page.description,
      type: 'article',
    },
  };
}
```
