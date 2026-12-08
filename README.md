# BusyBee.Day MCP Plugin & Extension

Official Model Context Protocol (MCP) plugin and extension package for **[BusyBee.Day](https://busybee.day)** — connect your AI assistant or coding agent to manage tasks, projects, sprints, goals, documents, databases, habits, time tracking, and daily planning.

- **Remote MCP Endpoint:** `https://api.busybee.day/mcp` (Streamable HTTP)
- **Authentication:** OAuth 2.1 with PKCE & Dynamic Client Registration (RFC 7591 / RFC 8414 / RFC 9728) — sign in directly with your BusyBee.Day account, no API keys required.
- **Documentation:** https://busybee.day/integrations/mcp
- **Privacy Policy:** https://busybee.day/privacy
- **Terms of Service:** https://busybee.day/terms

---

## Install & Connect

### Google Antigravity
```bash
agy plugin install https://github.com/neopixel-sk/busybee-mcp
```
Or add the remote MCP server directly in `~/.gemini/config/mcp_config.json`:
```json
{
  "mcpServers": {
    "busybee": {
      "serverUrl": "https://api.busybee.day/mcp"
    }
  }
}
```

### Gemini CLI
```bash
gemini extensions install https://github.com/neopixel-sk/busybee-mcp
```
Or add the MCP server directly:
```bash
gemini mcp add --transport http busybee https://api.busybee.day/mcp
```

### Claude (Claude.ai, Claude Desktop, Claude Code)
- **Claude.ai / Claude Desktop:** Go to **Settings -> Connectors -> Add custom connector**, paste `https://api.busybee.day/mcp`, and sign in with BusyBee.Day.
- **Claude Code:**
  ```bash
  claude mcp add --transport http busybee https://api.busybee.day/mcp
  ```

### ChatGPT & OpenAI Codex
- **ChatGPT:** Enable Developer Mode / Connectors, add `https://api.busybee.day/mcp`, and sign in via OAuth.
- **Codex:** Install this repository as a Codex plugin (`.codex-plugin/plugin.json` + `.mcp.json`) or register `https://api.busybee.day/mcp` as an HTTP MCP server.

### Cursor
Add to `.cursor/mcp.json` or `~/.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "busybee": {
      "url": "https://api.busybee.day/mcp"
    }
  }
}
```

### xAI Grok / Grok Build
Add `https://api.busybee.day/mcp` as a remote Streamable HTTP MCP server, or install this plugin package (`.mcp.json` + `skills/`).

---

## Capabilities

This integration exposes 200+ BusyBee.Day MCP tools across 26 domains:
- **Tasks & Subtasks:** list, create, update, complete, bulk operations, checklists, dependencies, approvals, attachments, spotlight.
- **Projects & Sprints:** projects, sections, views, custom fields, templates, share links, sprints, project updates.
- **Day Planner & Calendar:** focus time, smart scheduling, workload balancing, calendar events, rescheduling.
- **Documents & Databases:** rich documents with versions/comments, structured databases with custom fields, views, rows, and CSV export.
- **Time Tracking & Habits:** live timer, time entries, timesheets, time reports, habit tracking.
- **Goals, Portfolios, Dashboards, Forms, Teams & Automations.**

## License

MIT License — see [LICENSE](./LICENSE).
