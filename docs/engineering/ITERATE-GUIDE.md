# Iterate Guide — Build Any App with Claude Code

This guide describes a reusable three-step meta-workflow for building applications with Claude Code: **generate docs → install the skill → run the loop**.

---

## The Workflow

```mermaid
flowchart LR
    A([New project idea]) --> B[Step 1: Generate docs]
    B --> C[Step 2: Install iterate skill]
    C --> D[Step 3: Say 'go']
    D --> E{Step done?}
    E -->|Yes, continue| D
    E -->|Blocked| F[Resolve blocker manually]
    F --> D
    E -->|All done| G([App is built])
```

---

## Step 1 — Generate the Documentation Suite

Before any code is written, generate the full project documentation using the virtual team doc generator prompt. This produces:

- `docs/engineering/IMPLEMENTATION-PLAN.md` — ordered build sequence with acceptance criteria
- `docs/engineering/CODING-STANDARDS.md` — conventions to follow
- `docs/architecture/SYSTEM-DESIGN.md` — what to build and why
- `docs/architecture/DATA-MODEL.md` — schema and data structures
- All other role docs (product, QA, DevOps, design, project)

The `IMPLEMENTATION-PLAN.md` is the iterate skill's source of truth. Every step must have:
- A `### Step N — Name` heading
- A `**Status:**` line (the skill reads and writes this)
- A `**What:**` description
- `**Acceptance criteria:**` bullet points
- Optionally: `**Dependencies:**` and `**Complexity:**`

**For a new project**, the generator prompt creates all of this automatically. For an existing project with no `IMPLEMENTATION-PLAN.md`, create one manually following this structure — or ask Claude Code to generate one by analyzing the codebase.

---

## Step 2 — Install the Iterate Skill

Copy the iterate skill to the new project:

```bash
# From the source project (claude-docs)
cp -r .claude/skills/iterate/ /path/to/new-project/.claude/skills/iterate/
```

Then open `.claude/skills/iterate/SKILL.md` in the new project and update the CONFIG block:

```
AUTONOMY:       REVIEW          # REVIEW | AUTO_COMMIT
STEPS_PER_RUN:  1               # 1 | ALL_SEQUENTIAL
PLAN_FILE:      docs/engineering/IMPLEMENTATION-PLAN.md
```

**The only required change** is `PLAN_FILE` — set it to the relative path of the implementation plan in the new project. If the new project also uses `docs/engineering/IMPLEMENTATION-PLAN.md`, no change is needed.

---

## Step 3 — Run the Loop

From any Claude Code session in the project directory:

```
Use the iterate skill.
```

Or, more explicitly:

```
Invoke the iterate skill to implement the next step in the implementation plan.
```

Claude Code will:
1. Read the plan, find the next eligible step
2. Implement it using the full tool suite
3. Run the acceptance criteria checks
4. Update the step's status to `✅ Done`
5. Either stop for your review (`AUTONOMY: REVIEW`) or commit and continue (`AUTONOMY: AUTO_COMMIT`)

**When you're ready for the next iteration**, invoke the skill again. Repeat until all steps are `✅ Done`.

---

## Configuring Autonomy

Edit the CONFIG block in `.claude/skills/iterate/SKILL.md`:

### Option A: Review mode (default, recommended for new projects)

```
AUTONOMY:       REVIEW
STEPS_PER_RUN:  1
```

- Best for: Early steps where you want to review each change
- Claude Code implements one step, stops, shows you what it did
- You review the diff, commit it manually, then invoke again

### Option B: Auto-commit, one step at a time

```
AUTONOMY:       AUTO_COMMIT
STEPS_PER_RUN:  1
```

- Best for: Repetitive content steps (e.g., writing similar reference pages)
- Claude Code implements, commits, and stops
- You invoke again when ready for the next step

### Option C: Fully autonomous until blocked

```
AUTONOMY:       AUTO_COMMIT
STEPS_PER_RUN:  ALL_SEQUENTIAL
```

- Best for: Steps you trust to run without supervision (small/medium complexity)
- Claude Code chains through all unblocked steps, committing after each one
- Stops when it hits a blocked step, a failing check, or reaches the end
- Use with caution on Large (L) or Extra Large (XL) steps

---

## Handling Blocked Steps

A step becomes `⏸ Blocked` when its acceptance criteria checks fail. The skill adds a `**Blocked reason:**` line below the status explaining what failed.

To unblock:
1. Read the `**Blocked reason:**` in `IMPLEMENTATION-PLAN.md`
2. Fix the underlying issue (install a missing dependency, correct a config, etc.)
3. Change `**Status:** ⏸ Blocked` back to `**Status:** ⬜ Not Started`
4. Remove the `**Blocked reason:**` line
5. Invoke the skill again

Common block causes:
- A dependency step wasn't actually complete (change its status back to `⬜ Not Started` too)
- A shell command failed (read the error output the skill reported)
- A `pnpm install` or `pnpm build` step hit a package conflict

---

## Manually Tracking Progress

You can always edit `IMPLEMENTATION-PLAN.md` directly:

```markdown
### Step 3 — MDX Pipeline
**Status:** ✅ Done        ← Mark as done if you implemented it manually
```

The skill reads statuses on every invocation — manual edits are respected immediately.

To **skip a step** entirely, mark it `✅ Done` without the skill having implemented it. The skill will treat it as complete and move on.

To **re-run a completed step** (e.g., if requirements changed), change its status back to `⬜ Not Started`. The skill will re-implement it on the next invocation.

---

## Adapting the Plan for Different Project Types

The iterate skill works with any `IMPLEMENTATION-PLAN.md` that follows this structure:

```markdown
### Step N — Step Name
**Status:** ⬜ Not Started
**Complexity:** S|M|L|XL
**Dependencies:** Step N-1     ← Optional; omit if no dependencies
**What:** Description of what to build.

**Acceptance criteria:**
- Runnable check: `pnpm build` succeeds
- File check: `src/config.ts` exists with a `theme` export
- Visual check: Dark mode renders correctly (manual verification)
```

**Runnable checks** (commands in backticks) are executed automatically. **File checks** and **visual checks** are verified by inspection or flagged for manual review.

For projects not using pnpm/Next.js, replace the check commands with whatever is appropriate (`npm test`, `cargo build`, `pytest`, etc.). The skill runs whatever commands appear in backticks in the acceptance criteria.

---

## The Full Pattern at a Glance

| Step | What happens | Who does it |
|------|-------------|-------------|
| Generate docs | Virtual team doc generator creates all role docs | You (run the prompt) |
| Install skill | Copy `.claude/skills/iterate/` to new project | You (one-time per project) |
| Configure | Edit AUTONOMY and STEPS_PER_RUN in SKILL.md | You (one-time per project) |
| Invoke | "Use the iterate skill" | You (once per iteration) |
| Implement | Find next step, build it, run checks | Claude Code |
| Review (if REVIEW mode) | Look at the diff, commit if satisfied | You |
| Repeat | Until all steps are ✅ Done | You + Claude Code |

---

## This Project (claude-docs)

The iterate skill is already installed at `.claude/skills/iterate/SKILL.md` and configured to read `docs/engineering/IMPLEMENTATION-PLAN.md`. All 10 steps are `⬜ Not Started`.

To begin building the docs site, open Claude Code in this project and say:

```
Use the iterate skill.
```

Step 1 (Project Scaffold) will be implemented first, since it has no dependencies.
