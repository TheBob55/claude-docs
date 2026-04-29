# Test Coverage Matrix — claude-docs

Rows are features from [FEATURES.md](../product/FEATURES.md). Columns are test types.

**Legend:** ✅ Covered | 🟡 Partial | ❌ Missing | ➖ Not Applicable

<!-- SPECULATIVE: No tests exist yet (no code exists). This matrix represents the target coverage state once the site is built. Update each cell as tests are written. -->

| Feature | Unit | Component | E2E | Link Check | Content Validation | Manual |
|---------|------|-----------|-----|------------|-------------------|--------|
| Site scaffold & layout | ➖ | 🟡 (layout structure) | ✅ (renders, nav present) | ➖ | ➖ | ✅ (visual check) |
| Homepage / landing | ➖ | ➖ | ✅ (loads, CTA works) | ✅ | ➖ | ✅ (mobile) |
| Getting Started guide | ➖ | ➖ | ✅ (navigation, content loads) | ✅ | ✅ (frontmatter) | ✅ |
| Settings reference | ➖ | ➖ | ✅ (content loads, no broken links) | ✅ | ✅ | 🟡 |
| Slash commands reference | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| Hooks reference | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| Agent SDK reference | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| MCP servers guide | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| Skills documentation | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| Memory system guide | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| Keybindings reference | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| Worktrees guide | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| IDE integrations guide | ➖ | ➖ | ✅ | ✅ | ✅ | 🟡 |
| Search (Fuse.js) | ✅ (index build) | ✅ (modal interaction) | ✅ (Cmd+K, query, navigate) | ➖ | ➖ | ✅ (accessibility) |
| Dark / light mode toggle | ➖ | ✅ (class toggle, localStorage) | ✅ (persists across navigation) | ➖ | ➖ | ✅ (visual check both modes) |
| Versioned docs | ➖ | ➖ | ❌ (Phase 2 — not built yet) | ➖ | ➖ | ❌ |
| 404 / error page | ➖ | ➖ | ✅ (navigate to /nonexistent) | ➖ | ➖ | ✅ |
| Changelog page | ➖ | ➖ | 🟡 (loads, not content-validated) | ✅ | ✅ | 🟡 |
| Contributing guide | ➖ | ➖ | 🟡 (loads) | ✅ | ✅ | 🟡 |
| CI / deployment pipeline | ➖ | ➖ | ➖ | ➖ | ➖ | ✅ (verify deploy works) |
| PR preview deployments | ➖ | ➖ | ➖ | ➖ | ➖ | ✅ (verify preview URL live) |

---

## Coverage Gaps (Priority Order)

1. **Versioned docs** — not built (Phase 2); no tests possible yet
2. **Manual cross-browser testing** — scheduled for pre-v1.0 release
3. **Manual accessibility audit** — screen reader testing scheduled pre-v1.0
4. **Mobile layout** — manual testing for each phase launch

---

## How to Update This Matrix

When you write a test that covers a cell marked ❌ or 🟡:
1. Update the cell to ✅
2. Add a comment in the PR linking to the test file
3. If a feature is added to [FEATURES.md](../product/FEATURES.md), add a row here at the same time
