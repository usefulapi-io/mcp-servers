# easybill MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by easybill.

Use your [easybill](https://www.easybill.de) account from Claude, Cursor, or any MCP client. Read customers, documents, projects and time entries, and create customers, tasks or time entries. Hosted, no local install: connect with your own credentials.

**Live endpoint:** `https://easybill.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://easybill.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http easybill https://easybill.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=easybill&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Feasybill.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "easybill": {
      "url": "https://easybill.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your easybill credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/easybill/

<!-- connect:end (generated above, edit below) -->

On first connect you provide your **easybill API key** (Profile and settings → API Key in easybill; click Generate new key if none exists). The server validates it and stores it per user. No keys go in config files.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `easybill_list_customers` | read | List customers |
| `easybill_search_customers` | read | Search customers |
| `easybill_get_customer` | read | Get a customer |
| `easybill_list_customer_contacts` | read | List customer contacts |
| `easybill_list_customer_groups` | read | List customer groups |
| `easybill_list_documents` | read | List documents |
| `easybill_search_documents` | read | Search documents |
| `easybill_get_document` | read | Get a document |
| `easybill_list_document_payments` | read | List document payments |
| `easybill_list_positions` | read | List positions |
| `easybill_search_positions` | read | Search positions |
| `easybill_list_projects` | read | List projects |
| `easybill_list_tasks` | read | List tasks |
| `easybill_list_time_trackings` | read | List time trackings |
| `easybill_list_incoming_documents` | read | List incoming documents |
| `easybill_list_logins` | read | List logins |
| `easybill_create_customer` | **write** | Create a customer |
| `easybill_create_task` | **write** | Create a task |
| `easybill_create_time_tracking` | **write** | Create a time tracking entry |
| `easybill_usage_status` | meta | Usage status (free-tier meter) |
| `easybill_request_feature` | meta | Request a missing feature |
| `easybill_upgrade` | meta | Upgrade to Pro or Pro+ |
| `easybill_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** (per user) | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** (per user) | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `easybill_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `easybill_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `easybill_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT — see [LICENSE](../LICENSE). Documentation only; the server is hosted.
