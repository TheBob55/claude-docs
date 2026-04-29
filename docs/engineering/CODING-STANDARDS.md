# Coding Standards — claude-docs

<!-- SPECULATIVE: No source code exists. These conventions are prescribed based on the planned Next.js/TypeScript/Tailwind stack. Update this document once the scaffold is in place to reflect what the codebase actually does. -->

---

## File and Folder Naming

| Artifact | Convention | Example |
|----------|-----------|---------|
| Next.js app route directories | `kebab-case` | `app/docs/getting-started/` |
| React component files | `PascalCase.tsx` | `components/CodeBlock.tsx` |
| Utility / helper files | `camelCase.ts` | `lib/buildSearchIndex.ts` |
| MDX content files | `kebab-case.mdx` | `content/reference/hooks.mdx` |
| Config files | `kebab-case.config.ts` | `tailwind.config.ts` |
| Test files | Co-located, `.test.ts(x)` suffix | `components/CodeBlock.test.tsx` |
| Type definition files | `camelCase.types.ts` | `lib/content.types.ts` |

**Rule:** Never mix conventions in the same directory. If you open a folder and see both `my-component.tsx` and `MyOtherComponent.tsx`, fix both to `PascalCase.tsx`.

---

## Component Patterns

- **Functional components only.** No class components.
- **Named exports only** for components. No default exports from component files — it makes refactoring harder and breaks fast refresh in some cases.

```typescript
// Good
export function CodeBlock({ code, language }: CodeBlockProps) { ... }

// Bad
export default function CodeBlock(...) { ... }
```

- **Props interface at the top of the file**, named `{ComponentName}Props`:

```typescript
interface CodeBlockProps {
  code: string;
  language: string;
  filename?: string;
}
```

- **Composition over prop explosion.** If a component needs more than ~6 props to configure its children, extract a sub-component or use the `children` pattern.

---

## TypeScript

- **Strict mode on.** `"strict": true` in `tsconfig.json`. No exceptions.
- **`type` over `interface`** for object shapes that won't be extended. Use `interface` only when you intend to `extend` or `implement`.
- **No `any`.** If you're reaching for `any`, use `unknown` and narrow it. If you're still stuck, leave a `// TODO: type this properly` comment.
- **Enum pattern:** prefer `const` objects over TypeScript `enum`:

```typescript
// Good
const Section = {
  GettingStarted: 'getting-started',
  Reference: 'reference',
} as const;
type Section = (typeof Section)[keyof typeof Section];

// Avoid
enum Section { GettingStarted = 'getting-started' }
```

---

## Naming Conventions

| Thing | Convention | Example |
|-------|-----------|---------|
| React components | `PascalCase` | `SearchModal`, `NavSidebar` |
| Functions | `camelCase`, verb-first | `buildSearchIndex()`, `getPageBySlug()` |
| Constants | `SCREAMING_SNAKE_CASE` | `MAX_SEARCH_RESULTS` |
| CSS class names | Tailwind utilities only; no custom class names unless unavoidable | — |
| MDX frontmatter keys | `camelCase` | `updatedAt`, `sectionSlug` |
| URL slugs | `kebab-case` | `/docs/agent-sdk/tool-reference` |

---

## Import Ordering

Use `eslint-plugin-import` (included in `eslint-config-next`) to enforce:

1. Node built-ins (`fs`, `path`)
2. External packages (`react`, `next/...`, `@next/mdx`)
3. Internal absolute imports (`@/components/...`, `@/lib/...`)
4. Relative imports (`./CodeBlock`, `../utils`)
5. Type imports last (`import type { ... }`)

Blank line between each group. Prettier handles formatting; ESLint handles order.

---

## MDX Content Conventions

- **One `#` heading per page** — the `title` from frontmatter renders as the `<h1>`; don't repeat it in the MDX body.
- **Use callout components** for warnings, tips, and notes — never raw blockquotes:
  ```mdx
  <Callout type="warning">This behavior changed in v1.2.</Callout>
  ```
- **Code blocks always have a language tag.** Never use a bare ` ``` ` fence.
- **Link to other docs pages with relative paths** from the content root:
  ```md
  See the [hooks reference](../reference/hooks) for payload shapes.
  ```
- **Frontmatter `updated` field must be updated** whenever content changes substantively. CI will warn if `updated` is more than 90 days behind `git log` date for that file.

---

## Error Handling

See [ERROR-HANDLING.md](./ERROR-HANDLING.md) for the full strategy. Summary:
- Build-time errors (bad frontmatter, broken internal links) are fatal — CI fails
- Runtime errors in React components use error boundaries; never let unhandled errors reach the user
- No `console.log` in committed code; use `console.warn` / `console.error` only for genuinely exceptional states

---

## State Management

This site has minimal state:
- **Theme preference:** `next-themes` (wraps `localStorage`)
- **Search modal open/closed:** local `useState` in the nav component
- **No global state manager** (Redux, Zustand, etc.) — don't add one unless a clear need emerges

---

## Testing Conventions

- **Test file lives next to the source file** (`CodeBlock.tsx` → `CodeBlock.test.tsx`)
- **Test names:** `describe('ComponentName')` + `it('does X when Y')`
- **Don't test implementation details.** Test what the user sees and does.
- **E2E tests** are in `tests/e2e/` and use Playwright; see [../qa/TEST-PLAN.md](../qa/TEST-PLAN.md)
- Snapshot tests are prohibited — they create noise and don't catch real bugs

---

## Comment Philosophy

Comment **why**, never **what**. The code already shows what. Comments explain:
- Non-obvious constraints ("must come before X because of Y hydration order")
- Intentional workarounds for known bugs in dependencies
- Business/domain logic that isn't obvious from the code

```typescript
// Good: explains why
// shiki must be initialized once at module level — re-creating it per-request
// adds ~200ms per page and causes memory churn in serverless functions
const highlighter = await getHighlighter({ theme: 'github-dark' });

// Bad: describes what (redundant)
// Initialize the highlighter
const highlighter = await getHighlighter({ theme: 'github-dark' });
```

Avoid `// TODO` comments in committed code unless they have a linked issue. Use `// TODO(#123): ...` format.
