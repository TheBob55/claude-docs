# User Flow Diagrams — claude-docs

---

## Flow 1 — New User Onboarding

A developer visits the site for the first time and gets set up.

```mermaid
flowchart TD
    A([User lands on homepage]) --> B{Knows what they're looking for?}
    B -->|Yes| C[Uses search Cmd+K]
    B -->|No| D[Clicks 'Get Started' CTA]

    C --> E[Types query]
    E --> F{Results found?}
    F -->|Yes| G[Clicks result → content page]
    F -->|No| H[Sees 'no results' message]
    H --> I[Clicks 'browse docs' link]
    I --> J[Gets Started: Installation page]

    D --> J

    J --> K[Reads Installation]
    K --> L[Clicks 'Next: First Run' at bottom]
    L --> M[Reads First Run]
    M --> N[Clicks 'Next: Key Concepts']
    N --> O[Reads Key Concepts]
    O --> P{Wants to go deeper?}
    P -->|Settings| Q[Settings reference]
    P -->|Hooks| R[Hooks reference]
    P -->|Agent SDK| S[Agent SDK reference]
    P -->|Done for now| T([Closes tab — returns when needed])
```

---

## Flow 2 — Core Reference Lookup (Returning User)

An experienced user wants to quickly look up a specific hook event payload.

```mermaid
flowchart TD
    A([User opens any page]) --> B[Presses Cmd+K]
    B --> C[Search modal opens]
    C --> D[Types 'PostToolUse payload']
    D --> E{Result appears?}
    E -->|Yes| F[Selects Hooks Reference result]
    E -->|No| G[Refines query: 'hooks events']
    G --> F

    F --> H[Hooks reference page loads]
    H --> I[Uses Cmd+F to find 'PostToolUse' on page]
    I --> J[Reads payload schema and example]
    J --> K{Need an example script?}
    K -->|Yes| L[Scrolls to 'Examples' section]
    K -->|No| M([Copies payload shape, closes tab])
    L --> M
```

---

## Flow 3 — Contributor Submits a Documentation Fix

A contributor spots an error and wants to fix it.

```mermaid
flowchart TD
    A([Contributor spots error on page]) --> B[Clicks 'Edit this page on GitHub' link]
    B --> C[GitHub opens the .mdx file]
    C --> D{Has write access?}
    D -->|No| E[Forks the repo]
    D -->|Yes| F[Edits directly]
    E --> F
    F --> G[Makes the fix in GitHub editor]
    G --> H[Updates frontmatter 'updated' date]
    H --> I[Commits to new branch]
    I --> J[Opens Pull Request]
    J --> K[Vercel creates preview deploy]
    K --> L[Reviewer checks preview URL]
    L --> M{Approved?}
    M -->|Yes| N[Merge to main]
    M -->|Changes requested| O[Contributor revises]
    O --> L
    N --> P[Vercel deploys to production]
    P --> Q([Fix is live])
```

---

## Flow 4 — Settings Configuration (Task-Oriented)

A user wants to configure hooks for the first time.

```mermaid
flowchart TD
    A([User wants to set up a hook]) --> B[Searches 'hooks setup' or navigates to Reference → Hooks]
    B --> C[Reads Hooks reference page]
    C --> D[Finds the hook event they want e.g. PostToolUse]
    D --> E[Reads payload schema]
    E --> F[Scrolls to 'Registering hooks in settings.json']
    F --> G[Copies example settings.json snippet]
    G --> H{Needs to understand settings.json format?}
    H -->|Yes| I[Clicks link to Settings reference]
    H -->|No| J[Opens their settings.json locally]
    I --> J
    J --> K[Pastes and customizes hook config]
    K --> L[Tests hook locally]
    L --> M{Works?}
    M -->|Yes| N([Done])
    M -->|No| O[Returns to docs to re-read]
    O --> C
```

---

## Flow 5 — Error / 404 Recovery

```mermaid
flowchart TD
    A([User clicks a broken link]) --> B[404 page shown]
    B --> C{Knows what they were looking for?}
    C -->|Yes| D[Uses search on 404 page or Cmd+K]
    C -->|No| E[Clicks 'Browse all docs' → homepage]
    D --> F{Search returns result?}
    F -->|Yes| G[Navigates to correct page]
    F -->|No| H[Files a GitHub issue: missing docs]
    E --> I[Navigates from homepage or sidebar]
    I --> G
    H --> J([Issue logged for maintainer])
```
