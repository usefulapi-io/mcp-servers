# ConsignCloud MCP server

> Read items, sales, accounts and store totals; add items and item notes in ConsignCloud. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ConsignCloud).

- Server URL: https://consigncloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/consigncloud/

## Connect ConsignCloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ConsignCloud by UsefulAPI, URL https://consigncloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ConsignCloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fconsigncloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http consigncloud https://consigncloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install consigncloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ConsignCloud by UsefulAPI' https://consigncloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add consigncloud --url https://consigncloud.usefulapi.io/mcp`, then `codex mcp login consigncloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ConsignCloud by UsefulAPI, URL https://consigncloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ConsignCloud by UsefulAPI, URL https://consigncloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://consigncloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ConsignCloud store API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in ConsignCloud under **Settings → Apps → API & Webhooks** (enable the app first). A store API key has **full access to every store endpoint**, so create a dedicated key and revoke it in ConsignCloud when you stop using this server. Your key is used only to call the API for you and to derive a private account id; it is never shown to anyone.

## Example requests

- Which items in our store are still active and priced above $100?
- Show me the sales from last week and the consignor portion of each.
- Find the account for Jane Smith and tell me her current balance.
- Add a note to item SKU 10023 that it was checked for damage.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ConsignCloud server only.

## Tools (17)

### Read only (11)

- `consigncloud_get_store`: Get store. Get the store the API key belongs to: name, currency, default split and terms, and billing details. Good first call to confirm which store is connected.
- `consigncloud_list_items`: List items. List inventory items with status, tag price, quantity, consignor account and location. Filter by status, account or location, or search text. Deleted items are hidden.
- `consigncloud_get_item`: Get item. Get one inventory item by id: price, cost, quantity, status, account, location and history.
- `consigncloud_list_sales`: List sales. List sales with totals, status, cashier, register and the consignor and store portions. Search by sale number.
- `consigncloud_get_sale`: Get sale. Get one sale by id: line items, payments, taxes, discounts, totals and status.
- `consigncloud_get_sales_summary`: Get sales summary. Get sales totals for the store over a date range, bucketed for a histogram. Use it for trends by day or week.
- `consigncloud_list_accounts`: List accounts. List consignor and vendor accounts with balance, item count, default split and contact details. Search by name, email or number.
- `consigncloud_get_account`: Get account. Get one account by id: balance, default split, contact details, locations and custom fields.
- `consigncloud_list_locations`: List locations. List the store's locations (for example, shops or rooms).
- `consigncloud_list_item_categories`: List item categories. List the store's item categories. Use the ids as the category field of consigncloud\_create\_item.
- `consigncloud_search`: Search store. Search across the store's records (items, accounts, sales and more) with one text query.

### Changes data (2)

- `consigncloud_create_item`: Create item. Create one inventory item. Prices and cost are integers in the smallest currency unit (cents for USD: 1250 = 12.50). Account is required for consignment and buy-outright items. Creates a new record each call; it does not check for duplicates.
- `consigncloud_add_item_note`: Add item note. Add a markdown note to an inventory item. Adds a record; it does not change the item.

### Your UsefulAPI plan (4)

- `consigncloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `consigncloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ConsignCloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `consigncloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ConsignCloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `consigncloud_cancel_subscription`: Cancel the paid plan. Cancel every paid ConsignCloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run consigncloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ConsignCloud in Claude or ChatGPT?

Review the inventory by location and status. Review sales and each consignor's share. Find a consignor account and its balance. Search the store for one record. Add a new item and a note to it. See [what you can do](https://usefulapi.io/consigncloud/#uses) for the details.

### Is this an official ConsignCloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ConsignCloud. The server calls the ConsignCloud API with your own ConsignCloud access, so it sees only the data that your account can see.

### How do I connect ConsignCloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ConsignCloud by UsefulAPI** and the URL `https://consigncloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ConsignCloud store API key**. Then turn on **ConsignCloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http consigncloud https://consigncloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/consigncloud/#connect).

### How do I connect ConsignCloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ConsignCloud by UsefulAPI** and the URL `https://consigncloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ConsignCloud store API key**. Then install **ConsignCloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ConsignCloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ConsignCloud store API key**. See [Before you connect](https://usefulapi.io/consigncloud/#setup) for where to find it.

### Do I put my ConsignCloud key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ConsignCloud store API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ConsignCloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ConsignCloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ConsignCloud.

### Can the AI change my ConsignCloud data?

Yes, if you approve it. 2 of the 13 ConsignCloud tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`consigncloud_usage_status` is free). They do not change the limits of the ConsignCloud API, which still apply. Each subscription covers this ConsignCloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `consigncloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `consigncloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `consigncloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ConsignCloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `consigncloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ConsignCloud MCP server page](https://usefulapi.io/consigncloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
