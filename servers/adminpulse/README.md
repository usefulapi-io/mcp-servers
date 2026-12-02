# AdminPulse MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by AdminPulse.

Use your [AdminPulse](https://adminpulse.be) account from Claude, Cursor, or any MCP client. It reads relations, invoices, tasks, interactions, registrations and documents, and it can create a task, update a task status and log an interaction. Hosted, no local install: connect with your own credentials.

**Live endpoint:** `https://adminpulse.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://adminpulse.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http adminpulse https://adminpulse.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=adminpulse&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fadminpulse.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "adminpulse": {
      "url": "https://adminpulse.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your AdminPulse credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/adminpulse/

<!-- connect:end (generated above, edit below) -->

On first connect you provide an **AdminPulse API key** (in AdminPulse under My profile, Access tokens; only an administrator can create one). The server validates it and stores it per user. No keys go in config files.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `adminpulse_get_current_user` | read | Get the connected user |
| `adminpulse_list_companies` | read | List companies |
| `adminpulse_search_relations` | read | Search relations |
| `adminpulse_get_relation` | read | Get a relation |
| `adminpulse_find_relations_by_name` | read | Find relations by name |
| `adminpulse_list_invoices` | read | List invoices |
| `adminpulse_get_invoice` | read | Get an invoice |
| `adminpulse_list_tasks` | read | List tasks |
| `adminpulse_get_task` | read | Get a task |
| `adminpulse_create_task` | **write** | Create a task |
| `adminpulse_update_task_status` | **write** | Update a task status |
| `adminpulse_list_interactions` | read | List interactions |
| `adminpulse_add_interaction` | **write** | Log an interaction |
| `adminpulse_list_registrations` | read | List registrations |
| `adminpulse_create_time_registration` | **write** | Create a time registration |
| `adminpulse_list_documents` | read | List documents |
| `adminpulse_usage_status` | meta | Usage status (free-tier meter) |
| `adminpulse_request_feature` | meta | Request a missing feature |
| `adminpulse_upgrade` | meta | Upgrade to Pro or Pro+ |
| `adminpulse_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** (per user) | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** (per user) | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `adminpulse_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `adminpulse_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `adminpulse_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT — see [LICENSE](../LICENSE). Documentation only; the server is hosted.
