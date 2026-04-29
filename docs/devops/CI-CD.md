# CI/CD Pipeline Documentation — claude-docs

<!-- SPECULATIVE: No CI configuration exists yet. This document describes the recommended pipeline to implement in `.github/workflows/`. -->

---

## Overview

Two workflows:
1. **`ci.yml`** — Runs on every PR. Must pass before merging.
2. **`deploy.yml`** — Runs on push to `main`. Deploys to Vercel production.

Vercel also runs automatic PR preview deployments via its GitHub integration (no custom workflow needed for previews).

---

## Workflow 1 — `ci.yml` (PR Validation)

**Trigger:** Pull request to `main`

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  validate:
    name: Lint, Type-check, Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint              # ESLint
      - run: pnpm typecheck         # tsc --noEmit
      - run: pnpm validate          # Content frontmatter validation
      - run: pnpm test              # Vitest unit + component tests
      - run: pnpm build             # Full Next.js static build
      - run: pnpm lint:links        # linkinator against build output
```

**Steps explained:**

| Step | Command | What it checks |
|------|---------|----------------|
| Install | `pnpm install --frozen-lockfile` | Lockfile is up to date; no unexpected dependency drift |
| Lint | `pnpm lint` | ESLint rules (including `eslint-config-next`) |
| Type-check | `pnpm typecheck` | TypeScript strict errors |
| Content validate | `pnpm validate` | Frontmatter schema, duplicate slugs, nav config consistency |
| Test | `pnpm test` | Vitest unit + component tests |
| Build | `pnpm build` | Full static site generation — catches MDX compile errors |
| Link check | `pnpm lint:links` | Zero broken internal/external links |

---

## Workflow 2 — `deploy.yml` (Production Deploy)

**Trigger:** Push to `main` (PR merged)

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    name: Deploy to Vercel
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

**Alternative:** Vercel's GitHub integration can handle this automatically without a custom workflow. Use the custom workflow only if you need to run `pnpm build` locally before pushing the artifact (e.g., to inject environment variables at build time).

---

## PR Preview Deployments

Vercel's GitHub integration automatically deploys each PR to a unique URL (`https://claude-docs-git-{branch}-{org}.vercel.app`). No custom workflow needed. Every PR in the GitHub PR description will have a "Visit Preview" button.

---

## Environment Variables

| Variable | Used In | Required | Description |
|----------|---------|----------|-------------|
| `VERCEL_TOKEN` | GitHub Actions | Yes (deploy workflow) | Vercel API token — stored as GitHub secret |
| `VERCEL_ORG_ID` | GitHub Actions | Yes (deploy workflow) | Vercel organization ID |
| `VERCEL_PROJECT_ID` | GitHub Actions | Yes (deploy workflow) | Vercel project ID |
| `NEXT_PUBLIC_ALGOLIA_APP_ID` | Build + Runtime | Phase 2 only | Algolia application ID (public) |
| `NEXT_PUBLIC_ALGOLIA_SEARCH_KEY` | Runtime | Phase 2 only | Algolia search-only API key (public, safe to expose) |

**Never commit secrets.** All secrets go in GitHub repository settings → Secrets and variables → Actions.

---

## Secrets Management

- Vercel tokens → GitHub Actions secrets
- No runtime secrets — this is a static site with no server
- Algolia keys are search-only (public) — safe to include in environment variables prefixed `NEXT_PUBLIC_`
- No `.env` files committed to the repository — ever

---

## Branch Protection Rules (to configure on GitHub)

1. Require PR before merging to `main`
2. Require all CI checks to pass (the `validate` job from `ci.yml`)
3. Require at least 1 approving review (optional — solo project)
4. Do not allow force-pushes to `main`
