# EffectConnect MCP server

> Read channels, product selections, products, orders and processes in EffectConnect. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by EffectConnect).

- Server URL: https://effectconnect.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/effectconnect/

## Connect EffectConnect to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name EffectConnect by UsefulAPI, URL https://effectconnect.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=EffectConnect%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Feffectconnect.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http effectconnect https://effectconnect.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install effectconnect@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'EffectConnect by UsefulAPI' https://effectconnect.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add effectconnect --url https://effectconnect.usefulapi.io/mcp`, then `codex mcp login effectconnect`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name EffectConnect by UsefulAPI, URL https://effectconnect.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name EffectConnect by UsefulAPI, URL https://effectconnect.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://effectconnect.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EffectConnect public key** and **EffectConnect private key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in your **EffectConnect account** (API module). Choose the permissions you want the AI to use (for example channels:read, products:read, orders:read), then copy the public key and the private key. They are used only to call the EffectConnect API on your behalf; they are never shown to anyone.

## Example requests

- Which channels are linked to our EffectConnect account?
- Show the orders placed in the last 7 days that are still paid but not shipped.
- Find the product with SKU ABC-123 and list its channels in the selection.
- What is the status of process 04XSS221Ds4hIrib?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this EffectConnect server only.

## Tools (18)

### Read only (14)

- `effectconnect_list_channels`: List channels. List the channels (marketplaces and webshops) linked to the EffectConnect API key. Use the channel identifier in other tools. Needs scope channels:read.
- `effectconnect_get_channel`: Get channel. Get one channel by its identifier. Needs scope channels:read.
- `effectconnect_list_product_selections`: List product selections. List the product selections (named groups of products that a channel can sell) with pagination. Needs scope productSelections:read.
- `effectconnect_get_product_selection`: Get product selection. Get one product selection by its numeric identifier. Needs scope productSelections:read.
- `effectconnect_list_product_selection_products`: List products in a product selection. List the products in one product selection, with pagination. Needs scope productSelections:read.
- `effectconnect_list_products`: List products. List all products of the API key, page by page. Pass the nextPageToken from a reply to get the next page. Needs scope products:read.
- `effectconnect_search_products`: Search products. Find products by product selection, by parent API identifier, or by product identifiers (API identifier, SKU, EAN or external identifier). Needs scope products:read.
- `effectconnect_get_product`: Get product. Get one product by an identifier of the given type (API identifier, SKU, EAN or external identifier). Needs scope products:read.
- `effectconnect_search_orders`: Search orders. Find orders by order date, last update, status, tag or channel. Leave the filters empty to list all orders page by page. Needs scope orders:read.
- `effectconnect_read_orders`: Read orders by identifier. Get up to 100 orders by their identifiers (EffectConnect ID or number, channel identifier or number, connection identifier or number, or invoice). Needs scope orders:read.
- `effectconnect_get_order`: Get order. Get one order by an identifier of the given type. Pass channel\_identifier when the identifier is not unique. Needs scope orders:read.
- `effectconnect_list_processes`: List processes. List asynchronous processes (catalog and order reports) and their status. Filter by type or status. Processes are kept for 48 hours.
- `effectconnect_get_process`: Get process status. Get the status of one asynchronous process by its identifier (QUEUED, PROCESSING, FINISHED or CRITICAL\_ERROR). Processes are kept for 48 hours.
- `effectconnect_get_process_report`: Get process report. Get the report of one finished asynchronous process. A report exists only when the status is FINISHED, and it is removed after 48 hours.

### Your UsefulAPI plan (4)

- `effectconnect_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `effectconnect_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the EffectConnect tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `effectconnect_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for EffectConnect (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `effectconnect_cancel_subscription`: Cancel the paid plan. Cancel every paid EffectConnect subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run effectconnect\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with EffectConnect in Claude or ChatGPT?

Check which channels are linked. Find orders by status or date. Look up a product by SKU or EAN. Check a background catalog or order report. See [what you can do](https://usefulapi.io/effectconnect/#uses) for the details.

### Is this an official EffectConnect product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by EffectConnect. The server calls the EffectConnect API with your own EffectConnect access, so it sees only the data that your account can see.

### How do I connect EffectConnect to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **EffectConnect by UsefulAPI** and the URL `https://effectconnect.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **EffectConnect public key** and **EffectConnect private key**. Then turn on **EffectConnect by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http effectconnect https://effectconnect.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/effectconnect/#connect).

### How do I connect EffectConnect to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **EffectConnect by UsefulAPI** and the URL `https://effectconnect.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **EffectConnect public key** and **EffectConnect private key**. Then install **EffectConnect by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted EffectConnect MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **EffectConnect public key** and **EffectConnect private key**. See [Before you connect](https://usefulapi.io/effectconnect/#setup) for where to find them.

### Do I put my EffectConnect key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **EffectConnect public key** and **EffectConnect private key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my EffectConnect credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the EffectConnect API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in EffectConnect.

### Can the AI change my EffectConnect data?

All 14 EffectConnect tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`effectconnect_usage_status` is free). They do not change the limits of the EffectConnect API, which still apply. Each subscription covers this EffectConnect server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `effectconnect_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `effectconnect_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `effectconnect_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a EffectConnect tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `effectconnect_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [EffectConnect MCP server page](https://usefulapi.io/effectconnect/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
