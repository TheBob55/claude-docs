# Test Strategy — claude-docs

---

## Testing Philosophy

claude-docs is a static documentation site. Most bugs are:
1. **Build-time content bugs** — bad frontmatter, broken internal links, missing pages
2. **UI bugs** — components that don't render correctly, inaccessible interactions
3. **Search bugs** — wrong results, broken keyboard navigation
4. **Navigation bugs** — sidebar state wrong, active page not highlighted, mobile menu broken

The test strategy prioritizes **build-time validation** (catches problems before they ship) and **E2E tests** (catches what users actually encounter). Unit tests cover complex logic only — not simple rendering.

**Coverage target:** Not aiming for a specific line-coverage percentage. Aiming for zero broken experiences for users on the critical paths: landing page, navigation, search, and content rendering.

---

## Test Types

### 1. Content Validation (Build-Time) — Most Important
**When:** Runs as part of `pnpm build` and in CI on every PR.  
**Tool:** Custom script `scripts/validate-content.ts`  
**What it checks:**
- All MDX frontmatter fields are present and correctly typed (Zod schema)
- All `section` values match a key in `nav.config.ts`
- No duplicate slugs within a section
- `updated` date is a valid ISO string

### 2. Link Checking (Build-Time)
**When:** Runs in CI after `pnpm build` produces the static output.  
**Tool:** `linkinator`  
**What it checks:**
- All internal links resolve to real pages
- All external links return 2xx (with a timeout — don't fail the build on flaky external sites)
- No `http://` links (all links must be `https://` or relative)

### 3. TypeScript Type Checking
**When:** CI on every PR, pre-commit hook locally.  
**Tool:** `tsc --noEmit`  
**What it checks:** All TypeScript errors across the entire codebase.

### 4. Unit Tests
**When:** CI on every PR.  
**Tool:** Vitest + React Testing Library  
**Target:** Complex logic with branches — NOT simple rendering.  
**In scope:**
- `buildSearchIndex()` — correct output shape, handles edge cases (empty content, special characters)
- `getNavItems()` — correct ordering, section grouping
- `parseHeadings()` — correctly extracts h2/h3 from MDX body

**Out of scope for unit tests:**
- Components that just render props (test with E2E instead)
- Snapshot tests (prohibited — see CODING-STANDARDS.md)

### 5. Component Tests
**When:** CI on every PR.  
**Tool:** Vitest + React Testing Library  
**Target:** Interactive components with user behavior.  
**In scope:**
- `SearchModal` — opens on `Cmd+K`, closes on `Escape`, navigates results with arrow keys, navigates on `Enter`
- `ThemeToggle` — switches theme class on `<html>`, persists to localStorage
- `Sidebar` — keyboard navigation, active state, expand/collapse

### 6. E2E Tests
**When:** CI on every PR (runs against `pnpm build` output, not dev server).  
**Tool:** Playwright  
**What it checks:** Full user journeys. See [E2E-SCENARIOS.md](./E2E-SCENARIOS.md) for the full scenario list.

### 7. Manual Testing
**When:** Before any significant release (v1.0, major nav restructures).  
**What:**
- Accessibility audit with screen reader (VoiceOver on macOS)
- Mobile layout on actual devices (not just browser DevTools)
- Cross-browser check (Chrome, Firefox, Safari) for visual regressions
- Print stylesheet check (documentation sites are often printed)

---

## Tools Summary

| Tool | Version | Purpose |
|------|---------|---------|
| Vitest | `^1.x` | Unit + component test runner |
| React Testing Library | `^14.x` | Component interaction testing |
| Playwright | `^1.x` | E2E browser testing |
| linkinator | `^5.x` | Link checking |
| Zod | `^3.x` | Frontmatter schema validation |
| `tsc` | via TypeScript | Type checking |

---

## Test Data Strategy

- **Unit tests:** Inline fixture data (small MDX strings, nav config objects) — no separate fixture files unless shared across 3+ tests
- **Component tests:** Minimal props, only what the component needs
- **E2E tests:** Use the actual built site — no mocking, no stubs. E2E tests run against real content.

---

## What Gets Tested Automatically vs. Manually

| Check | Automatic | Manual |
|-------|-----------|--------|
| Frontmatter schema | CI (always) | — |
| Internal broken links | CI (always) | — |
| TypeScript errors | CI (always) | — |
| Search functionality | CI (component + E2E) | Before major releases |
| Navigation keyboard access | CI (component tests) | Pre-release with actual screen reader |
| Mobile layout | — | Manual (before each phase launch) |
| Cross-browser rendering | — | Manual (before v1.0) |
| Accessibility (WCAG 2.1 AA) | Partial (Playwright axe) | Full manual audit |
| Print layout | — | Manual |
