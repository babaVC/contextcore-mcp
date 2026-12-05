# Which editor?

This repo serves **four install paths**. Pick the row that matches yours.

| Editor | Install | Initialize | Playbook |
|--------|---------|------------|----------|
| **Cursor** | **Plugin** — MCP + skill + `/contextcore-init` | Type `/contextcore-init` | Bundled `skills/contextcore/SKILL.md` |
| **Claude Code** | **Plugin** — MCP + skill + init (same repo) | `/contextcore:contextcore-init` or paste first prompt | Bundled skill + `read_skill` slug `contextcore` |
| **Claude Desktop (chat)** | **Custom Connector** — paste MCP URL | Paste first prompt | Over MCP: `read_skill` slug `contextcore` |
| **Other MCP clients** | Remote URL or stdio npm (see README) | Paste first prompt | Over MCP: `read_skill` slug `contextcore` |
| **Terminal / CI** | [`contextcore-cli`](https://www.npmjs.com/package/contextcore-cli) | `contextcore` commands | N/A |

**MCP endpoint (all remote paths):** `https://cloud.contextcore.md/mcp`

## Cursor — full plugin

**Customize → search ContextCore → Install.** Enable the **contextcore** MCP (OAuth). Skip **contextcore-stdio** unless you configured a PAT in Plugins → Configure.

OAuth runs on the **first MCP call**, not at install. If MCP times out with no browser login, update the plugin to **v1.0.1+** (fixes an unresolved `${CONTEXTCORE_MCP_URL}` placeholder in older builds) or use Account **Add MCP only**.

**PAT / stdio fallback** — add manually in Customize → MCPs if needed:

```json
{
  "command": "npx",
  "args": ["-y", "contextcore-mcp@0.1.0"],
  "env": { "CONTEXTCORE_TOKEN": "YOUR_TOKEN" }
}
```

Also on [Cursor Directory](https://cursor.directory/plugins/contextcore).

## Claude Code — plugin (recommended)

```bash
claude plugin marketplace add babaVC/contextcore-mcp
claude plugin install contextcore@contextcore-mcp
```

Bundled: remote MCP (OAuth), `skills/contextcore/SKILL.md`, init command. Invoke **`/contextcore:contextcore-init`** or paste **`Set up ContextCore and initialize it.`**

**MCP-only fallback** (no plugin bundle):

```bash
claude mcp add --transport http contextcore https://cloud.contextcore.md/mcp
```

Submit listing: [Claude plugin directory](https://clau.de/plugin-directory-submission) — see [SUBMISSION.md](./SUBMISSION.md).

## Claude Desktop (chat) — Custom Connector

1. **Customize → Connectors → Add custom connector**
2. URL: `https://cloud.contextcore.md/mcp`
3. Enable connector in a chat → browser OAuth on first use
4. Paste: `Set up ContextCore and initialize it.`

Syncs across Claude Desktop and claude.ai when signed in.

## Claude Desktop — Extensions

Not a supported path. Anthropic **deprecated desktop-extension (MCPB) listings**, and the
directory no longer accepts local MCP servers packaged that way. Use **Custom Connectors**
above — same gateway, no local bridge process.

## Other editors

**Remote HTTP (OAuth when supported):**

```json
{
  "mcpServers": {
    "contextcore": {
      "url": "https://cloud.contextcore.md/mcp"
    }
  }
}
```

**Stdio-only clients** — `npx contextcore-mcp@0.1.0` with a PAT from ContextCore **Account → Integrations → Advanced**.

## Agent pack — Butler and Housekeeper

ContextCore runs no model for you. Two subagents in your own harness do the work:

- **contextcore-housekeeper** — answers the question queue, distills answers, refines pieces, reviews the stale sections you own. Commands: `/contextcore-queue`, `/contextcore-review`.
- **contextcore-butler** — checks commits against the Core, opens conflicts and closes the ones the code has settled. Command: `/contextcore-drift`.

| Harness | Agents | Commands | Routines |
|---------|--------|----------|----------|
| **Claude Code** | `agents/` (plugin) | `commands/` (plugin) | [ROUTINES.md](./ROUTINES.md#claude-code) |
| **Cursor** | `agents/` (plugin) | `commands/` (plugin) | [ROUTINES.md](./ROUTINES.md#cursor) |
| **Codex** | `codex/agents/*.toml` | `codex/skills/` | `codex/contextcore-routines.yml` — see [codex/README.md](./codex/README.md) |
| **Other** | paste `agents/*.md` | — | cron lines in [ROUTINES.md](./ROUTINES.md#any-other-harness) |

Generated from `src/constants/mcpAgentPack.js` in context-os by `npm run sync:cursor-plugin`; don't edit them here.

## Same gateway for everyone

All paths hit **`https://cloud.contextcore.md/mcp`** (or your on-prem URL). Federation, review gates, and OAuth are server-side.

## MCP config files in this repo

| File | Used by |
|------|---------|
| `mcp.json` | Cursor plugin (pinned in `.cursor-plugin/plugin.json`) |
| `.mcp.json` | Claude Code plugin (pinned in `.claude-plugin/plugin.json`) |

Do not diverge URLs between the two without updating both.
