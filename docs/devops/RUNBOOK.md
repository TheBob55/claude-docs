# Incident Runbook — claude-docs

This is what you read at 3 AM when something is broken. Commands are copy-pasteable.

---

## Scenario 1 — Site Is Down / Returns 5xx

**Symptoms:** Production URL returns an error page or is unreachable.

**Diagnosis:**
```bash
# Check Vercel status
open https://www.vercel-status.com

# Check recent deployments
vercel list --prod
# or go to: https://vercel.com/dashboard → claude-docs → Deployments
```

**Most likely causes and fixes:**

**A. Last deploy failed:**
1. Go to Vercel dashboard → Deployments
2. Find the most recent deploy — look for a red "Error" status
3. Click it → read the build log
4. Fix the underlying issue in code
5. Push a new commit to trigger a redeploy
6. If you need to restore service immediately while fixing: promote the previous successful deploy

**B. Vercel itself is down:**
1. Check `vercel-status.com`
2. Wait. There's nothing you can do except ensure a static export exists.
3. Emergency fallback: `pnpm build` locally, then `netlify deploy --dir=out` (requires Netlify account + `netlify-cli`)

---

## Scenario 2 — Search Is Broken (Returns No Results or Crashes)

**Symptoms:** `Cmd+K` opens the modal but results are empty, or the modal crashes with an error.

**Diagnosis:**
```bash
# Check if the search index was generated in the last build
# Open browser dev tools → Network tab → search for "search-index.json"
# If the request 404s: the index wasn't generated

# Check the build log for errors in the search index generation step
vercel logs --prod
```

**Fixes:**

**A. `search-index.json` is missing or empty:**
```bash
# Regenerate locally
pnpm build
# Check if public/search-index.json was created and has content
cat public/search-index.json | head -c 500

# If not, check scripts/build-search-index.ts for errors
pnpm validate
```

**B. SearchModal JavaScript crash:**
1. Open browser dev tools → Console tab
2. Look for the error message and stack trace
3. It will point to `components/SearchModal.tsx` or `fuse.js`
4. Fix the code and redeploy

---

## Scenario 3 — CI Is Failing on Every PR

**Symptoms:** GitHub Actions `validate` job fails on PRs that look correct.

**Diagnosis:**
```bash
# Run the CI steps locally in order:
pnpm lint
pnpm typecheck
pnpm validate
pnpm test
pnpm build
pnpm lint:links
```

**Common causes:**

**A. Dependency version mismatch:**
```bash
rm -rf node_modules
pnpm install --frozen-lockfile
# If this fails, the lockfile is out of sync
pnpm install  # Updates lockfile
git add pnpm-lockfile.yaml
git commit -m "chore: update lockfile"
```

**B. New MDX content has broken frontmatter:**
```bash
pnpm validate
# Read the output — it will name the file and field that's wrong
```

**C. A content change introduced a broken link:**
```bash
pnpm build && pnpm lint:links
# Read the output — it will list exact broken URLs
```

---

## Scenario 4 — Build Fails (MDX Compile Error)

**Symptoms:** `pnpm build` exits with an error mentioning an `.mdx` file.

**Diagnosis:**
```bash
pnpm build 2>&1 | grep -A 10 "Error"
```

The error will include the file path and line number.

**Most common causes:**
- Unclosed JSX tag in MDX (`<Callout>` without `</Callout>`)
- Invalid YAML in frontmatter (unquoted colon, unbalanced bracket)
- Using a component in MDX that isn't registered in `mdx-components.tsx`

**Fix:**
1. Open the file named in the error
2. Fix the syntax issue
3. Re-run `pnpm build`

---

## Scenario 5 — Dependency Installation Fails

**Symptoms:** `pnpm install` fails with a network or resolution error.

```bash
# Clear pnpm cache
pnpm store prune

# Try install again
pnpm install

# If a specific package is failing, check if it exists on npm
npm view {package-name} version
```

If a package has been removed from npm (very rare), pin to the last known-good version in `package.json` and install from cache, or find the replacement package.

---

## Scenario 6 — Vercel Deploy Token Expired

**Symptoms:** `deploy.yml` GitHub Actions workflow fails with authentication error.

**Fix:**
1. Go to Vercel → Account Settings → Tokens
2. Create a new token
3. Go to GitHub repo → Settings → Secrets → Actions
4. Update `VERCEL_TOKEN` with the new value
5. Re-run the failed workflow

---

## Scenario 7 — Wrong Content Deployed (Urgent Rollback Needed)

**Symptoms:** Incorrect, embarrassing, or harmful content is live on the production site.

**Immediate rollback (< 2 minutes):**
1. Go to Vercel dashboard → claude-docs → Deployments
2. Find the last known-good deployment
3. Click the three-dot menu → **Promote to Production**

This is instant — no rebuild required.

**Then fix forward:**
```bash
git revert HEAD  # or git revert {bad-commit-sha}
git push origin main
# Triggers a new clean deploy
```

---

## Useful Diagnostic Commands

```bash
# Check Node.js and pnpm versions
node --version && pnpm --version

# Check what's installed
pnpm list --depth=0

# Audit for vulnerabilities
pnpm audit

# Check current build output size
pnpm build && du -sh .next/

# Check if any MDX file has syntax errors (fast check)
pnpm validate

# Check for broken links
pnpm build && pnpm lint:links

# View Vercel deployment logs
vercel logs --prod

# Force-rebuild without cache
vercel --force --prod
```
