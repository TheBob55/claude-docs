# Wireframe Descriptions — claude-docs

Structural wireframes for each major screen. These describe layout and behavior, not visual polish. Reference actual routes from [FEATURES.md](../product/FEATURES.md).

<!-- SPECULATIVE: No UI exists yet. These wireframes describe the intended layout for the planned Next.js site. -->

---

## Screen 1 — Homepage (`/`)

**Purpose:** Entry point. Orients new users and gets returning users to their destination fast.

```
┌─────────────────────────────────────────────────────┐
│  NAVBAR                                             │
│  [Logo: claude-docs]           [Search] [Theme]    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  HERO                                               │
│  ┌───────────────────────────────────────────────┐  │
│  │  H1: The Claude Code Reference                │  │
│  │  Subtitle: Everything you need to master      │  │
│  │  Claude Code — hooks, settings, MCP, SDK.     │  │
│  │                                               │  │
│  │  [Get Started →]     [Search docs... Cmd+K]   │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  QUICK NAVIGATION (4-column card grid)              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐  │
│  │ Getting  │ │Reference │ │  Guides  │ │ Agent  │  │
│  │ Started  │ │          │ │          │ │  SDK   │  │
│  │ → Install│ │→ Settings│ │→ MCP     │ │→ Tools │  │
│  │ → Concepts│ │→ Hooks   │ │→ Memory  │ │→ Types │  │
│  └──────────┘ └──────────┘ └──────────┘ └────────┘  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**Key elements:**
- Navbar: sticky, 64px tall, logo left, search + theme toggle right
- Hero: centered, max-width 720px, no background image — clean text
- Quick nav cards: 4 columns desktop → 2 columns tablet → 1 column mobile
- Each card lists 2-3 direct page links beneath the section title

**Interactive behaviors:**
- Search button opens `SearchModal` (same as `Cmd+K`)
- "Get Started" CTA navigates to `/docs/getting-started/installation`
- Theme toggle switches dark/light immediately

---

## Screen 2 — Documentation Page (`/docs/[section]/[page]`)

**Purpose:** The main reading experience for all reference and guide content.

```
┌─────────────────────────────────────────────────────────────┐
│  NAVBAR (sticky)                                            │
│  [Logo]   [Getting Started] [Reference] [Guides] [SDK]      │
│                                             [Search][Theme] │
├──────────┬──────────────────────────────────┬───────────────┤
│          │                                  │               │
│ SIDEBAR  │  CONTENT                         │  TABLE OF     │
│ (240px)  │  (max-width 720px, centered)     │  CONTENTS     │
│          │                                  │  (200px)      │
│ ▼ Getting│  BREADCRUMB                      │               │
│   Started│  Docs > Reference > Hooks        │  On this page │
│   Install│                                  │  ─────────    │
│   First  │  H1: Hooks Reference             │  • Overview   │
│   Run    │                                  │  • Events     │
│   Concepts│  Last updated: Apr 28, 2026     │  • Payloads   │
│          │  ─────────────────────────────   │  • Examples   │
│ ▶ Refer- │                                  │               │
│   ence   │  [body text content]             │               │
│ • Settings│                                 │               │
│ ●Hooks ← │  ```typescript                   │               │
│ • Commands│  // code example                │               │
│ • Keys   │  ```                             │               │
│          │                                  │               │
│ ▶ Guides │  <Callout type="tip">            │               │
│ ▶ SDK    │    Tip text here                 │               │
│          │  </Callout>                      │               │
│          │                                  │               │
│          │  PAGE NAV                        │               │
│          │  ← Settings    Slash Commands →  │               │
│          │                                  │               │
├──────────┴──────────────────────────────────┴───────────────┤
│  FOOTER: © claude-docs · MIT · GitHub · Edit this page      │
└─────────────────────────────────────────────────────────────┘
```

**Key elements:**
- Sidebar: 240px wide, sticky, scrollable independently if content is long
- Active page highlighted in sidebar with amber accent
- Breadcrumb: always visible, 3 levels max (Docs > Section > Page)
- Table of contents (right rail): only on desktop (≥1280px); auto-generated from h2/h3
- Page nav (bottom): Previous/Next within the same section
- "Edit this page on GitHub" in footer — links to the MDX source file

**Interactive behaviors:**
- Sidebar sections collapse/expand (chevron icon)
- ToC links scroll smoothly to heading; active heading highlighted as user scrolls
- Page nav arrows navigate between pages in section order (from `nav.config.ts`)
- On mobile (< 768px): sidebar hidden, replaced by hamburger menu in navbar; ToC hidden

---

## Screen 3 — Search Modal (Global Overlay)

**Purpose:** Fast, keyboard-driven search across all documentation.

```
┌──────────────────────────────────────────────────────────────┐
│ [BACKDROP — semi-transparent overlay, click to close]        │
│                                                              │
│           ┌──────────────────────────────────────┐          │
│           │ 🔍 [Search documentation...         ] │          │
│           ├──────────────────────────────────────┤          │
│           │                                      │          │
│           │  Getting Started                     │          │
│           │  ▶ Installation                      │          │
│           │    Install Claude Code on macOS...   │          │
│           │                                      │          │
│           │  Reference ← (highlighted)           │          │
│           │  ▶ Hooks Reference                   │          │
│           │    PostToolUse, PreToolUse, Stop...  │          │
│           │                                      │          │
│           │  Reference                           │          │
│           │    Settings Reference                │          │
│           │    Complete settings.json schema...  │          │
│           │                                      │          │
│           │  ─────────────────────────────────   │          │
│           │  ↑↓ navigate  ↵ open  Esc close      │          │
│           └──────────────────────────────────────┘          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**Key elements:**
- Input: autofocused on open, placeholder "Search documentation..."
- Results: page title (bold), section label (muted), content snippet (one line)
- Keyboard hint bar at bottom (always visible)
- Max height: 480px; overflow-y: scroll within results list

**Interactive behaviors:**
- Opens on `Cmd+K` (Mac) / `Ctrl+K` (Win/Linux) or clicking the search button
- Typing filters results in real-time (debounced 150ms)
- `ArrowUp`/`ArrowDown` move selection
- `Enter` navigates to selected result and closes modal
- `Escape` or backdrop click closes modal, returns focus

---

## Screen 4 — 404 Not Found (`/not-found`)

**Purpose:** Graceful error recovery — don't strand the user.

```
┌─────────────────────────────────────────────────────┐
│  NAVBAR (same as always)                            │
├─────────────────────────────────────────────────────┤
│                                                     │
│              404 — Page Not Found                   │
│                                                     │
│  This page doesn't exist. It may have moved or     │
│  been renamed.                                      │
│                                                     │
│  Try one of these:                                  │
│  • [Search the docs]                                │
│  • [Browse all documentation]                       │
│  • [Getting Started guide]                          │
│  • [File an issue on GitHub]                        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**Interactive behaviors:**
- "Search the docs" opens `SearchModal`
- All links are standard navigation

---

## Mobile Layout Notes (applies to all screens)

At viewport width < 768px:
- Navbar: Logo + hamburger icon only (search icon remains)
- Sidebar: Hidden; accessed via hamburger menu which opens a full-height drawer from left
- Table of contents: Hidden entirely
- Content: Full width with 16px horizontal padding
- Code blocks: Horizontally scrollable with `-webkit-overflow-scrolling: touch`
- Homepage quick-nav cards: 1 column stacked
