# Monitoring & Observability — claude-docs

---

## What's Monitored Today

**Current state (2026-04-28):** Nothing. The repository is empty and the site is not deployed.

---

## Recommended Monitoring Stack

This is a static site. Traditional APM (application performance monitoring) doesn't apply — there's no server. Monitoring focuses on:

1. **Uptime** — Is the site reachable?
2. **Build health** — Are deploys succeeding?
3. **Search usage** — Are users finding what they need?
4. **Error tracking** — Are client-side JavaScript errors occurring?

---

## Uptime Monitoring

**Tool:** [Vercel](https://vercel.com/docs/observability) (built-in) or [UptimeRobot](https://uptimerobot.com) (free external check)

**Setup:**
1. Add the production URL to UptimeRobot with a 5-minute check interval
2. Configure an email alert for any downtime > 5 minutes

**What to alert on:**
- Site returns non-200 status for the homepage
- SSL certificate expiry (Vercel handles this automatically — but verify)

**What NOT to alert on:**
- Slow response times for a CDN-served static site (latency is Vercel's problem, not ours)

---

## Build Health Monitoring

**Tool:** GitHub Actions + Vercel dashboard

**What to watch:**
- GitHub Actions CI workflow failures (GitHub sends email notifications by default)
- Vercel deployment failures (Vercel sends email on failed deploy)

No custom setup required — GitHub and Vercel alert by default.

---

## Search Analytics (Phase 2 with Algolia)

When Algolia DocSearch is integrated:

| Metric | Where to find | Action if bad |
|--------|--------------|---------------|
| Search queries with no results | Algolia dashboard → "No Results Queries" | Add content for those terms |
| Most searched terms | Algolia dashboard → "Top Queries" | Ensure those pages are comprehensive |
| Click-through rate per result | Algolia dashboard | Reorder content if top results have low CTR |

Check these monthly. High "no results" queries reveal documentation gaps.

---

## Error Tracking

**Tool:** Vercel's built-in [Web Analytics](https://vercel.com/analytics) (free on Hobby plan)

Captures:
- Page views
- Core Web Vitals (LCP, CLS, FID)
- Runtime errors (if Vercel Speed Insights is enabled)

**What to review weekly:**
- Any pages with Lighthouse score dropping below 90
- Runtime error count (should be zero for a static site)

**Client-side error budget:** Zero JavaScript errors in production. If `console.error` appears in Vercel Speed Insights, treat it as a bug.

---

## Core Web Vitals Targets

| Metric | Target | What it means |
|--------|--------|---------------|
| LCP (Largest Contentful Paint) | < 2.5s | How fast the main content appears |
| CLS (Cumulative Layout Shift) | < 0.1 | No layout jumping as fonts/images load |
| FID / INP (Interaction to Next Paint) | < 200ms | How fast the UI responds to clicks |

These are tracked automatically by Vercel Web Analytics and Google Search Console.

---

## Logging

**What:** There is no server to generate logs. Browser-side errors only.  
**Where:** Browser dev tools + Vercel Web Analytics + (Phase 2) Algolia search logs  
**Retention:** Not applicable — no server-side logs to retain  

**For build logs:** Vercel dashboard → Deployments → Build logs are retained for 30 days.

---

## Alerting Escalation

This is a solo-maintained project. Escalation = Google harder.

| Alert | Action |
|-------|--------|
| Site is down | Check Vercel dashboard for failed deploy; check GitHub Actions for CI failure; if Vercel is down, check status.vercel.com |
| Build failing in CI | Check the failing step in GitHub Actions; most likely a new dependency breaking the build |
| Search returning garbage | Check if `search-index.json` was generated correctly in the last build |
