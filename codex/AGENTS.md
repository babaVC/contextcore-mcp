## ContextCore

This repo's product context lives in ContextCore, read and written over the `contextcore` MCP server. Read it before answering product questions: `read_skill` slug `contextcore` is the playbook.

Agents:
- **Butler** (`contextcore-butler`, `.codex/agents/contextcore-butler.toml`): Checks your code against the context after changes. Opens and settles conflicts.
- **Housekeeper** (`contextcore-housekeeper`, `.codex/agents/contextcore-housekeeper.toml`): Answers the question queue, refines pieces, and reviews the stale sections you own.

Skills (type them in Codex):
- `$contextcore-queue`: Housekeeper answers the ContextCore question queue from the Core, the repo and you.
- `$contextcore-review`: Housekeeper reviews the stale ContextCore sections you own and marks them reviewed.
- `$contextcore-drift`: Butler checks recent commits against the ContextCore Core and opens or closes conflicts.

ContextCore runs no model for this project. These agents do the work, and every write lands as a suggestion for review.
