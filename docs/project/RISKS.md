# Risk Register — claude-docs

| # | Risk | Likelihood | Impact | Mitigation | Owner |
|---|------|-----------|--------|-----------|-------|
| R1 | Claude Code's feature set changes significantly between doc writing and launch, making content stale before it ships | High | High | Write reference docs last; write conceptual guides first. Check Claude Code release notes weekly during content phase. | Rob T |
| R2 | `@next/mdx` App Router support is immature — hits a blocking bug that requires significant workaround | Medium | High | Evaluate `contentlayer` or direct `gray-matter` + `next-mdx-remote` as fallbacks. Pin to a known-good version. Spike this in Week 1 before committing the architecture. | Rob T |
| R3 | Solo maintainer runs out of time / motivation before reaching full feature coverage | High | High | Ship incrementally — make each milestone a deployable, usable state. Prefer a complete Getting Started + 3 reference pages over an incomplete 20-page site. | Rob T |
| R4 | Algolia DocSearch application is rejected or takes too long | Low | Medium | Client-side Fuse.js is the Phase 1 fallback. Ship with Fuse.js — it's good enough for < 100 pages. | Rob T |
| R5 | Vercel free tier limits are hit by high traffic after a v1.0 announcement | Low | Low | Vercel free tier handles 100GB/month — a docs site announcement spike is unlikely to exceed this. If it does, Vercel Pro is $20/month. | Rob T |
| R6 | The intended domain name is taken or unavailable | Low | Low | Docs can ship on `{org}.vercel.app` while domain is sourced. Multiple domain options exist. | Rob T |
| R7 | A dependency has a CVE that blocks deployment | Low | Medium | `pnpm audit` runs in CI. Keep dependencies up to date. Documentation site has no user data or server — the blast radius of most CVEs is low. | Rob T |
| R8 | Content accuracy errors: documented behavior doesn't match actual Claude Code behavior | Medium | High | Test every example in the docs against the actual tool before publishing. Link to the Claude Code source or release notes for behaviors that may change. Add "verified with version X.Y" tags to examples. | Rob T |
| R9 | Community contributors submit PRs that introduce incorrect information | Low | Medium | Require maintainer review on all PRs (branch protection rule). Reviewers verify technical accuracy before merging. | Rob T |
| R10 | Accessibility issues discovered post-launch cause reputational harm | Medium | Medium | Run automated axe scan in CI from the start. Manual screen reader test before v1.0 launch. Address all issues before announcing. | Rob T |

---

## Risk Monitoring

Review this register at the start of each milestone. Update likelihood and impact as the project progresses.

Risks R3 (solo maintainer motivation) and R1 (Claude Code churn) are the highest-probability risks for this project and should be top of mind at every planning cycle.
