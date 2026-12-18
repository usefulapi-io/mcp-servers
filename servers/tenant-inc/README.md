# Tenant Inc MCP server

> Read properties, units, leases, ledgers, move-outs and management reports in Tenant Inc. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Tenant Inc).

- Server URL: https://tenant-inc.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tenant-inc/

## Connect Tenant Inc to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Tenant Inc by UsefulAPI, URL https://tenant-inc.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Tenant%20Inc%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftenant-inc.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tenant-inc https://tenant-inc.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tenant-inc@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Tenant Inc by UsefulAPI' https://tenant-inc.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tenant-inc --url https://tenant-inc.usefulapi.io/mcp`, then `codex mcp login tenant-inc`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Tenant Inc by UsefulAPI, URL https://tenant-inc.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Tenant Inc by UsefulAPI, URL https://tenant-inc.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tenant-inc.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Region**, **Company ID**, **Application ID** and **Tenant Inc API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key and the Application ID in the Nectar developer portal (nectar.tenantinc.com). Your key is used only to call the Hummingbird API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which of our properties have the most available units right now?
- Show the management summary for our Main Street property for yesterday.
- List the leases that moved out in the last 30 days.
- Show the ledger for lease 12345 and flag any unpaid charges.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Tenant Inc server only.

## Tools (22)

### Read only (18)

- `tenantinc_list_properties`: List properties. List the properties (self-storage sites) of the company, with their ids. Good first call to find a property\_id.
- `tenantinc_get_property`: Get a property. Get one property with its address and settings.
- `tenantinc_list_units`: List units in a property. List the units of one property (size, status, rate).
- `tenantinc_list_available_units`: List available units. List the units of one property that are free to rent now.
- `tenantinc_get_unit`: Get a unit. Get one unit by its hashed id, with its size and rate.
- `tenantinc_list_leases`: List leases. List leases by status (active, inactive, future or all), optionally for one property and a start-date window.
- `tenantinc_get_lease`: Get a lease. Get one lease with its unit, dates and rent.
- `tenantinc_get_lease_ledger`: Get a lease ledger. Get the charges and payments on one lease (the ledger).
- `tenantinc_list_move_outs`: List move-outs. List leases that ended, by end date. Use days alone for the last N days, or from\_date and to\_date.
- `tenantinc_list_tenants`: List tenants. List tenants on leases, optionally for one property.
- `tenantinc_get_contact`: Get a contact. Get one contact (a tenant or lead) by id.
- `tenantinc_list_reservations`: List active reservations. List active unit reservations, optionally for one property.
- `tenantinc_list_promotions`: List promotions. List promotions (discounts), optionally for one property.
- `tenantinc_get_management_summary`: Get the management summary. Get the management summary for one property on one day: daily, month-to-date and year-to-date figures.
- `tenantinc_get_property_management_summary`: Get a property's management summary. Get the management summary for one property on one day, from the property endpoint.
- `tenantinc_get_daily_deposits`: Get daily deposits. Get the deposits (payments taken) for one property on one day.
- `tenantinc_get_rental_activity`: Get rental activity. Get the rentals (move-ins and changes) for one property over a date range.
- `tenantinc_get_occupancy_report`: Get the occupancy report. Get the occupancy statistics for one property on one day, broken down by a space grouping profile.

### Your UsefulAPI plan (4)

- `tenantinc_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tenantinc_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Tenant Inc tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tenantinc_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Tenant Inc (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tenantinc_cancel_subscription`: Cancel the paid plan. Cancel every paid Tenant Inc subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tenantinc\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Tenant Inc in Claude or ChatGPT?

Find units ready to rent at a property. Review a lease and its ledger. List move-outs and tenants. Read the management summary for one day. Track rental activity and occupancy. See [what you can do](https://usefulapi.io/tenant-inc/#uses) for the details.

### Is this an official Tenant Inc product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Tenant Inc. The server calls the Tenant Inc API with your own Tenant Inc access, so it sees only the data that your account can see.

### How do I connect Tenant Inc to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Tenant Inc by UsefulAPI** and the URL `https://tenant-inc.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Region**, **Company ID**, **Application ID** and **Tenant Inc API key**. Then turn on **Tenant Inc by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tenant-inc https://tenant-inc.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tenant-inc/#connect).

### How do I connect Tenant Inc to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Tenant Inc by UsefulAPI** and the URL `https://tenant-inc.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Region**, **Company ID**, **Application ID** and **Tenant Inc API key**. Then install **Tenant Inc by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Tenant Inc MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Region**, **Company ID**, **Application ID** and **Tenant Inc API key**. See [Before you connect](https://usefulapi.io/tenant-inc/#setup) for where to find them.

### Do I put my Tenant Inc key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Region**, **Company ID**, **Application ID** and **Tenant Inc API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Tenant Inc credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Tenant Inc API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Tenant Inc.

### Can the AI change my Tenant Inc data?

All 18 Tenant Inc tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tenantinc_usage_status` is free). They do not change the limits of the Tenant Inc API, which still apply. Each subscription covers this Tenant Inc server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tenantinc_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tenantinc_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tenantinc_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Tenant Inc tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tenantinc_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Tenant Inc MCP server page](https://usefulapi.io/tenant-inc/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
