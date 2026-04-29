# Component Catalog — claude-docs

Every reusable UI component in the planned site. No source code exists yet — this catalog defines the target component set.

<!-- SPECULATIVE: No components exist yet. Update this file as components are built. Add the actual file path once created. -->

| Component Name | Location (planned) | Props / Inputs | Used In | Notes |
|---|---|---|---|---|
| `NavBar` | `components/NavBar.tsx` | `currentSection?: string` | Root layout | Sticky top nav; contains logo, section links, search button, theme toggle |
| `Sidebar` | `components/Sidebar.tsx` | `navItems: NavSection[]`, `currentPath: string` | Doc layout | Collapsible section tree; highlights active page; hidden on mobile |
| `MobileMenu` | `components/MobileMenu.tsx` | `navItems: NavSection[]`, `isOpen: boolean`, `onClose: () => void` | NavBar (mobile) | Full-height drawer overlay; triggered by hamburger button |
| `DocLayout` | `components/DocLayout.tsx` | `children: ReactNode`, `frontmatter: PageFrontmatter` | All `/docs/` pages | Composes Sidebar + content area + TableOfContents |
| `TableOfContents` | `components/TableOfContents.tsx` | `headings: Heading[]` | DocLayout (desktop only) | Right-rail h2/h3 outline; highlights active section on scroll |
| `BreadcrumbNav` | `components/BreadcrumbNav.tsx` | `crumbs: { label: string; href: string }[]` | DocLayout | Shows "Docs > Reference > Hooks" above page title |
| `PageNav` | `components/PageNav.tsx` | `prev?: NavPage`, `next?: NavPage` | DocLayout (bottom) | Previous / Next page arrows; derived from nav order |
| `SearchModal` | `components/SearchModal.tsx` | `isOpen: boolean`, `onClose: () => void` | NavBar, global | Full-screen search overlay; Fuse.js query; keyboard navigation |
| `SearchButton` | `components/SearchButton.tsx` | `onClick: () => void` | NavBar | Triggers SearchModal; shows `Cmd+K` hint |
| `ThemeToggle` | `components/ThemeToggle.tsx` | — | NavBar | Cycles dark/light; uses `next-themes`; updates `aria-label` dynamically |
| `Callout` | `components/Callout.tsx` | `type: 'note' \| 'warning' \| 'tip'`, `children: ReactNode` | MDX content | Colored aside box; registered in `mdx-components.tsx` |
| `CodeBlock` | `components/CodeBlock.tsx` | `language: string`, `filename?: string`, `children: string` | MDX content | Syntax-highlighted code; optional filename bar; shiki-rendered |
| `InlineCode` | `components/InlineCode.tsx` | `children: string` | MDX content | Styled `<code>` for inline usage |
| `PageHeader` | `components/PageHeader.tsx` | `title: string`, `description: string`, `updated: string` | DocLayout | Renders h1, description, and "last updated" line |
| `EditPageLink` | `components/EditPageLink.tsx` | `filePath: string` | DocLayout footer | "Edit this page on GitHub" link; constructs GitHub edit URL from file path |
| `SkipNav` | `components/SkipNav.tsx` | — | Root layout | Visually hidden skip-to-content link; first focusable element on every page |
| `Logo` | `components/Logo.tsx` | `size?: 'sm' \| 'md'` | NavBar, homepage | claude-docs wordmark |
| `HomepageHero` | `components/HomepageHero.tsx` | — | Homepage only | Hero section with title, subtitle, CTA buttons |
| `QuickNavCard` | `components/QuickNavCard.tsx` | `title: string`, `links: { label: string; href: string }[]` | Homepage | Card in the 4-column quick-navigation grid |

---

## Duplicate / Near-Duplicate Flags

None at this stage — the component set is designed from scratch with no duplication.

---

## MDX Component Registration

All components used inside `.mdx` files must be registered in `mdx-components.tsx`:

```typescript
// mdx-components.tsx (at repo root)
import { Callout } from '@/components/Callout';
import { CodeBlock } from '@/components/CodeBlock';

export function useMDXComponents(components) {
  return {
    ...components,
    Callout,
    pre: CodeBlock,  // Replace default <pre> with our CodeBlock
  };
}
```

---

## How to Update This Catalog

When a new component is built:
1. Add a row to this table
2. Fill in the actual file path (replace "planned" with real path)
3. Note what pages it's used in

When a component is removed:
1. Delete its row
2. Confirm nothing still imports it (run `grep -r "ComponentName" src/`)
