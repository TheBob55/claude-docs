# User Stories — claude-docs

Grouped by feature/module. Personas defined in [PRD.md](./PRD.md): Alex (daily driver), Jordan (new adopter), Taylor (builder).

---

## Getting Started Guide

**US-001**
As Jordan (new adopter), I want to follow a single getting-started page from zero to a working Claude Code setup, so that I don't have to hunt across multiple sources to get going.

**Acceptance Criteria:**
- [ ] Page covers: install command, first launch, basic mental model (what Claude Code is and isn't)
- [ ] Page includes a "what to read next" section pointing to settings and hooks
- [ ] Page is reachable from the homepage in one click
- [ ] Page can be completed in under 10 minutes

**US-002**
As Jordan, I want to understand the difference between tools, skills, agents, and MCP servers before I start configuring anything, so that I'm not confused by terminology throughout the rest of the docs.

**Acceptance Criteria:**
- [ ] A glossary or "key concepts" section appears early in Getting Started
- [ ] Each term links to its dedicated reference page
- [ ] No jargon is used in definitions that isn't itself defined

**US-003**
As Alex (daily driver), I want a quick-reference table of everything I can configure in settings.json, so that I don't have to guess at key names or hunt through source code.

**Acceptance Criteria:**
- [ ] Settings reference includes every key with type, default, and a one-line description
- [ ] Page is reachable from Getting Started and from search
- [ ] Examples show real `settings.json` snippets, not pseudocode

---

## Settings Reference

**US-004**
As Alex, I want to see the complete `settings.json` schema in one place, so that I can configure Claude Code for my team without trial and error.

**Acceptance Criteria:**
- [ ] Every supported key is listed
- [ ] Each key shows: type, default value, accepted values/range, and example
- [ ] Deprecated keys are marked visibly
- [ ] Page includes a full example `settings.json` at the bottom

**US-005**
As Taylor (builder), I want to know which settings affect hook execution specifically, so that I can configure hooks reliably in my custom setup.

**Acceptance Criteria:**
- [ ] Hook-related settings are grouped or tagged in the settings reference
- [ ] Cross-links to the hooks reference exist inline

---

## Hooks Reference

**US-006**
As Alex, I want a complete list of all hook events with their exact payload shapes, so that I can write hook scripts without guessing the data structure.

**Acceptance Criteria:**
- [ ] Every hook event name is listed (e.g., `PreToolUse`, `PostToolUse`, `Stop`, etc.)
- [ ] Each event shows: when it fires, JSON payload shape with field types, and an example payload
- [ ] At least three example hook scripts are shown in working code
- [ ] Page explains how to register hooks in settings.json

**US-007**
As Taylor, I want to understand the hook execution lifecycle — what runs when, in what order, and what the return value controls — so that I can build reliable hook-based automations.

**Acceptance Criteria:**
- [ ] A lifecycle diagram shows event order relative to tool execution
- [ ] Return value semantics are documented (e.g., what `continue: false` does)
- [ ] Edge cases (hook crashes, timeouts) are documented

**US-008**
As Jordan, I want copy-paste hook examples for common use cases (auto-formatting, linting on save, notification on completion), so that I can get value from hooks without writing code from scratch.

**Acceptance Criteria:**
- [ ] At least 5 ready-to-use hook script examples with comments explaining each line
- [ ] Examples are tested and known to work with the current Claude Code version
- [ ] Examples cover: pre-commit lint, post-tool notification, input validation, output logging

---

## Slash Commands Reference

**US-009**
As Alex, I want a complete reference of all slash commands with their arguments and effects, so that I know what's available without typing `/help` every session.

**Acceptance Criteria:**
- [ ] Every `/command` is listed with syntax, description, and example
- [ ] Commands that require arguments document argument types and optionality
- [ ] Page is structured so it can be scanned quickly (table or definition list format)

**US-010**
As Jordan, I want to know which slash commands I need in my first week vs which are advanced, so that I'm not overwhelmed.

**Acceptance Criteria:**
- [ ] Commands are tagged or grouped by frequency-of-use or complexity
- [ ] A "start here" subset is highlighted for new users

---

## Agent SDK Reference

**US-011**
As Taylor, I want the complete Agent SDK tool list with every parameter documented, so that I can build agents without reading source code.

**Acceptance Criteria:**
- [ ] Every tool (Read, Write, Edit, Bash, Glob, Grep, Agent, etc.) is documented
- [ ] Each tool shows: description, all parameters with types/defaults, return shape, and example
- [ ] Agent types (`general-purpose`, `Explore`, `Plan`, etc.) are documented with their capabilities
- [ ] The `subagent_type` parameter values are enumerated with descriptions

**US-012**
As Taylor, I want to understand how to compose multi-step agent workflows, so that I can build non-trivial automations.

**Acceptance Criteria:**
- [ ] At least two end-to-end agent composition examples are shown
- [ ] Parallel vs. sequential tool call patterns are explained
- [ ] Background agent usage is documented with `run_in_background`

---

## MCP Servers Guide

**US-013**
As Alex, I want to understand what MCP servers are and which ones Claude Code ships with, so that I can decide which ones to enable.

**Acceptance Criteria:**
- [ ] MCP concept is explained in plain language (not assuming prior MCP knowledge)
- [ ] All built-in MCP servers are listed with what they add
- [ ] Adding a custom MCP server is shown with a step-by-step example

**US-014**
As Taylor, I want to know the full configuration schema for MCP server entries in settings.json, so that I can build and register custom MCP servers reliably.

**Acceptance Criteria:**
- [ ] Configuration schema documented with all fields
- [ ] Transport types (stdio, SSE) explained and configured

---

## Search

**US-015**
As any user, I want to search across all documentation pages by keyword, so that I can find what I need without knowing the page structure.

**Acceptance Criteria:**
- [ ] Search is accessible from every page (keyboard shortcut: `Cmd+K` or `/`)
- [ ] Results show page title, section, and a snippet of matching text
- [ ] Search works without JavaScript disabled (graceful degradation to sitemap)
- [ ] No results state gives suggested pages and a link to GitHub issues

---

## Memory System Guide

**US-016**
As Alex, I want to understand all memory types (user, feedback, project, reference) and when to use each, so that I can build up effective persistent context for my projects.

**Acceptance Criteria:**
- [ ] All four memory types are explained with examples
- [ ] The MEMORY.md index format is documented
- [ ] The file naming convention and frontmatter schema are shown
- [ ] "What not to save" is documented explicitly

---

## Skills Documentation

**US-018**
As Taylor (builder), I want a complete reference for built-in skills and a guide to creating custom skills, so that I can extend Claude Code's capabilities without reverse-engineering the existing skills.

**Acceptance Criteria:**
- [ ] All built-in skills are listed with trigger conditions and behavior descriptions
- [ ] A step-by-step guide for creating a new skill is provided
- [ ] The skill frontmatter schema is documented with all required and optional fields
- [ ] At least one end-to-end example skill is shown

---

## Keybindings Reference

**US-019**
As Alex (daily driver), I want a complete list of default keybindings and a guide to customizing `keybindings.json`, so that I can remap shortcuts to match my muscle memory.

**Acceptance Criteria:**
- [ ] All default keybindings are listed in a scannable table (key → action)
- [ ] The `keybindings.json` format is documented with a working example
- [ ] Chord shortcut syntax is explained
- [ ] A note clarifies which bindings are system-level vs application-level

---

## Worktrees Guide

**US-020**
As Alex, I want to understand what git worktrees are in the context of Claude Code and when to use them, so that I can safely parallelize work across multiple tasks.

**Acceptance Criteria:**
- [ ] The concept of a worktree is explained without assuming prior git worktree knowledge
- [ ] The workflow for creating, using, and cleaning up a Claude Code worktree is shown step by step
- [ ] Limitations and caveats are documented clearly
- [ ] The difference between a worktree and a regular branch checkout is explained

---

## IDE Integrations Guide

**US-021**
As Jordan (new adopter), I want to understand how Claude Code works inside VS Code vs. the terminal, so that I can set up the environment that fits how I already work.

**Acceptance Criteria:**
- [ ] VS Code extension setup steps are documented
- [ ] JetBrains extension setup steps are documented
- [ ] Feature differences between IDE and terminal modes are listed
- [ ] Known limitations of IDE integration are stated clearly

---

## Dark / Light Mode

**US-017**
As any user, I want the site to respect my system dark/light mode preference automatically, so that it doesn't blind me at night.

**Acceptance Criteria:**
- [ ] System preference detected and applied on first load without flash
- [ ] Manual toggle persists across page navigation (localStorage)
- [ ] All content areas (code blocks, tables, callouts) are readable in both modes
