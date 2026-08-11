# Decisions

Cross-cutting engineering decisions and directives that aren't tied to one file or area, so a
comment alone wouldn't surface them. A decision local to one file/plugin/skill belongs as a
comment there instead, explaining why.

Append new entries at the top and date them. Don't edit past entries except to mark them
superseded (and say by what).

## 2026-08-11 - Ambient conventions use `@import` with a written GitHub-link fallback alongside it

Skills load on-demand by relevance matching, not unconditionally like `AGENTS.md`/`CLAUDE.md`
— fine for task-triggered behaviour (e.g. reviewing a PR) but not a safe home for rules that
must apply to every interaction (Australian English, no em dash, CLA disclosure, non-partisan
tone). Those need something read every session regardless of task. `@import` fits: it's
resolved mechanically by Claude Code at session start, before the model sees the prompt, so
unlike a written "go read this file" instruction it doesn't depend on the model noticing and
choosing to act on it. Consuming repos' `AGENTS.md` has an
`@../agent-skills/AGENTS-OPENAUSTRALIA-WIDE.md` line directly, with a plain-text note
immediately after it ("if nothing resolved above this line... read it from GitHub instead:
<url>, or ask") for the case the import target doesn't exist.

Confirmed safe for the case that matters today: the file exists, `@import` reads it fresh
every session, one-time per-project approval dialog on first use. Still genuinely unverified:
what happens when the import target is *missing* (a teammate or headless session without the
`../agent-skills` clone) — could be a clean no-op (the fallback note then does its job) or
could break parsing of the whole file. Judged an acceptable bet because it only bites a
hypothetical clone-less session, not today's actual usage, and is cheap to detect (the next
session in an affected repo would visibly misbehave) and cheap to revert (drop the `@import`
line back to a written instruction) if it ever does.

Not yet done: nobody has actually tested what `@import` does against a missing target path.

## 2026-08-11 - `AGENTS-OPENAUSTRALIA-WIDE.md` name deliberately avoids `AGENTS-OPENAUSTRALIA.md`

There's a real GitHub repo literally named `openaustralia` in the org. Dropping the `-WIDE`
suffix would make the shared-conventions file's name read as "the AGENTS.md for that specific
repo" rather than "applies org-wide." Repos outside the `openaustralia` org (e.g. a future
`planningalerts-scrapers` equivalent) get their own differently-named file, not a variant of
this one.

## 2026-08-11 - Org-wide AI conventions split from repo-specific ones; repos reference rather than duplicate

`AGENTS-OPENAUSTRALIA-WIDE.md` holds the conventions identical across every OAF repo
(communication style, commit/PR workflow, CLA disclosure, accuracy/privacy). Each repo's own
`AGENTS.md` keeps only what's actually specific to that repo (architecture, domain knowledge,
repo-specific process notes) and points here for the rest, instead of restating it — restating
was the previous approach and was already drifting between repos before this file existed.

## 2026-08-11 - `REVIEW.md` is Claude Code's built-in `/code-review` customisation file, not agent-process guidance

Confirmed against official docs: the built-in `/code-review` command reads a repo's `REVIEW.md`
to customise its own rules/severity/skip-list for code-*quality* review. That's a different job
from `AGENTS.md` (agent behaviour/process conventions) or this repo's
`AGENTS-OPENAUSTRALIA-WIDE.md` (the org-wide version of the same). If a consuming repo adds a
`REVIEW.md` later, it's for tuning code-review priorities, not a second place to restate
conventions.

## 2026-08-11 - Plugin manifests omit the `version` field

Semver on every `plugin.json` would need a bump-and-tag discipline a small team doesn't have
capacity for. Omitting `version` means Claude Code treats the marketplace as a rolling
snapshot: push a change, teammates run `/plugin marketplace update oaf-agent-skills`, and they
get the latest on their next session. Revisit only if we ever need to pin a repo to a specific
known-good version of a skill.

## 2026-08-11 - Marketplace distribution, not loose `SKILL.md` files

Considered publishing loose `SKILL.md` files for people to copy or symlink into each repo's
`.claude/skills/`. Rejected: it multiplies maintenance (one copy per repo per teammate) and
doesn't survive a repo losing its local clone. The Claude Code plugin marketplace format
(`/plugin marketplace add`, `/plugin install`) installs once per teammate and works across
every repo they touch afterwards, at the cost of the one-time `.claude-plugin/` scaffolding
here.

## 2026-08-11 - Temporarily hosted at `ianheggie-oaf/agent-skills`, not `openaustralia/agent-skills`

`ianheggie-oaf` lacks permission to create repos directly under the `openaustralia` GitHub org.
Every reference to this repo elsewhere (other repos' `AGENTS.md`, install commands here)
currently points at the personal-account URL and marketplace name `oaf-agent-skills`; update
all of them together once the repo transfers to the org, don't let them drift to two different
states.
