# Directo MCP server

> Read customers, items, stock levels, orders and invoices in Directo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Directo).

- Server URL: https://directo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/directo/

## Connect Directo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Directo by UsefulAPI, URL https://directo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Directo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdirecto.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http directo https://directo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install directo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Directo by UsefulAPI' https://directo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add directo --url https://directo.usefulapi.io/mcp`, then `codex mcp login directo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Directo by UsefulAPI, URL https://directo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Directo by UsefulAPI, URL https://directo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://directo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Directo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Directo → **Settings → Integration** (on your employee card, SUPER rights). The key is used only to call the Directo API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which customers have orders still marked NEW, and what are their totals?
- List the items in warehouse AALTR with fewer than 10 in stock.
- Show sales invoices issued to customer CUST001 this quarter.
- What changed in customers and items since yesterday at 07:00 UTC?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Directo server only.

## Tools (11)

### Read only (7)

- `directo_get_api_description`: Get API description. Show which resources and filter names this Directo API key can read (GET /v1/openapi.json). Call it first to learn the field names for the other tools.
- `directo_list_customers`: List customers. List customer cards (code, name, country, city, VAT number, payment terms, credit limit, contacts). Filter by code, name, country, closed or ts.
- `directo_list_items`: List items. List item cards (code, name, class, unit, price, supplier, barcode, weight) with stock quantity by warehouse. Filter by code, name, class, status, warehouse, country, quantity or ts.
- `directo_list_orders`: List sales orders. List sales orders with their lines (header fields plus row\_\* line fields). Filter by number, date, status, customer\_code, row\_item, warehouse, closed or ts.
- `directo_list_invoices`: List sales invoices. List sales invoices with their lines (header fields plus row\_\* line fields). Filter by number, date, customer\_code, row\_item, row\_quantity or ts.
- `directo_list_stock_levels`: List stock levels. List stock quantities per item and warehouse. Filter by code, warehouse, quantity or ts.
- `directo_list_records`: List records of any resource. Read any other enabled resource, for example suppliers, purchase\_invoices, receipts (incoming payments), projects, accounts or transactions. Pass the resource name and optional filters as field name → value pairs; get the field names from directo\_get\_api\_description.

### Your UsefulAPI plan (4)

- `directo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `directo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Directo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `directo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Directo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `directo_cancel_subscription`: Cancel the paid plan. Cancel every paid Directo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run directo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Directo in Claude or ChatGPT?

Find sales orders by status and customer. Check low stock by warehouse. Review sales invoices for a customer. Read any other Directo resource. Pick up changes since the last sync. See [what you can do](https://usefulapi.io/directo/#uses) for the details.

### Is this an official Directo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Directo. The server calls the Directo API with your own Directo access, so it sees only the data that your account can see.

### How do I connect Directo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Directo by UsefulAPI** and the URL `https://directo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Directo API key**. Then turn on **Directo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http directo https://directo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/directo/#connect).

### How do I connect Directo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Directo by UsefulAPI** and the URL `https://directo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Directo API key**. Then install **Directo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Directo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Directo API key**. See [Before you connect](https://usefulapi.io/directo/#setup) for where to find it.

### Do I put my Directo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Directo API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Directo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Directo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Directo.

### Can the AI change my Directo data?

All 7 Directo tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`directo_usage_status` is free). They do not change the limits of the Directo API, which still apply. Each subscription covers this Directo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `directo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `directo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `directo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Directo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `directo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Directo MCP server page](https://usefulapi.io/directo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
