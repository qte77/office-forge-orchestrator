# Project Templates

Scaffold new office projects with pre-configured structure, skills, and MCP servers.

## Usage

```bash
# Create a new client engagement project
cp -r templates/client-engagement/ ~/office/client-acme/

# Create a quarterly close project
cp -r templates/quarterly-close/ ~/office/q1-2026-close/
```

`cp -r templates/<name>/ <new-path>` also copies hidden files, so `.mcp.json` and `.claude/` come
along. Do not use `cp -r templates/<name>/* <new-path>`: the `*` skips hidden files and leaves out
the permission rules.

Then add the new project path to `config/projects.conf`.

## Available Templates

| Template | Contents | Use Case |
|----------|----------|----------|
| `client-engagement/` | Contracts, invoices, correspondence, reports + CRM/accounting/documents MCP + AGENTS.md | New client projects |
| `quarterly-close/` | Financial folders + accounting MCP + report skill | Recurring financial close |
| `hiring-pipeline/` | Candidates, offers, onboarding folders + HR skill | Open positions |

## client-engagement

Includes pre-configured `/loop` patterns for recurring client tasks:

```text
/loop 30m check invoices/ for new files and update payment log
/loop 1h scan correspondence/ for unresolved action items
/loop 4h draft weekly status report for client
```

### Permission rules for MCP tools

`client-engagement/.claude/settings.json` guards MCP tools that send, create, update or delete.
Read tools stay allowed, except on servers covered by a whole-server rule (see the table in
[mcp/README.md](../mcp/README.md#permission-rules)).

- `deny`: money-moving, irreversible or outward-sharing tools (Stripe Treasury transfers, deleting
  records, sending Gmail, changing Drive sharing). Rules are checked in the order deny, ask, allow.
- `ask`: writes a person may legitimately do through the agent (create or edit invoices, journal
  entries, CRM and calendar records). In a headless run nobody can answer, so an `ask` call is
  denied.
- Server names: the template's `.mcp.json` names (`crm`, `accounting`, `documents`) and the names in
  `mcp/*.json` (`stripe`, `xero`, `quickbooks`, `freshbooks`, `hubspot`, `salesforce`,
  `google-workspace`) are both covered. Rules for the template names are whole-server rules. Rename
  a server and its rules stop matching, so change both together.
- Document servers (`documents`, `office-word`, `excel`, `doccreator`) only edit local files and
  are not guarded.

`scripts/run.sh` and `scripts/sessions.sh` pass this file with `--settings`, because Claude Code
does not read permission rules from an `--add-dir` folder. A client project made without the
template is covered when started through those scripts. For `mcp/*.json` servers, see
[mcp/README.md](../mcp/README.md#permission-rules).

See [client-engagement/README.md](client-engagement/README.md) for full setup instructions.
