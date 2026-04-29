# End-to-End Test Scenarios — claude-docs

Human-readable scenarios for Playwright E2E tests. Each scenario maps to a test file in `tests/e2e/`.

---

## Scenario 1 — Homepage Loads and Is Navigable

**Preconditions:** Site is deployed (or dev server running)  
**Steps:**
1. Navigate to `/`
2. Observe the page title
3. Click the "Get Started" CTA button

**Expected Result:**
- Page loads with title containing "claude-docs"
- CTA button is visible and labeled clearly
- Clicking CTA navigates to `/docs/getting-started/installation`
- No JavaScript console errors

---

## Scenario 2 — Getting Started Navigation

**Preconditions:** Homepage loads  
**Steps:**
1. Navigate to `/docs/getting-started/installation`
2. Observe the sidebar
3. Click "First Run" in the sidebar
4. Click "Key Concepts" in the sidebar

**Expected Result:**
- Sidebar shows the Getting Started section expanded
- Active page (Installation) is highlighted in the sidebar
- Clicking "First Run" navigates to `/docs/getting-started/first-run` and updates active highlight
- All three Getting Started pages load without errors

---

## Scenario 3 — Reference Section Navigation

**Preconditions:** Site loads  
**Steps:**
1. Navigate to `/docs/reference/hooks`
2. Observe the page has a visible heading structure
3. Click an anchor link on the page (e.g., a `#payload-shapes` heading link)
4. Use the browser back button

**Expected Result:**
- Hooks reference page loads with all hook events documented
- Anchor link scrolls to the correct section and updates the URL hash
- Back button returns to the previous scroll position (or top of page)

---

## Scenario 4 — Search — Basic Query

**Preconditions:** Site loads, search index is built  
**Steps:**
1. Navigate to `/`
2. Press `Cmd+K` (macOS) or `Ctrl+K` (Windows/Linux)
3. Type "hooks"
4. Observe the results
5. Press `Enter` on the first result

**Expected Result:**
- Search modal opens
- Typing "hooks" shows at least one result including the Hooks Reference page
- Results show page title, section, and a text snippet
- Pressing `Enter` navigates to the selected result
- Modal closes after navigation

---

## Scenario 5 — Search — Keyboard Navigation

**Preconditions:** Search modal is open with results visible  
**Steps:**
1. Open search with `Cmd+K`
2. Type "settings"
3. Press `ArrowDown` twice
4. Press `ArrowUp` once
5. Press `Enter`

**Expected Result:**
- Arrow keys move the selection highlight through results
- Selection wraps correctly (last item → first item on ArrowDown)
- `Enter` navigates to the highlighted result

---

## Scenario 6 — Search — No Results State

**Preconditions:** Search modal is open  
**Steps:**
1. Open search with `Cmd+K`
2. Type "xyzabcqwerty123notaword"
3. Observe the results area

**Expected Result:**
- "No results" message is displayed
- Message includes a suggestion (e.g., try different keywords, link to GitHub issues)
- No JavaScript errors

---

## Scenario 7 — Search — Close Behaviors

**Preconditions:** Search modal is open  
**Steps:**
1. Open search with `Cmd+K`
2. Press `Escape`
3. Open search again
4. Click outside the modal

**Expected Result:**
- `Escape` closes the modal
- Focus returns to the element that opened the modal
- Clicking outside the modal also closes it

---

## Scenario 8 — Dark Mode Toggle

**Preconditions:** Site loads in light mode (or system default)  
**Steps:**
1. Observe the current theme
2. Click the theme toggle button in the nav
3. Navigate to a different page
4. Reload the page

**Expected Result:**
- Theme switches to dark mode immediately
- All text remains readable (no white-on-white or black-on-black)
- Code blocks are visible in dark mode
- Navigating to another page preserves dark mode
- Reloading the page preserves dark mode (localStorage)

---

## Scenario 9 — 404 Page

**Preconditions:** Site loads  
**Steps:**
1. Navigate to `/docs/this-page-does-not-exist`
2. Observe the page content
3. Click the homepage link on the 404 page

**Expected Result:**
- Custom 404 page is shown (not the default Next.js 404)
- Page includes a helpful message and a link back to the homepage
- Clicking the homepage link navigates to `/`

---

## Scenario 10 — Sidebar Mobile Behavior

**Preconditions:** Browser viewport set to 375px width (mobile)  
**Steps:**
1. Navigate to `/docs/reference/settings`
2. Observe the layout
3. Tap the hamburger menu button
4. Tap a nav item in the mobile menu
5. Observe the menu after navigation

**Expected Result:**
- Sidebar is hidden by default on mobile
- Hamburger button is visible and tappable
- Mobile menu opens on tap and shows the full navigation tree
- Tapping a nav item navigates and closes the menu

---

## Scenario 11 — Internal Links in Content

**Preconditions:** Hooks reference page loaded  
**Steps:**
1. Navigate to `/docs/reference/hooks`
2. Click an inline cross-reference link (e.g., a link to Settings reference)
3. Use the browser back button

**Expected Result:**
- Cross-reference link navigates to the correct page
- Back button returns to the hooks reference page at the correct scroll position

---

## Scenario 12 — Page Metadata and SEO

**Preconditions:** Site loads  
**Steps:**
1. Navigate to `/docs/reference/hooks`
2. Inspect the `<title>` tag and `<meta name="description">` tag

**Expected Result:**
- `<title>` is "Hooks Reference — claude-docs" (or similar)
- `<meta description>` matches the page's frontmatter `description` field
- Title is not the generic "claude-docs" for every page

---

## Scenario 13 — Accessibility — Keyboard Navigation Through Sidebar

**Preconditions:** Focus is on the Skip Navigation link  
**Steps:**
1. Tab through the sidebar navigation
2. Press `Enter` on a nav item
3. Tab into the main content area

**Expected Result:**
- All sidebar items are reachable by `Tab`
- Active item has visible focus ring
- `Enter` activates a link
- Focus moves to main content after activation (or Skip Nav link allows bypassing sidebar)

---

## Scenario 14 — Code Block Rendering

**Preconditions:** A reference page with code examples is loaded  
**Steps:**
1. Navigate to `/docs/reference/hooks`
2. Observe a code block with a bash or TypeScript example
3. Verify the code block has syntax highlighting

**Expected Result:**
- Code is rendered in a monospace font
- Syntax is highlighted with distinct colors
- Code block is horizontally scrollable if content is wider than the viewport
- Code block has a visible filename label if the `filename` prop was set

---

## Scenario 16 — Guides Section Navigation

**Preconditions:** Site loads  
**Steps:**
1. Navigate to `/docs/guides/mcp-servers`
2. Observe sidebar shows Guides section expanded
3. Click another guide (e.g., "Memory System") in sidebar

**Expected Result:**
- Guides section page loads with correct content
- Sidebar highlights active page correctly
- Navigation between guide pages works

---

## Scenario 17 — Agent SDK Section

**Preconditions:** Site loads  
**Steps:**
1. Navigate to `/docs/agent-sdk/tools`
2. Observe the page renders tool documentation
3. Click an anchor link to a specific tool section

**Expected Result:**
- Agent SDK tools page loads
- Anchor links within the page work (scroll + URL hash updates)
- No broken cross-references to other SDK pages

---

## Scenario 18 — Changelog Page

**Preconditions:** Site loads  
**Steps:**
1. Navigate to `/changelog`
2. Observe the page content

**Expected Result:**
- Changelog page loads with correct title and content
- Page is listed in sidebar or nav

---

## Scenario 19 — Contributing Page

**Preconditions:** Site loads  
**Steps:**
1. Navigate to `/contributing`
2. Observe all code blocks and links render correctly

**Expected Result:**
- Contributing page loads
- All internal links (to architecture docs, etc.) resolve correctly
- Code blocks (bash commands) render with syntax highlighting

---

## Scenario 20 — Search Index Asset

**Preconditions:** Site is built (`pnpm build` complete)  
**Steps:**
1. Make a GET request to `/search-index.json`

**Expected Result:**
- Response is HTTP 200
- Response body is valid JSON
- JSON array contains at least one entry with `id`, `title`, `url`, and `content` fields

---

## Scenario 15 — Link Checker (CI Scenario)

**Preconditions:** `pnpm build` has completed; built output is in `.next/`  
**Steps:**
1. Run `pnpm lint:links` (runs linkinator against the build output)

**Expected Result:**
- Zero broken internal links reported
- Zero 404 responses for any linked URL
- CI step passes
