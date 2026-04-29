# Infrastructure Map — claude-docs

<!-- SPECULATIVE: No infrastructure is provisioned yet. This document describes the intended production topology. -->

---

## Where This Runs

**Hosting:** Vercel (CDN + edge functions)  
**Source:** GitHub (`TheBob55/claude-docs`)  
**Domain:** TBD — configure in Vercel after first deploy  
**SSL:** Automatic via Let's Encrypt (managed by Vercel)  
**Database:** None (static site)  
**Server:** None (static site, no origin server)

---

## Infrastructure Topology

```mermaid
graph TD
    User["Developer / User\n(Browser)"]
    DNS["DNS\n(Custom Domain)"]
    Vercel["Vercel Edge CDN\n(Global PoPs)"]
    GH["GitHub\nTheBob55/claude-docs"]
    GHA["GitHub Actions\nCI: lint → test → build → link-check"]
    Static["Static Assets\n(HTML, JS, CSS, search-index.json)"]

    User -->|"HTTPS GET /docs/..."| DNS
    DNS -->|"CNAME to cname.vercel-dns.com"| Vercel
    Vercel -->|"Serves cached static asset"| User
    GH -->|"Push to main triggers deploy"| Vercel
    GH -->|"PR opens triggers CI"| GHA
    GHA -->|"If CI passes, Vercel deploys"| Vercel
    Vercel -->|"Stores built"| Static
```

---

## Vercel Configuration

| Setting | Value |
|---------|-------|
| Framework | Next.js |
| Build command | `pnpm build` |
| Output directory | `.next` |
| Node.js version | 20.x |
| Edge runtime | Not used — all pages are static |
| Regions | Automatic (global CDN) |
| Function timeout | N/A — no server functions |

---

## Network Topology

This is a static CDN site. There is no origin server, no VPC, no database, and no internal network to document. All content is pre-built and served from Vercel's CDN edge nodes.

**Path from user to content:**
1. User's browser resolves the domain via DNS (CNAME → Vercel)
2. DNS routes to the nearest Vercel edge PoP (Points of Presence globally)
3. Edge node serves the cached static HTML response (typically < 50ms TTFB)
4. Browser loads JS/CSS from the same edge node
5. Client-side JS hydrates React for interactivity (search, theme)

---

## Not Self-Hosted

This project has no self-hosted components. If Vercel is unavailable:
- See [DEPLOYMENT.md](./DEPLOYMENT.md) for alternative hosting options (Netlify, GitHub Pages)
- The static output can be served from any web server — the build is fully portable

---

## Cost

**Current:** Free (Vercel Hobby plan — sufficient for an open-source docs site)  
**Limits on free plan:**
- 100GB bandwidth/month (documentation sites rarely exceed this)
- 6,000 build minutes/month
- Unlimited deployments

If traffic exceeds Vercel free tier limits, Vercel Pro (~$20/month) adds 1TB bandwidth.
