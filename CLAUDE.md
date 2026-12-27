# Claude instructions

@AGENTS.md

`AGENTS.md` above is the main rule file. This file adds only what is specific to Claude.

## Project

rahidulislam.dev is a bilingual (English and Bengali) portfolio site with one owner.
It uses Django, HTMX and server-rendered templates. SQLite is the production database.

- App ownership and dependencies: `docs/ARCHITECTURE.md`
- Current state: `docs/status.md`
- Next tasks: `docs/06-plan.md`
- Accepted exceptions and decisions: `docs/decisions.md`

## Working rules

- Claude task branches are named `claude/<type>-<name>` and start from the latest `dev`.
  Create them with `git switch -c`, not with `scripts/git-deliver.py --start`, because that
  command always creates a `codex/` branch. This replaces the `--start` step in `AGENTS.md`
  for Claude only.
- The owner merges. Do not merge, promote or deploy without an explicit request.
- Update `docs/status.md` and `docs/06-plan.md` in the pull request that changes them.
- Do not invent project facts, client names or results for portfolio content.

## Checks before a pull request

```bash
npm run check
python scripts/check_dashboard_assets.py
python scripts/check_backend.py
```
