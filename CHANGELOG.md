# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- `.github/dependabot.yml`: weekly Dependabot version updates for GitHub Actions (one grouped PR)
  with a 7-day cooldown. The `qte77/.github` `lint-md-links.yml` pin is listed in `cooldown.exclude`
  so a new qte77/.github Release does not hold that bump back
- Claude Code `.claude/settings.json` with `env` only: `BASH_MAX_OUTPUT_LENGTH`
  `15000` and `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` `50`
  ([docs](https://code.claude.com/docs/en/env-vars))
- `docs/codespaces.md`: devcontainer lifecycle, rebuild, management and ports
  sections ([#25](https://github.com/qte77/office-forge-orchestrator/issues/25))

### Fixed

- Markdown: the 10 code fences without a language (skill I/O layouts, the client-engagement tree and
  `/loop` examples) are tagged `text`, so markdownlint MD040 passes under the recursive
  `lint-md-links` lint.
