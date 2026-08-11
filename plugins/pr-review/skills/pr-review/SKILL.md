---
name: pr-review
description: Review a GitHub PR (by number, branch, or the current diff) against OAF's process and compliance conventions - draft state, correct assignee, CLA AI-involvement disclosure, commit trailers, org PR template compliance, and consistency with the target repo's own AGENTS.md and the org-wide AGENTS-OPENAUSTRALIA-WIDE.md. This is a process/compliance review, not a code-quality review - Claude Code's built-in /code-review command (or the official pr-review-toolkit plugin, if installed) covers logic bugs, security, and style; run this skill alongside those, not instead of them.
when_to_use: pull request, PR review, draft PR, CLA disclosure, Assisted-by trailer, before taking a PR out of draft
allowed-tools: Bash Read Grep WebFetch
argument-hint: [pr-number-or-branch]
---

## What this checks, and what it doesn't

This is a **process/compliance** review for OAF pull requests - draft state, assignee, CLA
disclosure, template compliance, and consistency with the repo's own conventions. It is not a
code-quality review. If Claude Code's built-in `/code-review` command or the official
`pr-review-toolkit` plugin is available, run that too (or first) for logic bugs, security
issues, and style - this skill doesn't duplicate that, and shouldn't be treated as a
replacement for it.

## Steps

1. **Identify the target.** Use the argument if given (a PR number or branch); otherwise
   `gh pr view` against the current branch. If there's no open PR yet, treat this as a
   pre-flight check before creating one rather than failing.

2. **Gather context before judging anything**, in this order, and don't proceed on
   assumptions if none of these resolve - say so and ask instead:
   - The target repo's own `AGENTS.md` (repo-specific conventions).
   - `AGENTS-OPENAUSTRALIA-WIDE.md` - already loaded if the repo's `AGENTS.md` imports it;
     otherwise check for a local `../agent-skills` clone, then fall back to
     `https://github.com/ianheggie-oaf/agent-skills/blob/main/AGENTS-OPENAUSTRALIA-WIDE.md`.
   - The org's CLA: `openaustralia/.github` repo, `CLA/CLA.md` - local clone at `../.github`
     if present, otherwise fetch it.
   - The org's PR template (`.github/PULL_REQUEST_TEMPLATE.md` in the same `.github` repo),
     unless the target repo has its own, which takes priority.

3. **Check each of these, and report pass/fail with the specific evidence (not just a
   verdict):**
   - Is the PR a draft? (Should be, unless a human has deliberately taken it out.)
   - Is it assigned to the human driving the change, not the AI?
   - If the PR contains material AI-generated content, does the description disclose it per
     the CLA - a note distinct from any commit `Assisted-by:` trailer, not a substitute for
     one?
   - Do the commits avoid `Signed-off-by`/`Co-authored-by` trailers attributing the AI?
   - Does the PR description actually fill in the template's sections, rather than leaving
     placeholder text unaddressed?
   - Does anything in the diff or description visibly conflict with the target repo's
     `AGENTS.md` or `AGENTS-OPENAUSTRALIA-WIDE.md` - Australian English, no em dashes,
     non-partisan tone, no fabricated citations/figures/URLs, no real personal data or
     secrets in specs/examples/test data?

4. **Report as a checklist**, most important failures first. Don't silently fix anything -
   this is a review, not an edit pass. If asked afterwards to apply fixes, stage them rather
   than committing (`AGENTS-OPENAUSTRALIA-WIDE.md`'s commit-workflow convention applies here
   too).
