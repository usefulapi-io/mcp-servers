# Hostaway MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by Hostaway.

Use [Hostaway](https://www.hostaway.com) from Claude, Cursor, or any MCP client — read listings, reservations, calendars, conversations, reviews and owner statements, and create reservations, update calendars, message guests and manage tasks.
Hosted, no local install: connect with your own Hostaway credentials.

**Live endpoint:** `https://hostaway.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io/hostaway

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://hostaway.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http hostaway https://hostaway.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=hostaway&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fhostaway.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "hostaway": {
      "url": "https://hostaway.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your Hostaway credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/hostaway/

<!-- connect:end (generated above, edit below) -->

On first connect you'll provide your **Hostaway account ID and API key** (Settings → Hostaway API).
They're validated, stored per-user, and scoped to you — no keys in config files.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `hostaway_list_users` | read | List account team members |
| `hostaway_list_custom_fields` | read | List custom fields |
| `hostaway_list_listings` | read | List listings |
| `hostaway_get_listing` | read | Get one listing |
| `hostaway_list_reservations` | read | List reservations |
| `hostaway_get_reservation` | read | Get one reservation |
| `hostaway_get_reservation_logs` | read | Get reservation change history |
| `hostaway_get_calendar` | read | Get listing calendar |
| `hostaway_calculate_price` | read | Quote a stay |
| `hostaway_list_conversations` | read | List guest conversations |
| `hostaway_list_conversation_messages` | read | Read a conversation |
| `hostaway_list_message_templates` | read | List message templates |
| `hostaway_get_message_template` | read | Get one message template |
| `hostaway_list_reviews` | read | List reviews |
| `hostaway_list_tasks` | read | List tasks |
| `hostaway_list_expenses` | read | List expenses and extras |
| `hostaway_list_owner_statements` | read | List owner statements |
| `hostaway_get_owner_statement` | read | Get one owner statement |
| `hostaway_create_reservation` | **write** | Create a reservation |
| `hostaway_update_reservation` | **write** | Update a reservation |
| `hostaway_update_calendar` | **write** | Update listing calendar |
| `hostaway_send_message` | **write** | Send a guest message |
| `hostaway_create_task` | **write** | Create a task |
| `hostaway_update_task` | **write** | Update a task |
| `hostaway_usage_status` | meta | Usage status (free-tier meter) |
| `hostaway_request_feature` | meta | Request a missing feature |
| `hostaway_upgrade` | meta | Upgrade to Pro or Pro+ |
| `hostaway_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** (per user) | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** (per user) | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `hostaway_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `hostaway_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `hostaway_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT © usefulapi. Not affiliated with or endorsed by Hostaway.
