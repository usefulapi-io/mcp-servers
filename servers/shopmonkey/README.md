# Shopmonkey MCP by UsefulAPI

> UsefulAPI is an independent service. It is not affiliated with or endorsed by Shopmonkey.

Use [Shopmonkey](https://www.shopmonkey.io) from Claude, Cursor, or any MCP client — look up customers, vehicles, work orders, appointments and parts stock, and create customers, orders and appointments.
Hosted, no local install: connect with your own Shopmonkey credentials.

**Live endpoint:** `https://shopmonkey.usefulapi.io/mcp` · **Homepage:** https://usefulapi.io/shopmonkey

## Connect

- **Claude** (claude.ai, Desktop): open **Customize → Connectors**, click **+ Add → Add custom connector**, and paste `https://shopmonkey.usefulapi.io/mcp`.
- **Claude Code:** `claude mcp add --transport http shopmonkey https://shopmonkey.usefulapi.io/mcp`, then run `/mcp` to log in.
- **VS Code:** [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=shopmonkey&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fshopmonkey.usefulapi.io%2Fmcp%22%7D).
- **Cursor and other clients:** add the URL as a remote MCP server:

```json
{
  "mcpServers": {
    "shopmonkey": {
      "url": "https://shopmonkey.usefulapi.io/mcp"
    }
  }
}
```

Add only the URL. Do not add an `Authorization` header or an API key to the client config: the server signs you in with OAuth, and the login page asks for your Shopmonkey credentials.

Step-by-step setup, where to find your credentials, and FAQ: https://usefulapi.io/shopmonkey/

<!-- connect:end (generated above, edit below) -->

On first connect you'll provide your **Shopmonkey API key** (Settings → Integration → API Keys; a shop admin creates it).
They're validated, stored per-user, and scoped to you — no keys in config files.

## Tools

| Tool | Type | What it does |
|------|------|--------------|
| `shopmonkey_get_current_user` | read | Get the current user |
| `shopmonkey_search_customers` | read | Search customers |
| `shopmonkey_find_customers_by_phone` | read | Find customers by phone number |
| `shopmonkey_find_customers_by_email` | read | Find customers by email |
| `shopmonkey_get_customer` | read | Get one customer |
| `shopmonkey_list_customer_vehicles` | read | List a customer's vehicles |
| `shopmonkey_list_customer_orders` | read | List a customer's orders |
| `shopmonkey_get_vehicle` | read | Get one vehicle |
| `shopmonkey_list_orders` | read | List orders |
| `shopmonkey_search_orders` | read | Search orders by name and creation date |
| `shopmonkey_order_profit_report` | read | Order profit for a date range |
| `shopmonkey_list_purchase_orders` | read | List purchase orders |
| `shopmonkey_get_purchase_order` | read | Get a purchase order |
| `shopmonkey_get_order` | read | Get one order |
| `shopmonkey_list_order_files` | read | List an order's files |
| `shopmonkey_list_order_notes` | read | List an order's notes |
| `shopmonkey_get_order_file` | read | Get an order file |
| `shopmonkey_find_order_by_number` | read | Find an order by its number |
| `shopmonkey_list_order_services` | read | List an order's services |
| `shopmonkey_search_appointments` | read | Search appointments |
| `shopmonkey_search_inventory_parts` | read | Search inventory parts |
| `shopmonkey_list_canned_services` | read | List canned services |
| `shopmonkey_list_workflow_statuses` | read | List workflow statuses |
| `shopmonkey_list_users` | read | List users |
| `shopmonkey_list_time_entries` | read | List time entries |
| `shopmonkey_get_time_entry` | read | Get a time entry |
| `shopmonkey_clock_in` | **write** | Clock a technician into a work order |
| `shopmonkey_clock_out` | **write** | Clock a technician out of a work order |
| `shopmonkey_create_customer` | **write** | Create a customer |
| `shopmonkey_update_customer` | **write** | Update a customer |
| `shopmonkey_add_customer_email` | **write** | Add an email to a customer |
| `shopmonkey_create_vehicle` | **write** | Create a vehicle |
| `shopmonkey_create_order` | **write** | Create an order |
| `shopmonkey_update_order` | **write** | Update an order |
| `shopmonkey_create_appointment` | **write** | Book an appointment |
| `shopmonkey_update_appointment` | **write** | Update or reschedule an appointment |
| `shopmonkey_delete_appointment` | **write** | Delete (cancel) an appointment |
| `shopmonkey_add_service` | **write** | Add a service (job) to an order |
| `shopmonkey_apply_canned_service` | **write** | Apply a canned service to an order |
| `shopmonkey_add_fee` | **write** | Add a flat fee to a service |
| `shopmonkey_send_message` | **write** | Send a customer SMS or email |
| `shopmonkey_add_labor` | **write** | Add a labor line to a service |
| `shopmonkey_send_estimate` | **write** | Send an estimate for customer authorization |
| `shopmonkey_add_part` | **write** | Add a part to a work order service |
| `shopmonkey_delete_service` | **write** | Remove a work order service and its lines |
| `shopmonkey_delete_labor` | **write** | Remove a labor line |
| `shopmonkey_delete_part` | **write** | Remove a part line |
| `shopmonkey_usage_status` | meta | Usage status (free-tier meter) |
| `shopmonkey_request_feature` | meta | Request a missing feature |
| `shopmonkey_upgrade` | meta | Upgrade to Pro or Pro+ |
| `shopmonkey_cancel_subscription` | meta | Cancel the Pro subscription |

`read` tools are read-only; `write` tools mutate data (clients should confirm them); `meta` tools report usage, manage your subscription or send a feature request.

## Pricing

| Plan | Price | Limit |
|------|-------|-------|
| **Free** | $0 | 50 tool calls / month |
| **Pro** (per user) | **$9/mo** or **$90/yr** (2 months free) | 10,000 tool calls / month |
| **Pro+** (per user) | **$39/mo** or **$390/yr** (2 months free) | 100,000 tool calls / month |

Each paid plan covers this server only. Ask your AI to run `shopmonkey_upgrade` and choose Pro or Pro+, billed monthly or yearly (it returns a Stripe Checkout link). If you already have Pro, ask to change it to Pro+. The change requires your confirmation, keeps your billing interval and charges the price difference for the rest of the period immediately. Cancel any time with `shopmonkey_cancel_subscription`: your paid plan continues to the end of the paid period, with no refund for the current period, and asking to resume the same plan with `shopmonkey_upgrade` before then undoes the cancel. Or write to support@usefulapi.io.

## License

MIT © usefulapi. Not affiliated with or endorsed by Shopmonkey.
