# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `templates/client-engagement/.claude/settings.json`: `permissions` `deny` and `ask` rules for MCP
  tools that send, create, update or delete, for both the template server names and the names in
  `mcp/*.json`; `scripts/run.sh` and `scripts/sessions.sh` pass it with `--settings`, because
  `--add-dir` does not load permission rules, and stop with an error if the file is missing
  ([#40](https://github.com/qte77/office-forge-orchestrator/issues/40))
- `make setup`: the entry point the polyforge host runs on every attach. It runs `generate_tasks`
  only; opening the workspace (`start_workspace`) stays manual (`make setup_all`)
- `.github/dependabot.yml`: monthly Dependabot version updates for GitHub Actions (one grouped PR)
  with a 7-day cooldown. The `qte77/.github` `lint-md-links.yml` pin is listed in `cooldown.exclude`
  so a new qte77/.github Release does not hold that bump back
- Claude Code `.claude/settings.json` with `env` only: `BASH_MAX_OUTPUT_LENGTH`
  `15000` and `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` `50`
  ([docs](https://code.claude.com/docs/en/env-vars))
- `docs/codespaces.md`: devcontainer lifecycle, rebuild, management and ports
  sections ([#25](https://github.com/qte77/office-forge-orchestrator/issues/25))

### Changed

- `.claude/settings.json` no longer sets `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`:
  with the user-level `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` it made
  compaction fire at about 100K tokens
- `docs/codespaces.md` now describes running inside the polyforge-orchestrator host Codespace and
  links to polyforge's `docs/codespaces.md` for lifecycle, rebuild, management, ports and token
  precedence, instead of repeating them for a devcontainer this repo no longer has

### Removed

- `.devcontainer/`: setup now runs from the polyforge-orchestrator host devcontainer through
  `make setup`. A Codespace opened on this repo alone uses GitHub's default image and runs no
  setup; run `make setup` (or `make setup_all`) by hand there

### Fixed

- `Makefile`: recipes run with `.SHELLFLAGS := -ec`. Under `.ONESHELL` make checked only a recipe's last
  command, so an earlier failure went unnoticed; now the first failing command stops the recipe
  (qte77/qte77#262). `setup_gh_auth` keeps going when gh is installed but not logged in (`gh auth
  setup-git` exits 1 then): it prints a skip notice and still writes the two signing settings, as before
- `templates/README.md` listed `quarterly-close/` and `hiring-pipeline/` as available and showed a
  `cp` of `quarterly-close/`, but neither folder exists. They now sit in a separate planned table that
  links #7 and #8, and the `cp` example is gone.
- Markdown: the 10 code fences without a language (skill I/O layouts, the client-engagement tree and
  `/loop` examples) are tagged `text`, so markdownlint MD040 passes under the recursive
  `lint-md-links` lint.
