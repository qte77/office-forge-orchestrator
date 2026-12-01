# Codespaces

This repo has no devcontainer of its own. It runs inside the
polyforge-orchestrator host Codespace, which lists it in its
`config/repos.conf`, clones it, and runs `make setup` here on every
attach. Lifecycle, rebuild, management, ports, secrets and token
precedence (including the `GH_PAT` convention and the escape hatch for
dropping env tokens) are documented once, in polyforge's
[`docs/codespaces.md`](https://github.com/qte77/polyforge-orchestrator/blob/main/docs/codespaces.md).

## What `make setup` does here

`make setup` runs `generate_tasks`, which writes `workspace.code-workspace`
(gitignored) from `config/projects.conf`. It needs `jq` on the path. It
does not open the workspace: `make setup_all` runs `generate_tasks` and
then `start_workspace` (`code -r workspace.code-workspace` when the
`code` CLI is on the path), by hand. If `make setup` fails, the host's
setup prints a warning and carries on with the other repos.

## Standalone Codespace

A Codespace opened on this repo alone uses GitHub's default image and
runs no setup. Run `make setup` (or `make setup_all`) by hand there.

## Tokens

The host forwards `GH_PAT` from your local environment through its
`containerEnv`. It does not set `GH_TOKEN` or `GITHUB_TOKEN` from it.
See polyforge's `docs/codespaces.md` for which token wins when several
are set.

## See also

- [`docs/pat-scoping.md`](pat-scoping.md): fine-grained PAT scopes,
  branch protection, push-protection checklist
- `qte77/qte77/docs/gpg-signing.md`: signed-commit policy that pairs
  with the PAT-scoping branch-protection rule

## Not yet documented

- Credentials for the business APIs used by the MCP servers (the env
  vars referenced by `mcp/*.json`: Stripe, HubSpot, Xero, QuickBooks,
  FreshBooks, Google Workspace, Composio)
