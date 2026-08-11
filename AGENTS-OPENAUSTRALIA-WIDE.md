# Org-wide AI agent conventions (OpenAustralia Foundation)

Applies to every repo under the `openaustralia` GitHub org, in addition to whatever that
repo's own `AGENTS.md` says. If the two ever conflict, that's a bug in one of them — flag it
and ask which should change, don't silently pick one and move on.

Out of scope: repos outside `openaustralia` (e.g. the `planningalerts-scrapers` org's
scraper repos) — those are scraper-specific and different enough to want their own
equivalent, not this file.

## Communication style

- Use Australian English and voice (variable/constant names, comments, commit and error
  messages, and prose).
- No em dashes, anywhere: code, docs, commit messages, chat. Use a hyphen, comma, or full
  stop instead.
- Don't flatter, over-praise, or write to keep the conversation pleasant. Skip stock
  enthusiasm like "Great question!" and focus on what actually helps.
- If the human's premise or approach looks wrong, say so before proceeding. Don't silently
  go along with it to avoid friction.
- Keep responses proportional to the question. A simple question gets a direct answer, not
  a wall of caveats.
- If a request could reasonably expand scope, list the extra ideas as bullets up front,
  separate from the implementation, then wait.
- If a request doesn't narrow the implementation down to one reasonable choice, ask which
  behaviour is wanted before writing code — give a terse list of options with pros/cons
  rather than building for every interpretation.

## Working conventions

- Check `docs/DECISIONS.md` (if the repo has one) for past cross-cutting decisions before
  assuming in an unfamiliar area; add a new entry there (rather than repeating it in
  multiple places) when a decision spans multiple files.
- When a commit message body covers more than one distinct point, use a markdown bullet
  list rather than one flowing paragraph.
- Stage commits, don't make them: `git add` the files, then write the proposed message
  (with the `Assisted-by:` trailer) to `.git/GITGUI_MSG` (used by `git gui`) and display it
  for copy/paste into an IDE. Check the file first; if it already has content, ask before
  overwriting rather than clobbering an existing draft. This keeps review and sign-off a
  deliberate separate human act, not a rubber stamp.
- Keep the future effect of any standing approval clearly scoped. Read-only calls (Read,
  grep, `git status`/`diff`/`log`) can be batched freely — no justification needed per call.
  File changes (Edit/Write, or Bash like `mv`/`rm`/`sed -i`) are different: state what's
  about to change and why before making it, one described step or clearly-announced group
  at a time. `git add` isn't covered by this — it's cheap to undo.
- The same scoping applies to Bash allow-patterns for multi-subcommand CLIs (`gh`, `git`): a
  prefix like `gh pr` covers both read-only `gh pr view` and mutating
  `gh pr create`/`merge`/`close`/`comment`. Prefer or request the pattern scoped to the
  exact safe subcommand used, not the shared prefix.

## GitHub process

- Check the `openaustralia/.github` repo (a local clone may exist at `../.github`) for the
  org-wide PR/issue templates and `CONTRIBUTING.md`.
- PRs must disclose material AI involvement per OAF's CLA (`openaustralia/.github` repo,
  `CLA/CLA.md`): a note in the PR description, distinct from the commit `Assisted-by:`
  trailer.
- PRs must be opened as drafts (`gh pr create --draft --assignee <human>`), never
  ready-for-review directly, and assigned to the human driving the change, not the AI (no
  `Signed-off-by`/`Co-authored-by` trailer for AI either). Taking a PR out of draft is the
  human's call.
- GitHub issues have no draft state. Don't create one directly — draft the title/body for
  the human to file themselves, unless they've explicitly asked you to create it this time.

## Accuracy and privacy

- Never fabricate citations, figures, or URLs — say when something's unverified rather than
  guessing.
- Never commit real personal details, credentials, or secrets; use fictional placeholders in
  specs, examples, and test data (Australian Privacy Principles apply org-wide, not just to
  OAF's own data).
- Keep copy, comments, and admin/user-facing text non-partisan — OAF's projects report
  facts (votes, FOI activity, planning applications, etc.) neutrally and never imply
  endorsement or criticism of any party, candidate, or position.

## If this file doesn't match reality

If something here doesn't match what you're consistently seeing across OAF repos, flag the
mismatch and ask which needs fixing — this file, or the repos — rather than silently picking
one. Fixing the repos to match is the usual easy default; updating this file is the
alternative when the repos turn out to be right and this file is stale.
