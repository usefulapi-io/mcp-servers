# Loox MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by Loox.

Read Loox product and store reviews, reviewer details and rating summaries. Read-only.

**Live endpoint:** `https://loox.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io/loox

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://loox.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http loox https://loox.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=loox&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Floox.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "loox": {
      "url": "https://loox.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your Loox credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/loox/

<!-- connect:end (generated above, edit below) -->

On first connect you'll paste your Loox **store id** (publicStoreId) and an **API secret key** (Loox → Settings → API Keys).

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `loox_list_product_reviews` | read | List product reviews |
| `loox_get_product_review` | read | Get product review |
| `loox_list_store_reviews` | read | List store reviews |
| `loox_get_store_review` | read | Get store review |
| `loox_get_product_reviews_summary` | read | Get product reviews summary |
| `loox_get_product_rating` | read | Get product rating |
| `loox_get_store_reviews_summary` | read | Get store reviews summary |
| `loox_usage_status` | meta | Usage status (free-tier meter) |
| `loox_request_feature` | meta | Request a missing feature |
| `loox_upgrade` | meta | Upgrade to Pro or Pro+ |
| `loox_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** (per user) | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** (per user) | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `loox_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `loox_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `loox_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT © usefulapi. Not affiliated with or endorsed by Loox.
