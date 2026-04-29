# Iterate — Implement the Next Step

Implement the next incomplete step from this project's implementation plan. Run acceptance criteria checks. Update the plan's status. Stop or commit based on the configured autonomy mode.

---

## CONFIG

Edit these values to control behavior before invoking the skill.

```
AUTONOMY:       REVIEW          # REVIEW | AUTO_COMMIT
STEPS_PER_RUN:  1               # 1 | ALL_SEQUENTIAL
PLAN_FILE:      docs/engineering/IMPLEMENTATION-PLAN.md
```

- **AUTONOMY: REVIEW** — Implement and run checks, then stop. Present a summary of what was done and wait for you to commit and trigger the next iteration.
- **AUTONOMY: AUTO_COMMIT** — Implement, run checks, commit with a descriptive message, and (if `STEPS_PER_RUN: ALL_SEQUENTIAL`) continue to the next step automatically.
- **STEPS_PER_RUN: 1** — Do exactly one step per invocation.
- **STEPS_PER_RUN: ALL_SEQUENTIAL** — Keep running steps in order until blocked, failed, or all complete.

---

## Instructions

When this skill is invoked, follow these steps exactly:

### 1. Read the Plan

Read the file at `PLAN_FILE`. Parse each `### Step N —` section and extract:
- Step number and name
- `**Status:**` value
- `**Dependencies:**` value (if present)
- All acceptance criteria bullet points under `**Acceptance criteria:**`
- Any `**What:**` description

### 2. Find the Next Step

Select the **first** step where ALL of the following are true:
- `Status` is `⬜ Not Started`
- All dependencies listed in `**Dependencies:**` have `Status: ✅ Done` (or there are no dependencies)

If no eligible step exists:
- If all steps are `✅ Done` → Report "All steps complete. Nothing left to implement." and stop.
- If some steps are `⏸ Blocked` and none are `⬜ Not Started` → Report which steps are blocked and what is needed to unblock them, then stop.
- If the next step's dependencies are not yet `✅ Done` → Report the dependency chain clearly and stop.

### 3. Set Status to In Progress

Before doing any work, update the step's `**Status:**` line in `PLAN_FILE`:

```
**Status:** 🔄 In Progress
```

Commit this change only if `AUTONOMY: AUTO_COMMIT`. Otherwise just write the file.

### 4. Announce What You're Doing

Print a clear one-paragraph summary:
- Which step you are implementing (number and name)
- What it produces
- What checks you'll run to verify it

### 5. Implement the Step

Use all available tools to implement the step exactly as described in `**What:**`. Follow these rules:

- Read existing files before editing them
- Follow the coding standards in `docs/engineering/CODING-STANDARDS.md` if it exists
- Follow the data model in `docs/architecture/DATA-MODEL.md` for schema decisions
- If a step requires running a shell command (like `pnpm create next-app`), run it via Bash
- If a step produces files, write them with the correct content
- Do not skip or shortcut any part of the step description

### 6. Run Acceptance Criteria Checks

For each bullet point under `**Acceptance criteria:**`:
- If it's a runnable check (e.g., `` `pnpm build` ``, `` `pnpm dev` ``, `` `pnpm test` ``), run it
- If it's a visual/structural check (e.g., "file exists", "config key is set"), verify it by reading the relevant file
- If it's a behavioral check that requires a running server, note it as "requires manual verification" and flag it in your report

If ALL runnable checks pass, proceed to step 7.

If ANY check fails:
- Update `**Status:**` to `⏸ Blocked` in `PLAN_FILE`
- Add a `**Blocked reason:**` line immediately below `**Status:**` explaining what failed
- Stop and report the failure clearly. Do not proceed to the next step.

### 7. Mark Step as Done

Update the step's `**Status:**` line in `PLAN_FILE`:

```
**Status:** ✅ Done
```

### 8. Commit or Pause

**If `AUTONOMY: REVIEW`:**
- Write the updated `PLAN_FILE` but do not `git add` or `git commit` anything
- Print a summary report (see format below)
- Stop. Wait for the user to review, commit, and invoke the skill again.

**If `AUTONOMY: AUTO_COMMIT`:**
- Stage all changed and created files: `git add -A`
- Commit with message: `feat: implement step N — {step name}`
- Print the summary report
- If `STEPS_PER_RUN: ALL_SEQUENTIAL`, loop back to step 2 and continue with the next eligible step
- If `STEPS_PER_RUN: 1`, stop after committing

### 9. Summary Report Format

Always end with this report block:

```
---
## Iterate Summary

**Step completed:** Step N — {name}
**Status:** ✅ Done

**What was built:**
- {list of files created or modified}

**Checks run:**
- ✅ {check description}
- ✅ {check description}
- ⚠️ {check requiring manual verification}

**Next step:** Step N+1 — {name} ({complexity}, depends on: {dependencies})

**To continue:** Invoke the iterate skill again.
---
```

If in `AUTO_COMMIT` mode, note the commit SHA in the summary.

---

## Blocked Step Recovery

If a step is `⏸ Blocked`, the skill will NOT attempt to re-implement it automatically. To unblock:

1. Resolve the issue described in `**Blocked reason:**`
2. Manually change the step's `**Status:**` back to `⬜ Not Started`
3. Remove the `**Blocked reason:**` line
4. Invoke the skill again

---

## Skipping a Step

To skip a step (e.g., you implemented it manually outside this workflow):

1. Open `PLAN_FILE`
2. Change the step's `**Status:**` to `✅ Done`
3. Invoke the skill — it will pick up the next eligible step

---

## Notes for the Implementer

- The skill is project-local. It reads `PLAN_FILE` relative to the working directory where Claude Code is running.
- To use this skill on a different project, copy this entire `.claude/skills/iterate/` directory to that project and update the `PLAN_FILE` path in the CONFIG block.
- The skill does not modify any file outside of the project working directory and `PLAN_FILE`.
- If a step's `**What:**` references a document (e.g., "see SYSTEM-DESIGN.md"), read that document before implementing.
