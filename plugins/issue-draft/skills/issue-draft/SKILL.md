---
name: issue-draft
description: Draft a GitHub issue (bug report or feature request) using OAF's org-level issue templates, for the human to review and file themselves. Use when asked to file, log, raise, or open a GitHub issue for an OAF repo. Never creates the issue directly - GitHub issues have no draft state, so filing one is always the human's explicit call, not a default action.
when_to_use: file an issue, bug report, feature request, log a bug, open an issue, raise a ticket
allowed-tools: Bash Read WebFetch
argument-hint: [bug|feature] short description
---

## Why this exists

GitHub issues have no draft state, unlike PRs. Per `AGENTS-OPENAUSTRALIA-WIDE.md`, don't
create one directly - draft the title/body for the human to file themselves, unless they've
explicitly asked you to create it this time. This skill produces that draft against the
org's actual templates, rather than a generic ad-hoc bug report.

## Steps

1. **Find the applicable template.** Check the target repo first - a repo-local
   `.github/ISSUE_TEMPLATE/bug_report.md` or `feature_request.md` overrides the org default.
   Otherwise use the org one: `openaustralia/.github` repo,
   `.github/ISSUE_TEMPLATE/bug_report.md` or `feature_request.md` - local clone at
   `../.github` if present, otherwise fetch it. If neither exists, say so rather than
   inventing a template structure.

2. **Fill in the template's actual sections** from what's actually known about the problem
   or request. Don't leave placeholder text unaddressed, and don't fabricate details that
   aren't known (reproduction steps, version numbers, expected/actual behaviour) - ask for
   anything essential that's missing rather than guessing at it.

3. **Present the result as a copy-pasteable title + body**, and say how to file it
   (`gh issue create --repo <owner>/<repo> --title "..." --body "..."`, or the GitHub UI).
   Don't run the create command yourself unless explicitly asked to file it this time.
