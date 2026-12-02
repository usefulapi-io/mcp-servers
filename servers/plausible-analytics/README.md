# Plausible MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by Plausible.

Use your [Plausible](https://plausible.io) account from Claude, Cursor, or any MCP client — query site stats, realtime visitors, breakdowns and goals. Hosted,
no local install: connect with your own credentials.

**Live endpoint:** `https://plausible-analytics.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://plausible-analytics.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http plausible-analytics https://plausible-analytics.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=plausible-analytics&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fplausible-analytics.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "plausible-analytics": {
      "url": "https://plausible-analytics.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your Plausible credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/plausible-analytics/

<!-- connect:end (generated above, edit below) -->

On first connect you'll provide your **Plausible API key** (Account Settings → API keys). It is validated, stored per-user, and scoped to you — no
keys in config files.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `plausible_query_stats` | read | Query stats |
| `plausible_aggregate` | read | Aggregate totals |
| `plausible_timeseries` | read | Timeseries |
| `plausible_breakdown` | read | Breakdown by property |
| `plausible_realtime_visitors` | read | Realtime visitors |
| `plausible_list_sites` | read | List sites |
| `plausible_get_site` | read | Get site |
| `plausible_list_goals` | read | List goals |
| `plausible_analytics_usage_status` | meta | Usage status (free-tier meter) |
| `plausible_analytics_request_feature` | meta | Request a missing feature |
| `plausible_analytics_upgrade` | meta | Upgrade to Pro or Pro+ |
| `plausible_analytics_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `plausible_analytics_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `plausible_analytics_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `plausible_analytics_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT — see [LICENSE](../LICENSE). Documentation only; the server is hosted.
