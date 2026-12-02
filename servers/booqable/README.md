# Booqable MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by Booqable.

Use [Booqable](https://booqable.com) from Claude, Cursor, or any MCP client — browse rental orders, customers, products and availability, and create bookings.
Hosted, no local install: connect with your own Booqable credentials.

**Live endpoint:** `https://booqable.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io/booqable

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://booqable.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http booqable https://booqable.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=booqable&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fbooqable.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "booqable": {
      "url": "https://booqable.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your Booqable credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/booqable/

<!-- connect:end (generated above, edit below) -->

On first connect you'll provide your **Booqable company slug** (the `acme` in acme.booqable.com) and an **Access Token** (Settings → User settings → Authentication methods).
They're validated, stored per-user, and scoped to you — no keys in config files.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `booqable_get_company` | read | Get the company |
| `booqable_list_orders` | read | List orders |
| `booqable_get_order` | read | Get one order |
| `booqable_list_customers` | read | List customers |
| `booqable_get_customer` | read | Get one customer |
| `booqable_list_product_groups` | read | List product groups |
| `booqable_list_products` | read | List products |
| `booqable_check_inventory_availability` | read | Check inventory availability |
| `booqable_get_availability_calendar` | read | Get a product's availability calendar |
| `booqable_list_plannings` | read | List plannings |
| `booqable_list_documents` | read | List documents |
| `booqable_list_payments` | read | List payments |
| `booqable_list_locations` | read | List locations |
| `booqable_list_notes` | read | List notes |
| `booqable_create_customer` | **write** | Create a customer |
| `booqable_update_customer` | **write** | Update a customer |
| `booqable_create_order` | **write** | Create an order |
| `booqable_update_order` | **write** | Update an order |
| `booqable_book_product` | **write** | Book a product on an order |
| `booqable_transition_order_status` | **write** | Change an order's status |
| `booqable_create_note` | **write** | Add a note |
| `booqable_set_order_delivery_address` | **write** | Set an order's delivery address |
| `booqable_update_order_line` | **write** | Update an order line |
| `booqable_remove_order_line` | **write** | Remove an order line |
| `booqable_usage_status` | meta | Usage status (free-tier meter) |
| `booqable_request_feature` | meta | Request a missing feature |
| `booqable_upgrade` | meta | Upgrade to Pro or Pro+ |
| `booqable_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** (per user) | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** (per user) | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `booqable_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `booqable_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `booqable_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT © usefulapi. Not affiliated with or endorsed by Booqable.
