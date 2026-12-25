---
name: batch-linear-tickets
description: Use when tackling 2 or more independent Linear tickets in parallel with subagents, before dispatching subagents or opening PRs.
---

# Batch Linear Tickets

## Overview

Subagents build in isolated worktrees and **never push or open PRs**. The orchestrator integrates completed ticket branches onto one batch branch per merge lane, verifies once, and opens one PR per lane. This eliminates O(N²) CI wait times and rebase cascades while keeping atomic per-ticket commits (`<ID>: ...`).

## When to Use

- 2+ well-defined, mostly independent Linear tickets worked in parallel (cap at ~4–6 per batch).
- **Do NOT batch:** single tickets, high-risk core architecture refactors, or tickets needing heavy design discussion — give those a solo PR.

## Workflow

### 1. Dispatch Subagents (Build Only — No Push, No PR)

For each ticket:
- Create an isolated git worktree off the repo's integration base (e.g. `develop`).
- Tell the subagent explicitly:
  1. Create the ticket branch via `linear issue start <ID>`.
  2. Implement, commit with `<ID>: <message>`, run codegen if needed, lint once at the end, and run **only the tests for what they changed** (the touched files' tests, plus tests and goldens of screens that use them). Never the full suite.
  3. **STOP before `git push` or creating a PR.**
  4. Report back: branch name, worktree path, short summary, manual test steps, and whether any human-review-gated files (e.g. golden PNGs) changed.

### 2. Split Into Merge Lanes

Before integrating, separate tickets by merge gate so human review never blocks auto-mergeable work:

| Lane | Tickets | Branch | Merge Policy |
|------|---------|--------|--------------|
| **Auto-merge** | No human-review gate (no golden PNGs, no design sign-off) | `batch/<YYYY-MM-DD>-auto` | Auto-merge once CI is green |
| **Review** | Touches golden PNGs or needs human visual/design approval | `batch/<YYYY-MM-DD>-review` (or solo PR if unrelated) | Hold for human approval |

### 3. Integrate Sequentially

For each lane:
1. Checkout a fresh batch branch from the latest base branch (`git checkout -b batch/<date>-<lane> origin/<base>`).
2. Integrate each ticket branch's commits onto the batch branch with `git cherry-pick <base>..<ticket-branch>` (or rebase onto batch tip).
3. Resolve any cross-ticket conflicts once in the orchestrator.
4. **Never squash across tickets** — preserve individual `<ID>: ...` commits so Linear links every issue and history stays atomic.

### 4. Verify Once & Open 1 PR per Lane

1. On the integrated batch tip, run codegen and static analysis **once** (a pre-push hook that does this counts), plus the tests where tickets overlap. Leave the full suite to CI if CI runs it on every PR; otherwise run it once here. Never merge before it is green.
2. Push the batch branch and open **one PR** targeting the repo's base branch.
3. In the PR description:
   - List all included tickets (`Closes ID-1, Closes ID-2, ...`).
   - Group "Manual test" steps by ticket ID.
   - For the review lane, list every changed golden/review file and why.
4. Merge with rebase/fast-forward (`--style rebase` where required) so each `<ID>: ...` commit lands intact.

### 5. Cleanup

After a batch PR merges:
1. Update the base branch (`git checkout <base> && git pull`).
2. Remove all integrated ticket worktrees and delete local ticket + batch branches (`git branch -D ...`).
3. Leave Linear issues in Started until the user confirms and asks to close them.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Letting subagents open individual PRs | Subagents stop after local commit + tests; orchestrator owns push and PR |
| Subagents running the full test suite | They test only what they changed; the full suite runs once, on the integrated branch |
| Mixing golden-PNG tickets with non-golden tickets | Split into Auto-merge lane vs Review lane |
| Squashing the whole batch into one commit | Preserve per-ticket `<ID>: ...` commits and rebase-merge |
| Dropping a broken ticket by closing the whole batch | Remove only that ticket's commits (`git rebase --onto`) and re-verify |
