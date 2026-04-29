# Deployment Guide — claude-docs

How to go from zero to a running, deployed documentation site.

<!-- SPECULATIVE: No deployment configuration exists yet. Steps are based on the planned Next.js + Vercel stack. -->

---

## Prerequisites

| Requirement | Check Command | Required Version |
|------------|---------------|-----------------|
| Node.js | `node --version` | 20.x or higher |
| pnpm | `pnpm --version` | 8.x or higher |
| Git | `git --version` | Any recent version |
| Vercel CLI (optional) | `vercel --version` | Latest |

---

## First-Time Setup

### 1. Clone and Install

```bash
git clone https://github.com/TheBob55/claude-docs.git
cd claude-docs
pnpm install
```

### 2. Verify Local Build

```bash
pnpm build
```

Expected output: `✓ Compiled successfully` followed by a static export in `.next/`.

### 3. Start Dev Server

```bash
pnpm dev
```

Site is live at `http://localhost:3000`.

---

## Deploying to Vercel (Production)

### Option A — Vercel GitHub Integration (Recommended)

1. Go to [vercel.com](https://vercel.com) and sign in
2. Click **Add New Project** → **Import Git Repository**
3. Select `TheBob55/claude-docs`
4. Configure:
   - **Framework Preset:** Next.js (auto-detected)
   - **Root Directory:** `.` (root)
   - **Build Command:** `pnpm build`
   - **Output Directory:** `.next` (auto-detected)
5. Click **Deploy**

After this, every push to `main` triggers a production deploy automatically. Every PR gets a preview URL.

### Option B — Vercel CLI

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# First deploy (sets up project)
vercel

# Production deploy
vercel --prod
```

---

## Environment Variables

For Phase 1 (Fuse.js search): No environment variables required.

For Phase 2 (Algolia): Set in Vercel project settings → Environment Variables:

```
NEXT_PUBLIC_ALGOLIA_APP_ID=your_app_id
NEXT_PUBLIC_ALGOLIA_SEARCH_KEY=your_search_only_key
```

These are public keys — safe to set as non-sensitive environment variables.

---

## Database Setup

None. This is a static site.

---

## Post-Deploy Verification Checklist

After every production deploy:

- [ ] Homepage loads at production URL
- [ ] At least one reference page loads (e.g., `/docs/reference/hooks`)
- [ ] Search modal opens with `Cmd+K`
- [ ] Dark mode toggle works
- [ ] Sidebar shows correct active page
- [ ] No console errors in browser dev tools

---

## Rollback Procedure

Vercel keeps a deployment history. To roll back:

**Via Vercel Dashboard:**
1. Go to Vercel project → Deployments tab
2. Find the last known-good deploy
3. Click the three-dot menu → **Promote to Production**

**Via Vercel CLI:**
```bash
vercel rollback [deployment-url]
```

**Via Git:**
```bash
git revert HEAD
git push origin main
```
This triggers a new deploy with the reverted commit, which is safer than a forced rollback if content changes were the issue.

---

## Custom Domain Setup

1. Go to Vercel project → Settings → Domains
2. Add your custom domain (e.g., `docs.claude.ai`)
3. Add the DNS records Vercel provides (CNAME or A record)
4. Vercel auto-provisions SSL via Let's Encrypt

---

## Deploying to an Alternative Host

If Vercel is unavailable, the static output can be hosted anywhere:

```bash
pnpm build
# Output: .next/ (for Vercel/Node) or out/ (for pure static with next export)
```

For GitHub Pages:
```bash
# Add to next.config.ts:
# output: 'export'
# basePath: '/claude-docs'
pnpm build
# Deploy the out/ directory to the gh-pages branch
```

For Netlify: Same config as Vercel — connect the repo and set build command to `pnpm build`.
