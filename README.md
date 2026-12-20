# CleverQA MCP server

Uptime, cron and crash monitoring you set up by telling your AI assistant what to watch.

[CleverQA](https://cleverqa.com) checks your sites, APIs and scheduled jobs from outside and alerts you when something fails. This is its hosted MCP server: connect Claude, Cursor or any MCP client, say what to monitor, and the assistant plans the monitors, shows you the plan, and creates them once you agree.

- **Server URL:** `https://mcp.cleverqa.com/mcp`
- **Transport:** Streamable HTTP (remote, nothing to install)
- **Sign-in:** OAuth. You sign in to CleverQA in your browser, pick a workspace and approve.
- **Account:** the Free plan is enough to start: 5 monitors, no card. [Start free](https://cleverqa.com)

Full setup guide: <https://cleverqa.com/ai>

## Connect

### Claude Code

```bash
claude mcp add --transport http cleverqa https://mcp.cleverqa.com/mcp
```

Then run `/mcp`, select `cleverqa` and choose **Authenticate**.

### Cursor

Add the server to `~/.cursor/mcp.json` (or copy [`.mcp.json`](.mcp.json) from this repository into your project):

```json
{
  "mcpServers": {
    "cleverqa": {
      "url": "https://mcp.cleverqa.com/mcp"
    }
  }
}
```

Cursor asks you to sign in the first time it uses the server.

### Claude (claude.ai and Claude Desktop)

Go to **Customize → Connectors**, add a custom connector, and paste `https://mcp.cleverqa.com/mcp`. On Team and Enterprise plans an Owner adds it first.

### Other clients

Any client that supports remote MCP over Streamable HTTP with OAuth works with the same URL.

You can disconnect at any time in CleverQA under **Settings → Connected AI tools**.

## What you can ask

- "Add an uptime monitor for https://example.com and tell me if it goes down."
- "Which incidents are open in my workspace right now?"
- "Show me my latest defect and its likely cause."
- "What is the quality score of my last release?"
- "Give me the heartbeat URL for my nightly backup job and show me how to wire it in."

## Tools

| Tool | What it does | Writes? |
| --- | --- | --- |
| `get_workspace` | Workspace name, plan, plan limits, current usage and projects. | No |
| `list_services` | The monitors in the workspace, with type, status and last check. | No |
| `list_incidents` | Open incidents, plus those resolved recently (last 24 hours by default). | No |
| `list_defects` | Defects, newest first, with status, severity and source. | No |
| `get_defect` | One defect: evidence, linked tracker issue, and its root-cause analysis if one exists. | No |
| `get_release_score` | The 0-100 Quality Score of a release, with a ship / caution / hold recommendation. Essentials plan and above. | No |
| `get_wiring` | Heartbeat and custom-alert URLs with code snippets for your jobs. | No |
| `plan_monitors` | Dry run: checks a monitoring spec against your plan and returns what would be created. Writes nothing. | No |
| `apply_monitors` | Creates the monitors from a plan you approved. It only creates; it never updates, pauses or deletes. | Yes |
| `analyze_defect` | Requests a fresh AI root-cause analysis of one defect. Uses one analysis from the monthly quota and needs the admin role. | Yes |

## How adding monitors works

1. The assistant reads your plan limits with `get_workspace`.
2. It drafts a `cleverqa-monitors.json` spec and runs `plan_monitors`, which is a dry run.
3. You see the plan: what will be created, skipped or rejected.
4. Only after you say yes does it call `apply_monitors`.
5. For heartbeats and custom alerts, `get_wiring` returns the URLs to put in your jobs.

The spec format is documented at <https://cleverqa.com/ai>.

## Keep these safe

- **Heartbeat and alert URLs are secrets.** Anyone holding one can send heartbeats or fire alerts. Store each in an environment variable and never commit it.
- **Never put credentials in a monitoring spec.** Checks are credential-free and run against production addresses only.

## Support

- Documentation: <https://cleverqa.com/ai>
- Email: chaim@cleverqa.com


[![M8ven Score](https://m8ven.ai/badge/mcp/clementina-enterprises-cleverqa-mcp-nx3jwx?v=5af060e8b3564ba3b1d244c947e8ec2d)](https://m8ven.ai/mcp/clementina-enterprises-cleverqa-mcp-nx3jwx?s=readme)

CleverQA is a product of Clementina Enterprises, LLC.
