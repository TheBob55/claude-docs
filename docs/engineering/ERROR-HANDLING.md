# Error Handling Strategy — claude-docs

This is a static documentation site. Most "errors" happen at build time, not runtime. This document covers both.

---

## Error Taxonomy

### 1. Build-Time Errors (Fatal — CI fails)

| Error Type | Cause | Handling |
|-----------|-------|---------|
| Invalid MDX frontmatter | Missing required field, wrong type, unknown key | Zod schema validation in `scripts/validate-content.ts` — fail with file path and field name |
| Broken internal link | `[text](../wrong-path)` pointing to non-existent page | `linkinator` run in CI against the built output — fail with specific broken URL |
| MDX syntax error | Invalid JSX in `.mdx` file | Next.js build fails with file + line number |
| Missing page referenced in `nav.config.ts` | Nav config points to a slug with no MDX file | Custom validation script at build time |
| TypeScript errors | Type violations in any `.ts/.tsx` file | `pnpm typecheck` step in CI |

**Rule:** A build that produces broken content must never deploy. All of the above cause a CI failure before Vercel deploys.

### 2. Runtime Errors (Should never reach the user — site is static)

| Error Type | Cause | Handling |
|-----------|-------|---------|
| Search modal crash | JavaScript exception in `SearchModal` | React Error Boundary wrapping the modal — shows "Search unavailable" message, logs to console |
| Theme flash on load | SSR/client hydration mismatch | `next-themes` handles this via `suppressHydrationWarning` on `<html>` — not a real error |
| Search index fetch failure | `/search-index.json` returns 404 (shouldn't happen; it's a static asset) | `SearchModal` catches the fetch error and shows "Search is temporarily unavailable" |

### 3. Navigation Errors

| Error Type | Cause | Handling |
|-----------|-------|---------|
| 404 — page not found | User follows a broken external link or old bookmark | Custom `app/not-found.tsx` — helpful message, link to homepage and sitemap |
| 500 — unexpected error | React rendering exception that escapes all boundaries | Next.js default error page — acceptable, should never happen on a static site |

---

## User-Facing Error Messages

**Principle:** Tell the user what happened and what to do next. Never expose stack traces or internal paths.

| Situation | Message |
|-----------|---------|
| Page not found (404) | "This page doesn't exist. It may have moved — try searching for what you need, or [browse all docs](/)." |
| Search unavailable | "Search is temporarily unavailable. You can [browse the full docs index](/) instead." |
| No search results | "No results for *[query]*. Try different keywords, or [open a GitHub issue](https://github.com/...) if you think something is missing." |

---

## Logging Strategy

**What to log:**
- Search index fetch failures (`console.warn` with the error, in the browser)
- React Error Boundary catches (`console.error` with component stack — not surfaced to users)

**What NOT to log:**
- Normal page navigation
- Theme preference changes
- Search queries (respect user privacy)
- Any user-identifiable information

**Structured logging:** Not applicable — this is a client-side-only application with no server. There is no log aggregation service. Errors that matter will surface through Vercel's built-in analytics or user-filed GitHub issues.

---

## Content Validation (Build-Time)

Add a `scripts/validate-content.ts` script that runs before `next build`:

```typescript
// Expected validation checks:
// 1. All MDX files have required frontmatter fields (title, description, section, order, updated)
// 2. All `section` values in frontmatter match a key in nav.config.ts
// 3. No two pages have the same slug within a section
// 4. `updated` field is a valid ISO date string
```

This is the most important error prevention step for a content site — bad frontmatter causes subtle rendering bugs that are hard to debug after deploy.

---

## Error Boundary Placement

```
app/
├── layout.tsx           ← Top-level error boundary (catches everything)
├── docs/
│   └── layout.tsx       ← Docs section boundary (catches MDX render errors)
└── components/
    └── SearchModal.tsx  ← Isolated boundary (search fails gracefully)
```

The top-level boundary should render the custom 500 page. The docs boundary should render a "This page failed to load" message with a link to file a GitHub issue.
