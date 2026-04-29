# Documentation Index — claude-docs

All project documentation organized by role. Start here.

---

## Product (`docs/product/`)

| Document | Description |
|----------|-------------|
| [PRD.md](product/PRD.md) | Product Requirements Document — project goals, personas, success metrics, and v1 scope |
| [ROADMAP.md](product/ROADMAP.md) | Three-phase roadmap from scaffold to v1.0 launch with priorities and milestones |
| [FEATURES.md](product/FEATURES.md) | Complete catalog of every feature and page planned for the site |
| [USER-STORIES.md](product/USER-STORIES.md) | User stories with acceptance criteria, grouped by feature |
| [CHANGELOG.md](product/CHANGELOG.md) | Version history following Keep a Changelog format |

---

## Architecture (`docs/architecture/`)

| Document | Description |
|----------|-------------|
| [SYSTEM-DESIGN.md](architecture/SYSTEM-DESIGN.md) | High-level architecture, C4 diagrams, data flow, security model |
| [ADR/001-initial-stack-selection.md](architecture/ADR/001-initial-stack-selection.md) | Why Next.js was chosen over Docusaurus and VitePress |
| [ADR/002-static-generation-over-ssr.md](architecture/ADR/002-static-generation-over-ssr.md) | Why SSG was chosen over SSR for all pages |
| [DATA-MODEL.md](architecture/DATA-MODEL.md) | Content schema — MDX frontmatter, nav config, search index shape |
| [API-SPEC.md](architecture/API-SPEC.md) | All page routes and the search index static asset |
| [TECH-DECISIONS.md](architecture/TECH-DECISIONS.md) | Every significant dependency with rationale and alternatives considered |

---

## Engineering (`docs/engineering/`)

| Document | Description |
|----------|-------------|
| [CODING-STANDARDS.md](engineering/CODING-STANDARDS.md) | File naming, component patterns, TypeScript conventions, MDX rules |
| [IMPLEMENTATION-PLAN.md](engineering/IMPLEMENTATION-PLAN.md) | Ordered build sequence (Steps 1–10) with acceptance criteria |
| [DEPENDENCY-INVENTORY.md](engineering/DEPENDENCY-INVENTORY.md) | All planned dependencies with version, purpose, license, and health |
| [ERROR-HANDLING.md](engineering/ERROR-HANDLING.md) | Build-time vs runtime error taxonomy, user messages, logging strategy |
| [CONTRIBUTING.md](engineering/CONTRIBUTING.md) | Setup guide, MDX conventions, PR workflow for contributors |

---

## QA / Testing (`docs/qa/`)

| Document | Description |
|----------|-------------|
| [TEST-PLAN.md](qa/TEST-PLAN.md) | Testing philosophy, test types, tools, and manual vs automated split |
| [TEST-MATRIX.md](qa/TEST-MATRIX.md) | Feature × test coverage matrix (unit / component / E2E / link check / manual) |
| [COVERAGE-REPORT.md](qa/COVERAGE-REPORT.md) | Coverage snapshot, critical paths, and how to run coverage tools |
| [BUG-TEMPLATE.md](qa/BUG-TEMPLATE.md) | GitHub Issue template for filing bug reports |
| [E2E-SCENARIOS.md](qa/E2E-SCENARIOS.md) | 20 human-readable E2E test scenarios covering all critical user journeys |

---

## DevOps / SRE (`docs/devops/`)

| Document | Description |
|----------|-------------|
| [CI-CD.md](devops/CI-CD.md) | GitHub Actions workflows for PR validation and production deployment |
| [DEPLOYMENT.md](devops/DEPLOYMENT.md) | Step-by-step deployment guide for Vercel and alternative hosts |
| [INFRASTRUCTURE.md](devops/INFRASTRUCTURE.md) | Infrastructure topology diagram and Vercel configuration |
| [MONITORING.md](devops/MONITORING.md) | Uptime, build health, search analytics, and Core Web Vitals targets |
| [RUNBOOK.md](devops/RUNBOOK.md) | Copy-pasteable commands for common failure scenarios |

---

## Design / UX (`docs/design/`)

| Document | Description |
|----------|-------------|
| [DESIGN-SYSTEM.md](design/DESIGN-SYSTEM.md) | Color palette, typography, spacing, dark/light mode tokens |
| [USER-FLOWS.md](design/USER-FLOWS.md) | Mermaid flowcharts for new user onboarding, lookup, contribution, and error recovery |
| [WIREFRAMES.md](design/WIREFRAMES.md) | Structural wireframes for homepage, doc page, search modal, 404, and mobile |
| [ACCESSIBILITY.md](design/ACCESSIBILITY.md) | WCAG 2.1 AA checklist, high-risk components, contrast values |
| [COMPONENT-INVENTORY.md](design/COMPONENT-INVENTORY.md) | All 19 planned UI components with props and usage |

---

## Project Management (`docs/project/`)

| Document | Description |
|----------|-------------|
| [SPRINT-PLAN.md](project/SPRINT-PLAN.md) | Sprint 1 backlog — 14 tasks from scaffold to Getting Started section live |
| [MILESTONES.md](project/MILESTONES.md) | 10 milestones from repo creation to versioned docs |
| [RISKS.md](project/RISKS.md) | 10 identified risks with likelihood, impact, and mitigation |
| [RETRO-TEMPLATE.md](project/RETRO-TEMPLATE.md) | Reusable retrospective template with prompting questions |
| [STANDUP-TEMPLATE.md](project/STANDUP-TEMPLATE.md) | Daily standup log with running date-stamped entries |

---

## Quick Links for Common Tasks

| I want to… | Go to… |
|-----------|--------|
| Understand what this project is | [product/PRD.md](product/PRD.md) |
| Know what to build next | [engineering/IMPLEMENTATION-PLAN.md](engineering/IMPLEMENTATION-PLAN.md) |
| Set up my dev environment | [engineering/CONTRIBUTING.md](engineering/CONTRIBUTING.md) |
| Deploy the site | [devops/DEPLOYMENT.md](devops/DEPLOYMENT.md) |
| Understand the architecture | [architecture/SYSTEM-DESIGN.md](architecture/SYSTEM-DESIGN.md) |
| Fix a production incident | [devops/RUNBOOK.md](devops/RUNBOOK.md) |
| Write an MDX page | [engineering/CODING-STANDARDS.md](engineering/CODING-STANDARDS.md) |
| File a bug | [qa/BUG-TEMPLATE.md](qa/BUG-TEMPLATE.md) |
