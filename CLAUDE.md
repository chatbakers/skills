# Contributor conventions

Skills live in category folders under `skills/`:

- `geo/`: AI search optimization strategy, independent of the platform
- `mcp/`: workflows that call ChatBakers MCP tools
- `platform/`: guides for the ChatBakers app itself

Rules for every skill:

- Folder name, `name:` frontmatter, and README entry must match exactly (lowercase, hyphens).
- Register new skills in the root `README.md`, the category `README.md`, and `.claude-plugin/plugin.json`.
- `SKILL.md` follows the Agent Skills spec: YAML frontmatter with `name` and `description`, then instructions.
- MCP skills may only reference tools that exist on the ChatBakers MCP server. Verify against the live tool list before adding tool names.
- Never use em dashes in any file. Use commas, colons, or restructure the sentence.
- Prompt creation is billable (plan caps apply), so any skill that creates prompts must instruct the agent to confirm with the user first.
