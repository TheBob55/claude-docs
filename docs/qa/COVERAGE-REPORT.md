# Coverage Report — claude-docs

---

## Current State (as of 2026-04-28)

**Test coverage: N/A — no source code or tests exist yet.**

This document tracks coverage status and will be updated as the codebase is built.

---

## How to Generate Coverage

Once the project is scaffolded and tests are written:

```bash
# Unit + component coverage (Vitest)
pnpm test --coverage

# Output location: coverage/index.html
# Coverage provider: v8 (built into Vitest)
```

The coverage report will be generated in `coverage/` and is `.gitignore`d. Do not commit coverage artifacts.

---

## Coverage Configuration (to add to `vitest.config.ts`)

```typescript
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      include: ['components/**', 'lib/**', 'scripts/**'],
      exclude: [
        'app/**',           // Next.js pages — tested via E2E
        '**/*.test.*',
        '**/*.config.*',
        'content/**',       // MDX content — tested via validation scripts
      ],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 70,
      },
    },
  },
});
```

---

## Critical Paths That Must Be Covered

These paths are highest-risk and must have test coverage before v1.0:

| Path | Type | Risk If Broken |
|------|------|----------------|
| `lib/buildSearchIndex.ts` | Unit | Search returns no results or crashes |
| `lib/getNavItems.ts` | Unit | Entire sidebar breaks or shows wrong order |
| `lib/getFrontmatter.ts` | Unit | Page metadata is wrong (SEO, titles) |
| `components/SearchModal.tsx` | Component | Search entirely unusable |
| `components/Sidebar.tsx` | Component | Navigation broken |
| `scripts/validate-content.ts` | Unit | Bad content ships without warning |
| E2E: Getting Started page | E2E | First user experience broken |
| E2E: Search | E2E | Core discoverability feature broken |
| E2E: 404 page | E2E | User gets an ugly error with no guidance |

---

## Snapshot

| Date | Line % | Branch % | Function % | Notes |
|------|--------|----------|------------|-------|
| 2026-04-28 | N/A | N/A | N/A | No source code yet |
| — | — | — | — | Update after scaffold |

*Update this table after each significant development phase.*
