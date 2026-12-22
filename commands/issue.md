---
description: Start work on a Linear issue (branch, mark started, investigate, implement)
---
Starting Linear issue **$1**.

Working tree before starting:
!`git status --short --branch`

Branch + status (ran `linear issue start $1`):
!`linear issue start $1 2>&1`

The issue (comments included; resolved threads hidden):
!`linear issue view $1 --no-pager --no-download 2>&1`

Do these in order:

1. **Sanity check.** If `linear issue start` errored, or the working tree above had uncommitted changes, stop and tell me. Don't stash, reset, or discard anything.

2. **Read the whole issue.** If it references other issues, or the description leaves you without enough context, use the `linear` CLI (see the linear-cli skill) to read related issues, and `linear issue comment list $1` for the full comment threads.

3. **Investigate.** Find the relevant code. Reproduce the bug from the report if you can, or explain why you can't.

4. **Implement.** Make the fix or feature directly. Don't wait for my approval. Follow the repo's AGENTS.md (tests, analyze, commit prefix, etc.).

5. **Report.** Summarize: what was wrong, root cause with file and line references, what you changed, how you verified it, and any open questions.

Only stop and ask first if the issue is too vague to act on. In that case say what's missing and draft a comment I could post asking the reporter.
