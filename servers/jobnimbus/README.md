# JobNimbus MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by JobNimbus.

Use [JobNimbus](https://www.jobnimbus.com) from Claude, Cursor, or any MCP client — look up contacts, jobs, tasks, estimates and invoices, and create or update contacts, jobs, tasks and notes.
Hosted, no local install: connect with your own JobNimbus credentials.

**Live endpoint:** `https://jobnimbus.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io/jobnimbus

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://jobnimbus.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http jobnimbus https://jobnimbus.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=jobnimbus&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fjobnimbus.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "jobnimbus": {
      "url": "https://jobnimbus.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your JobNimbus credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/jobnimbus/

<!-- connect:end (generated above, edit below) -->

On first connect you'll provide your **JobNimbus API key** (Settings > API > New API key).
They're validated, stored per-user, and scoped to you — no keys in config files.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `jobnimbus_get_account_settings` | read | Get account settings |
| `jobnimbus_list_users` | read | List users |
| `jobnimbus_list_contacts` | read | List or search contacts |
| `jobnimbus_get_contact` | read | Get one contact |
| `jobnimbus_list_jobs` | read | List or search jobs |
| `jobnimbus_get_job` | read | Get one job |
| `jobnimbus_list_tasks` | read | List or search tasks |
| `jobnimbus_get_task` | read | Get one task |
| `jobnimbus_list_activities` | read | List activity and notes |
| `jobnimbus_list_files` | read | List file attachments |
| `jobnimbus_list_estimates` | read | List estimates |
| `jobnimbus_list_invoices` | read | List invoices |
| `jobnimbus_get_invoice` | read | Get one invoice |
| `jobnimbus_get_estimate` | read | Get one estimate |
| `jobnimbus_create_draft_estimate` | **write** | Create a draft estimate |
| `jobnimbus_update_draft_estimate` | **write** | Update a draft estimate |
| `jobnimbus_create_contact` | **write** | Create a contact |
| `jobnimbus_update_contact` | **write** | Update a contact |
| `jobnimbus_create_job` | **write** | Create a job |
| `jobnimbus_update_job` | **write** | Update a job |
| `jobnimbus_create_task` | **write** | Create a task |
| `jobnimbus_update_task` | **write** | Update a task |
| `jobnimbus_create_note` | **write** | Add a note |
| `jobnimbus_usage_status` | meta | Usage status (free-tier meter) |
| `jobnimbus_request_feature` | meta | Request a missing feature |
| `jobnimbus_upgrade` | meta | Upgrade to Pro or Pro+ |
| `jobnimbus_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** (per user) | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** (per user) | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `jobnimbus_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `jobnimbus_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `jobnimbus_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT © usefulapi. Not affiliated with or endorsed by JobNimbus.
