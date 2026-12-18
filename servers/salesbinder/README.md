# SalesBinder MCP server

> Read SalesBinder customers, inventory, warehouse locations, invoices and sales orders. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SalesBinder).

- Server URL: https://salesbinder.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/salesbinder/

## Connect SalesBinder to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SalesBinder by UsefulAPI, URL https://salesbinder.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SalesBinder%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsalesbinder.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http salesbinder https://salesbinder.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install salesbinder@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SalesBinder by UsefulAPI' https://salesbinder.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add salesbinder --url https://salesbinder.usefulapi.io/mcp`, then `codex mcp login salesbinder`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SalesBinder by UsefulAPI, URL https://salesbinder.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SalesBinder by UsefulAPI, URL https://salesbinder.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://salesbinder.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SalesBinder account subdomain** and **SalesBinder API v3 key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In **Profile → API Keys**, create a dedicated API v3 key for UsefulAPI (v3 keys begin with sb_live_). Connecting requires **customers:read**; inventory, invoices and sales orders additionally require items:read, invoices:read and sales_orders:read. User permissions still apply. Enter only the account subdomain from your SalesBinder address. Connecting reads one customer page without changing data. A different account or key creates a separate UsefulAPI billing identity.

## Example requests

- Find SalesBinder inventory matching WIDGET and show stock by warehouse.
- Show this month's invoices for a customer.
- List open SalesBinder sales orders and their shipping progress.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SalesBinder server only.

## Tools (11)

### Read only (7)

- `salesbinder_list_customers`: Find SalesBinder customers. Read one visible customer page. Search name, office email or an exact numeric customer number. Requires customers:read. Follow next\_page manually; totals are omitted unless requested.
- `salesbinder_get_customer`: Read a SalesBinder customer. Read a visible customer by UUID, including contact and account summary fields. Requires customers:read.
- `salesbinder_list_items`: Find SalesBinder inventory. Read one visible inventory page with quantity, reserved/incoming quantity, price and permission-visible cost. Search name, SKU, barcode, serial or an exact numeric item number. Location filtering adds separate location totals. Requires items:read. No stock changes.
- `salesbinder_get_item`: Read a SalesBinder inventory item. Read one inventory item by UUID, including archived or sold items visible to the API user. Returns stock and pricing summary; photo galleries and custom fields are omitted. Requires items:read.
- `salesbinder_list_locations`: List SalesBinder warehouses. Read one page of active inventory locations and their UUIDs. Assigned-location visibility applies. Requires items:read.
- `salesbinder_list_invoices`: Find SalesBinder invoices. Read one visible invoice page, newest invoice number first, with status and decimal amount summaries. Filter by customer UUID, status ID or issue date. Line items are omitted. Requires invoices:read; no sending or payment operations.
- `salesbinder_list_sales_orders`: Find SalesBinder sales orders. Read one visible sales-order page with status, amount and invoiced/packed/shipped progress. Search or filter by customer, status, warehouse or issue date. Line items are omitted. Requires sales\_orders:read; no fulfillment changes.

### Your UsefulAPI plan (4)

- `salesbinder_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `salesbinder_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SalesBinder tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `salesbinder_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SalesBinder (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `salesbinder_cancel_subscription`: Cancel the paid plan. Cancel every paid SalesBinder subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run salesbinder\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SalesBinder in Claude or ChatGPT?

Find inventory across warehouses. Check customer account summaries. Review invoices for a customer. Track sales-order fulfillment progress. See [what you can do](https://usefulapi.io/salesbinder/#uses) for the details.

### Is this an official SalesBinder product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SalesBinder. The server calls the SalesBinder API with your own SalesBinder access, so it sees only the data that your account can see.

### How do I connect SalesBinder to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SalesBinder by UsefulAPI** and the URL `https://salesbinder.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SalesBinder account subdomain** and **SalesBinder API v3 key**. Then turn on **SalesBinder by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http salesbinder https://salesbinder.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/salesbinder/#connect).

### How do I connect SalesBinder to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SalesBinder by UsefulAPI** and the URL `https://salesbinder.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SalesBinder account subdomain** and **SalesBinder API v3 key**. Then install **SalesBinder by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SalesBinder MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SalesBinder account subdomain** and **SalesBinder API v3 key**. See [Before you connect](https://usefulapi.io/salesbinder/#setup) for where to find them.

### Do I put my SalesBinder key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SalesBinder account subdomain** and **SalesBinder API v3 key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SalesBinder credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SalesBinder API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SalesBinder.

### Can the AI change my SalesBinder data?

All 7 SalesBinder tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`salesbinder_usage_status` is free). They do not change the limits of the SalesBinder API, which still apply. Each subscription covers this SalesBinder server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `salesbinder_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `salesbinder_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `salesbinder_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SalesBinder tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `salesbinder_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SalesBinder MCP server page](https://usefulapi.io/salesbinder/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
