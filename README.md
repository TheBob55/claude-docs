# claude-docs

The authoritative documentation site for [Claude Code](https://claude.ai/code) — Anthropic's CLI for Claude.

## What This Is

claude-docs centralizes everything developers need to use Claude Code effectively: hooks, settings, slash commands, MCP servers, the Agent SDK, keybindings, memory system, worktrees, and IDE integrations — all in one searchable, well-structured reference.

## Status

Early development. The documentation suite has been generated; the Next.js site scaffold is next.

See [MILESTONES.md](docs/project/MILESTONES.md) for the current build status.

## Documentation

All project documentation lives in `docs/` and is organized by role.

**[→ View the full documentation index](docs/INDEX.md)**

### Quick navigation

| Role | Folder | Start Here |
|------|--------|-----------|
| Product | `docs/product/` | [PRD.md](docs/product/PRD.md) |
| Architecture | `docs/architecture/` | [SYSTEM-DESIGN.md](docs/architecture/SYSTEM-DESIGN.md) |
| Engineering | `docs/engineering/` | [IMPLEMENTATION-PLAN.md](docs/engineering/IMPLEMENTATION-PLAN.md) |
| QA | `docs/qa/` | [TEST-PLAN.md](docs/qa/TEST-PLAN.md) |
| DevOps | `docs/devops/` | [DEPLOYMENT.md](docs/devops/DEPLOYMENT.md) |
| Design | `docs/design/` | [DESIGN-SYSTEM.md](docs/design/DESIGN-SYSTEM.md) |
| Project | `docs/project/` | [SPRINT-PLAN.md](docs/project/SPRINT-PLAN.md) |

## Development

```bash
# Prerequisites: Node.js 20+, pnpm 8+

# Install
pnpm install

# Dev server
pnpm dev

# Build
pnpm build

# Tests
pnpm test
```

Full setup instructions: [docs/engineering/CONTRIBUTING.md](docs/engineering/CONTRIBUTING.md)

## License

MIT — see [LICENSE](LICENSE)
