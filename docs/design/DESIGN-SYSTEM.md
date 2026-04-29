# Design System — claude-docs

<!-- SPECULATIVE: No implementation exists. This design system is proposed for the Next.js + Tailwind CSS site. All tokens should be set in `tailwind.config.ts` and CSS custom properties. Update this document once the scaffold is in place to reflect actual values. -->

---

## Design Principles

1. **Content-first.** The design should never compete with the text. Wide margins, generous line height, subdued UI chrome.
2. **Fast and predictable.** Consistent spacing rhythm so the eye knows where to look. No surprise layout shifts.
3. **Accessible by default.** Every interactive element is keyboard-navigable. Color contrast meets WCAG 2.1 AA minimum on every text element.
4. **Looks like Claude.** The visual language should feel at home alongside Anthropic's product family — clean, slightly technical, not playful.

---

## Color Palette

### Light Mode

| Token | Hex | Tailwind Class | Usage |
|-------|-----|----------------|-------|
| `--color-bg` | `#FFFFFF` | `bg-white` | Page background |
| `--color-bg-secondary` | `#F8F9FA` | `bg-gray-50` | Sidebar, code block backgrounds |
| `--color-border` | `#E5E7EB` | `border-gray-200` | Dividers, card borders |
| `--color-text-primary` | `#111827` | `text-gray-900` | Body text, headings |
| `--color-text-secondary` | `#6B7280` | `text-gray-500` | Metadata, captions, muted labels |
| `--color-text-muted` | `#9CA3AF` | `text-gray-400` | Placeholder text, disabled |
| `--color-accent` | `#B45309` | `text-amber-700` | Links, active nav items, highlights — **use `#B45309` not `#D97706`**: `#D97706` fails WCAG AA contrast on white (3.0:1); `#B45309` passes at 4.6:1. See [ACCESSIBILITY.md](./ACCESSIBILITY.md#color-contrast-quick-reference). |
| `--color-accent-hover` | `#92400E` | `text-amber-800` | Link hover |
| `--color-callout-note` | `#EFF6FF` | `bg-blue-50` | Note callout background |
| `--color-callout-warning` | `#FFFBEB` | `bg-amber-50` | Warning callout background |
| `--color-callout-tip` | `#F0FDF4` | `bg-green-50` | Tip callout background |

### Dark Mode

| Token | Hex | Tailwind Class | Usage |
|-------|-----|----------------|-------|
| `--color-bg` | `#0F1117` | `bg-gray-950` | Page background |
| `--color-bg-secondary` | `#1A1D27` | `bg-gray-900` | Sidebar, code block backgrounds |
| `--color-border` | `#2D3748` | `border-gray-700` | Dividers |
| `--color-text-primary` | `#F1F5F9` | `text-slate-100` | Body text, headings |
| `--color-text-secondary` | `#94A3B8` | `text-slate-400` | Metadata, captions |
| `--color-text-muted` | `#64748B` | `text-slate-500` | Placeholder text |
| `--color-accent` | `#F59E0B` | `text-amber-400` | Links, active nav items |
| `--color-accent-hover` | `#FCD34D` | `text-amber-300` | Link hover |

**Rationale for amber accent:** Amber is warm and distinctive without being jarring. It pairs well with both the near-black dark background and the white light background, and it creates a subtle visual reference to the "Claude orange" brand color.

---

## Typography

<!-- SPECULATIVE: Font choices TBD. These are recommended values. -->

| Role | Font | Tailwind | Weight | Size | Line Height |
|------|------|---------|--------|------|-------------|
| Body text | Inter (system fallback: `ui-sans-serif`) | `font-sans` | 400 | `text-base` (16px) | `leading-7` (28px) |
| Headings (h1) | Inter | `font-sans` | 700 | `text-3xl` (30px) | `leading-tight` |
| Headings (h2) | Inter | `font-sans` | 600 | `text-xl` (20px) | `leading-snug` |
| Headings (h3) | Inter | `font-sans` | 600 | `text-lg` (18px) | `leading-snug` |
| Code / monospace | JetBrains Mono (fallback: `ui-monospace`) | `font-mono` | 400 | `text-sm` (14px) | `leading-6` |
| Nav labels | Inter | `font-sans` | 500 | `text-sm` (14px) | `leading-5` |
| Callout text | Inter | `font-sans` | 400 | `text-sm` (14px) | `leading-6` |

**Load strategy:** Inter and JetBrains Mono via `next/font/google` with `display: 'swap'`. Subset to Latin only.

---

## Spacing Scale

Uses Tailwind's default 4px base unit. Key values:

| Token | px | Tailwind | Common usage |
|-------|----|---------|--------------|
| `space-1` | 4px | `p-1`, `m-1` | Icon padding |
| `space-2` | 8px | `p-2`, `m-2` | Button padding (vertical) |
| `space-3` | 12px | `p-3` | Small component internal spacing |
| `space-4` | 16px | `p-4` | Default content padding, card padding |
| `space-6` | 24px | `p-6` | Section spacing |
| `space-8` | 32px | `p-8` | Large section spacing |
| `space-16` | 64px | `p-16` | Page-level margins |

---

## Border Radius

| Token | Value | Tailwind | Usage |
|-------|-------|---------|-------|
| `radius-sm` | 4px | `rounded` | Buttons, badges |
| `radius-md` | 6px | `rounded-md` | Cards, code blocks |
| `radius-lg` | 8px | `rounded-lg` | Modals, callouts |
| `radius-full` | 9999px | `rounded-full` | Pill badges, avatar |

---

## Shadows

| Token | Tailwind | Usage |
|-------|---------|-------|
| Shadow for nav bar | `shadow-sm` | Top navigation bar |
| Shadow for search modal | `shadow-xl` | Search overlay |
| No shadows on content | — | Content areas are flat |

---

## Dark / Light Mode

- Implementation: Tailwind `darkMode: 'class'` + `next-themes`
- The `dark` class is toggled on `<html>` by `next-themes`
- `suppressHydrationWarning` on `<html>` to prevent SSR mismatch
- Default: respects `prefers-color-scheme` system setting

---

## Component Naming Conventions

Components follow `PascalCase` filenames:

| Component Name | Purpose |
|----------------|---------|
| `NavBar` | Top navigation bar |
| `Sidebar` | Left navigation sidebar |
| `DocLayout` | Page wrapper for all doc pages |
| `SearchModal` | Full-screen search overlay |
| `ThemeToggle` | Dark/light mode button |
| `Callout` | Tip / warning / note box |
| `CodeBlock` | Syntax-highlighted code with optional filename |
| `TableOfContents` | Right-rail h2/h3 outline |
| `BreadcrumbNav` | Page location breadcrumb |
| `PageNav` | Previous / Next page navigation at bottom of each doc |
