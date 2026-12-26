# Project Templates

Scaffold new office projects with pre-configured structure, skills, and MCP servers.

## Usage

```bash
# Create a new client engagement project
cp -r templates/client-engagement/ ~/office/client-acme/
```

`cp -r templates/<name>/ <new-path>` also copies hidden files, so `.mcp.json` and `.claude/` come
along. Do not use `cp -r templates/<name>/* <new-path>`: the `*` skips hidden files and leaves out
the permission rules.

Then add the new project path to `config/projects.conf`.

## Available Templates

| Template | Contents | Use Case |
|----------|----------|----------|
| `client-engagement/` | Contracts, invoices, correspondence, reports + CRM/accounting/documents MCP + AGENTS.md | New client projects |

Planned, not in the repo yet:

| Template | Planned contents | Use Case | Issue |
|----------|------------------|----------|-------|
| `quarterly-close/` | Financial folders + accounting MCP + report skill | Recurring financial close | [#7](https://github.com/qte77/office-forge-orchestrator/issues/7) |
| `hiring-pipeline/` | Candidates, offers, onboarding folders + HR skill | Open positions | [#8](https://github.com/qte77/office-forge-orchestrator/issues/8) |

## client-engagement

Includes pre-configured `/loop` patterns for recurring client tasks:

```text
/loop 30m check invoices/ for new files and update payment log
/loop 1h scan correspondence/ for unresolved action items
/loop 4h draft weekly status report for client
```

### Permission rules for MCP tools

`client-engagement/.claude/settings.json` guards MCP tools that send, create, update or delete.
The file allows nothing: it only adds `deny` and `ask` rules, and tools no rule matches follow the
session's permission mode. Servers covered by a whole-server rule prompt on reads too (see the table
in [mcp/README.md](../mcp/README.md#permission-rules)).

- `deny`: the Stripe `send_money`, `transfer_money` and `convert_currency` tools, record deletion
  (QuickBooks `delete_entity`, Xero `delete-*`) and sending mail through `google-workspace` (tool
  names containing `send`, `reply` or `forward`). Rules are checked in the order deny, ask, allow.
- `ask`: all other writes, including money-related ones: refunds and payments through
  `stripe_api_write`, QuickBooks `create_transfer` and `create_bill_payment`, Xero `create-payment`,
  and Drive sharing on `google-workspace` (covered only by its whole-server ask). An `ask` call
  prompts in an interactive session and is denied in a headless run
  (`--permission-prompts none`), because nobody can answer.
- Server names: the template's `.mcp.json` names (`crm`, `accounting`, `documents`) and the names in
  `mcp/*.json` (`stripe`, `xero`, `quickbooks`, `freshbooks`, `hubspot`, `salesforce`,
  `google-workspace`) are both covered. Rules for the template names are whole-server rules. Rename
  a server and its rules stop matching, so change both together.
- Document servers (`documents`, `office-word`, `excel`, `doccreator`) only edit local files and
  are not guarded.

Limits: these rules are a guard rail, not a security boundary.

- Only the servers named above are covered. Tools on other servers, and Bash calls to the same APIs,
  are not matched.
- A `PermissionRequest` hook or similar automation can approve an `ask` call.
- In `bypassPermissions` mode, tools that no rule matches run without asking, Bash included. In
  `auto` mode a classifier decides in place of a prompt. `deny` rules still block in every mode, and
  `ask` rules still deny in headless runs.
- Tool names change between server versions; check the rules against a running server's tool list
  after an upgrade.

`scripts/run.sh` and `scripts/sessions.sh` pass this file with `--settings`, because Claude Code
does not read permission rules from an `--add-dir` folder. A client project made without the
template is covered when started through those scripts. For `mcp/*.json` servers, see
[mcp/README.md](../mcp/README.md#permission-rules).

See [client-engagement/README.md](client-engagement/README.md) for full setup instructions.
