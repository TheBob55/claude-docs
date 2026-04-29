# Accessibility Audit — claude-docs

Target: **WCAG 2.1 AA compliance** across all pages.

<!-- SPECULATIVE: No UI exists yet. This document is a pre-implementation checklist and standards reference. Conduct a real audit once the scaffold is built and update pass/fail/untested for each criterion. -->

---

## Current Status

**Site status:** Not built. All criteria are **Untested**.

Conduct the first real audit when the Phase 1 scaffold is complete (after Step 2 in [IMPLEMENTATION-PLAN.md](../engineering/IMPLEMENTATION-PLAN.md)).

---

## WCAG 2.1 AA Checklist

Legend: ✅ Pass | ❌ Fail | 🟡 Partial | ⬜ Untested

### Perceivable

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 1.1.1 Non-text Content | A | ⬜ | All images need `alt` attributes; decorative images need `alt=""` |
| 1.2.x Audio/Video | A/AA | ➖ | No audio/video content planned |
| 1.3.1 Info and Relationships | A | ⬜ | Semantic HTML required: `<nav>`, `<main>`, `<article>`, `<aside>` for sidebar |
| 1.3.2 Meaningful Sequence | A | ⬜ | DOM order must match visual order in sidebar and content |
| 1.3.3 Sensory Characteristics | A | ⬜ | Don't use "click the blue button" — name elements explicitly |
| 1.3.4 Orientation | AA | ⬜ | Site must work in both portrait and landscape |
| 1.3.5 Identify Input Purpose | AA | ➖ | No form inputs except search (autocomplete `search`) |
| 1.4.1 Use of Color | A | ⬜ | Active nav state must not rely on color alone — also use font weight or indicator |
| 1.4.2 Audio Control | A | ➖ | No audio |
| 1.4.3 Contrast (Minimum) | AA | ⬜ | Body text on white: `#111827` → contrast ratio ~18:1 ✅ planned; check amber accent on white |
| 1.4.4 Resize Text | AA | ⬜ | Use `rem`/`em` not `px` for font sizes so browser zoom works correctly |
| 1.4.5 Images of Text | AA | ⬜ | No images of text planned; code blocks must be real text |
| 1.4.10 Reflow | AA | ⬜ | Content must not require horizontal scrolling at 320px width (exception: code blocks) |
| 1.4.11 Non-text Contrast | AA | ⬜ | Focus ring, icons must have 3:1 contrast against adjacent background |
| 1.4.12 Text Spacing | AA | ⬜ | Site must not break when user overrides line-height, letter-spacing, word-spacing |
| 1.4.13 Content on Hover | AA | ⬜ | Tooltips (if any) must be dismissible and persistent |

### Operable

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 2.1.1 Keyboard | A | ⬜ | All interactive elements reachable by Tab; all activated by Enter/Space |
| 2.1.2 No Keyboard Trap | A | ⬜ | Search modal must trap focus while open AND release on Escape |
| 2.1.4 Character Key Shortcuts | A | ⬜ | `Cmd+K` shortcut must be overrideable or turn-offable (if it conflicts) |
| 2.2.x Timing | A/AA | ➖ | No time-limited interactions |
| 2.3.x Seizures | A/AAA | ➖ | No flashing content |
| 2.4.1 Bypass Blocks | A | ⬜ | Skip navigation link: "Skip to main content" must be first focusable element |
| 2.4.2 Page Titled | A | ⬜ | Every page must have a unique, descriptive `<title>` |
| 2.4.3 Focus Order | A | ⬜ | Tab order: navbar → skip nav → sidebar → content → ToC |
| 2.4.4 Link Purpose | A | ⬜ | "Read more" links are prohibited — all links must describe their destination |
| 2.4.5 Multiple Ways | AA | ⬜ | Navigation: sidebar + search + breadcrumb = multiple ways to find content |
| 2.4.6 Headings and Labels | AA | ⬜ | Headings must describe the section; don't skip levels (h1 → h2 → h3 only) |
| 2.4.7 Focus Visible | AA | ⬜ | Focus ring must be visible on all interactive elements — never `outline: none` |
| 2.5.3 Label in Name | A | ⬜ | Button visible text must match or contain its accessible name |

### Understandable

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 3.1.1 Language of Page | A | ⬜ | `<html lang="en">` required |
| 3.1.2 Language of Parts | AA | ➖ | No multilingual content |
| 3.2.1 On Focus | A | ⬜ | Focusing an element must not trigger navigation or major state change |
| 3.2.2 On Input | A | ⬜ | Search results update on input (acceptable — it's expected behavior for search) |
| 3.2.3 Consistent Navigation | AA | ⬜ | Sidebar and navbar must appear in the same location on every page |
| 3.2.4 Consistent Identification | AA | ⬜ | Theme toggle must have the same label and icon across all pages |
| 3.3.x Input Assistance | A/AA | ⬜ | Search "no results" state must be announced to screen readers via `aria-live` |

### Robust

| Criterion | Level | Status | Notes |
|-----------|-------|--------|-------|
| 4.1.1 Parsing | A | ⬜ | Valid HTML: no duplicate IDs, properly nested elements |
| 4.1.2 Name, Role, Value | A | ⬜ | All interactive components need ARIA roles/labels (modal, nav, button) |
| 4.1.3 Status Messages | AA | ⬜ | Search "loading" and "no results" states need `role="status"` or `aria-live` |

---

## Known High-Risk Components

These components are most likely to have accessibility issues and should be audited first:

### SearchModal
- Must trap focus when open (`focus-trap-react` or manual)
- Must announce results count to screen readers: `aria-live="polite"` on the results list
- Must close on `Escape` and return focus to the trigger element
- Role: `dialog` with `aria-modal="true"` and `aria-label="Search documentation"`

### Sidebar
- Must use `<nav>` with `aria-label="Documentation navigation"`
- Expand/collapse buttons need `aria-expanded` and `aria-controls`
- Active page link needs `aria-current="page"`

### Code Blocks
- Must be actual `<code>` / `<pre>` elements (not `<div>`)
- Syntax highlighting colors must meet 3:1 contrast ratio (check `shiki` theme)
- Long code blocks need `tabindex="0"` for keyboard scroll access

### ThemeToggle
- Must have a visible accessible name (not just an icon): `aria-label="Switch to dark mode"` / `aria-label="Switch to light mode"` (updates dynamically)

---

## Recommended Tools for Auditing

```bash
# Automated accessibility scan (Playwright)
pnpm test:e2e --grep "accessibility"
# Uses @axe-core/playwright to catch common violations

# Manual: axe DevTools browser extension
# Manual: VoiceOver on macOS (System Settings → Accessibility → VoiceOver)
# Manual: NVDA on Windows (free)
```

---

## Color Contrast Quick Reference

| Text | Background | Ratio | AA Pass? |
|------|-----------|-------|---------|
| `#111827` (body) | `#FFFFFF` | 18.1:1 | ✅ |
| `#6B7280` (muted) | `#FFFFFF` | 4.6:1 | ✅ (AA, not AAA) |
| `#D97706` (amber link) | `#FFFFFF` | 3.0:1 | ❌ Fails AA for normal text — use `#B45309` instead |
| `#F59E0B` (amber link dark) | `#0F1117` | 9.5:1 | ✅ |
| `#F1F5F9` (body dark) | `#0F1117` | 16.5:1 | ✅ |
| `#94A3B8` (muted dark) | `#0F1117` | 5.8:1 | ✅ |

**Action item:** The amber accent color `#D97706` does not meet AA contrast on white at normal text size. Use `#B45309` for all link text in light mode.
