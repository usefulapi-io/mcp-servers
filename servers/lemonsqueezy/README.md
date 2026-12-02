# Lemon Squeezy MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by Lemon Squeezy.

Read and manage your Lemon Squeezy store, orders and subscriptions from Claude, Cursor, or any MCP client. Hosted, no local install — connect with your Lemon Squeezy API key.

**Live endpoint:** `https://lemonsqueezy.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io/lemonsqueezy

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://lemonsqueezy.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http lemonsqueezy https://lemonsqueezy.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=lemonsqueezy&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Flemonsqueezy.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "lemonsqueezy": {
      "url": "https://lemonsqueezy.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your Lemon Squeezy credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/lemonsqueezy/

<!-- connect:end (generated above, edit below) -->

On first connect you'll paste your Lemon Squeezy API key. It's validated, stored per-user, and scoped to you.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `lemonsqueezy_get_user` | read | Get authenticated user |
| `lemonsqueezy_list_stores` | read | List stores |
| `lemonsqueezy_get_store` | read | Get a store |
| `lemonsqueezy_list_products` | read | List products |
| `lemonsqueezy_list_variants` | read | List variants |
| `lemonsqueezy_list_prices` | read | List prices |
| `lemonsqueezy_list_customers` | read | List customers |
| `lemonsqueezy_get_customer` | read | Get a customer |
| `lemonsqueezy_list_orders` | read | List orders |
| `lemonsqueezy_get_order` | read | Get an order |
| `lemonsqueezy_list_subscriptions` | read | List subscriptions |
| `lemonsqueezy_get_subscription` | read | Get a subscription |
| `lemonsqueezy_list_subscription_invoices` | read | List subscription invoices |
| `lemonsqueezy_list_license_keys` | read | List license keys |
| `lemonsqueezy_list_discounts` | read | List discounts |
| `lemonsqueezy_create_checkout` | **write** | Create checkout |
| `lemonsqueezy_update_subscription` | **write** | Update subscription |
| `lemonsqueezy_cancel_customer_subscription` | **write** | Cancel subscription |
| `lemonsqueezy_refund_order` | **write** | Refund an order |
| `lemonsqueezy_activate_license_key` | **write** | Activate a license key |
| `lemonsqueezy_deactivate_license_key` | **write** | Deactivate a license key instance |
| `lemonsqueezy_usage_status` | meta | Usage status (free-tier meter) |
| `lemonsqueezy_request_feature` | meta | Request a missing feature |
| `lemonsqueezy_upgrade` | meta | Upgrade to Pro or Pro+ |
| `lemonsqueezy_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `lemonsqueezy_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `lemonsqueezy_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `lemonsqueezy_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT — see [LICENSE](../LICENSE). Documentation only; the server is hosted.
