# Product Requirements Document — claude-docs

## Project Name
**claude-docs** — The authoritative documentation site for Claude Code.

## One-Line Description
A developer-facing documentation site that makes Claude Code's full feature surface — hooks, slash commands, MCP servers, settings, keybindings, IDE integrations, and the Agent SDK — discoverable, searchable, and understandable.

## Elevator Pitch
Developers using Claude Code spend significant time piecing together how it works from scattered READMEs, changelogs, and GitHub issues. claude-docs centralizes everything into a single, well-structured, searchable reference that lets developers go from "I just installed this" to "I know exactly what I'm doing" in under ten minutes. It is maintained alongside the tool itself so documentation and capability stay in sync.

---

## Problem Statement

**What pain does this solve?**
Claude Code's feature set — hooks, settings.json, MCP servers, slash commands, keybindings, worktrees, the Agent SDK — is powerful but not well-documented in one place. Developers either don't discover features at all, or they discover them weeks late through trial and error or community posts.

**For whom?**
- Developers actively using Claude Code for day-to-day software engineering
- Teams evaluating Claude Code for adoption
- Contributors building on top of Claude Code (MCP server authors, skill creators)

**Why now?**
Claude Code is past the "early adopter" stage. The feature surface is large enough that a dedicated reference site is no longer optional — it's the difference between a tool people adopt broadly and one that stays niche.

---

## Target Users

### Persona 1 — Alex, the Daily Driver
**Role:** Senior full-stack engineer at a mid-sized startup  
**Context:** Uses Claude Code for 4–6 hours per day. Has been on it for 3 months.  
**Goals:** Master the hooks system to automate repetitive workflows. Understand all available slash commands. Configure settings.json correctly for the team.  
**Pain:** Has to grep the source code to figure out what hook events exist. Settings docs are incomplete.

### Persona 2 — Jordan, the New Adopter
**Role:** Backend engineer, just installed Claude Code this week  
**Context:** Evaluated Claude Code after a conference talk. Knows it can do things but doesn't know what.  
**Goals:** Get from installation to a working, personalized setup in one sitting. Understand what MCP servers are and whether to use them.  
**Pain:** The README covers installation but not the mental model. Spent 45 minutes confused about the difference between tools, skills, and agents.

### Persona 3 — Taylor, the Builder
**Role:** Independent developer building MCP servers and skills for the community  
**Context:** Wants to publish MCP integrations. Needs the Agent SDK reference.  
**Goals:** Understand the complete Agent SDK surface. Know the correct hook event lifecycle. Find all configuration knobs.  
**Pain:** The Agent SDK has zero dedicated documentation. Has to read source code to understand what's available.

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Time-to-first-useful-page for new users | < 90 seconds from landing | Analytics: landing → first content page time |
| Search success rate | > 80% of searches return a relevant result on first try | Algolia/search analytics |
| Bounce rate on feature pages | < 40% | Analytics |
| Coverage of Claude Code feature surface | 100% of public-facing features documented | Manual audit against release notes |
| External link-rot rate | 0% broken internal links | CI link checker on every PR |

---

## Scope

### In Scope — v1.0
- Complete reference documentation for all Claude Code CLI features
- Getting Started guide (installation → first run → basic configuration)
- Conceptual guides: hooks system, MCP servers, slash commands, skills, settings.json, keybindings, memory system, worktrees
- Agent SDK reference: all tools, parameters, patterns
- Search (full-text, keyboard-accessible)
- Dark/light mode
- Versioned docs (at minimum: current release)
- Mobile-readable layout

### Explicitly Out of Scope — v1.0
- Video tutorials or screencasts
- Interactive playground / in-browser REPL
- Community forum or comments
- Localization / translations
- API documentation for the Anthropic REST API (that's Anthropic's own docs)
- Changelog automation from GitHub releases (v2)

---

## Assumptions

1. The documentation site is statically generated and deployed to a CDN (Vercel or Netlify).
2. Content is authored in MDX so React components can enhance static content where useful.
3. Claude Code's feature surface is stable enough at v1.0 ship to avoid major churn in the docs.
4. This is maintained by a single developer (Rob) with occasional community contributions via PRs.

## Open Questions

- Should docs versioning track Claude Code's release cycle, or maintain a single "latest" view?
- Is Algolia DocSearch available for a free-tier OSS project of this size?
- Should the Agent SDK reference be generated from source types, or handwritten?
- Does the site need i18n scaffolding in v1 even if no translations ship?
