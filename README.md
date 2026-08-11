# agent-skills

Shared AI coding-agent skills and cross-repo conventions for OpenAustralia Foundation.

## Bootstrapping AGENTS.md in a new repo

Install the official plugin:

```
/plugin install claude-md-management@claude-plugins-official
```

Then a prompt along these lines works well (a teammate's suggested version, quoted directly):

> Use the /claude-md-management:revise-claude-md and /init skills to create an AGENTS.md file
> in this repository. This file should refer to the org level .github repo for contributing
> guidelines/templates. Once you have created the AGENTS.md file, create a Claude and Copilot
> file that points to the AGENTS.md file.

After that, point the new `AGENTS.md` at this repo's shared conventions instead of letting it
restate everything locally: add the `@import` block described in
[AGENTS-OPENAUSTRALIA-WIDE.md](AGENTS-OPENAUSTRALIA-WIDE.md), and see `righttoknow`'s
`AGENTS.md` for a worked example of the split between repo-specific and org-wide content.

## Installing this repo's own skills

```
/plugin marketplace add ianheggie-oaf/agent-skills
/plugin install pr-review@oaf-agent-skills
/plugin install issue-draft@oaf-agent-skills
```

Run `/plugin marketplace update oaf-agent-skills` after we push changes, to pick them up.

## What's here

- **`AGENTS-OPENAUSTRALIA-WIDE.md`** — org-wide AI-collaboration conventions (communication
  style, commit/PR workflow, CLA disclosure, accuracy/privacy), imported directly by
  consuming repos' own `AGENTS.md`.
- **`plugins/pr-review/`** — reviews a PR against OAF's process/compliance conventions (draft
  state, assignee, CLA disclosure, template compliance, and consistency with the target
  repo's `AGENTS.md`) alongside whatever code-quality review tooling you're already using.
- **`plugins/issue-draft/`** — drafts a GitHub issue title/body from the org's issue
  templates for a human to file. Never files it directly — GitHub issues have no draft state.

## Status

Currently hosted here at `ianheggie-oaf/agent-skills` rather than under the `openaustralia`
org — the account setting this up doesn't have permission to create repos directly under the
org. Treat this as a personal working collection of pointers and adjustments for now; once
the pattern's proven out across a few repos, it'll be proposed for adoption as a proper org
repo. See [docs/DECISIONS.md](docs/DECISIONS.md) for the reasoning behind that and other
cross-cutting calls made along the way.

## Contributing

Early days — the goal is a small set of skills the team actually agrees with, not a big
library nobody reviewed. Propose a new skill or a change via PR (draft, as usual). See
[AGENTS.md](AGENTS.md) for how AI agents should work in this repo specifically.
