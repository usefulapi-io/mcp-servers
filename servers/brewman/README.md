# BrewMan MCP server

> Read orders, outlets, stock and purchase orders, and create or cancel orders in BrewMan. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by BrewMan).

- Server URL: https://brewman.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/brewman/

## Connect BrewMan to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name BrewMan by UsefulAPI, URL https://brewman.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BrewMan%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbrewman.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http brewman https://brewman.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install brewman@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'BrewMan by UsefulAPI' https://brewman.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add brewman --url https://brewman.usefulapi.io/mcp`, then `codex mcp login brewman`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name BrewMan by UsefulAPI, URL https://brewman.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name BrewMan by UsefulAPI, URL https://brewman.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://brewman.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BrewMan Api-Token** and **BrewMan tenant ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the token in the BrewMan web app for a dedicated user, so BrewMan shows which records the API changes. The tenant ID is shown on the same screen. Both are used only to call the BrewMan API on your behalf and to derive a private account id; neither is ever shown to anyone.

## Example requests

- Which orders are open for delivery this week?
- Show me the current stock level of our kegged beers by location.
- List the lines of order 1b2c3d4e-... and cancel it with the reason 'customer closed'.
- Which purchase orders are still awaiting delivery?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this BrewMan server only.

## Tools (18)

### Read only (10)

- `brewman_get_current_user`: Get the current user. Return the BrewMan user that the Api-Token belongs to, with its tenant group id. Use it to confirm the connection.
- `brewman_list_outlets`: List outlets. List all outlets (customers: pubs, shops, accounts) in the tenant. Use the outlet ids with the order tools.
- `brewman_get_outlet`: Get an outlet. Get one outlet by id, with its contact, address, price list and credit terms.
- `brewman_list_orders`: List orders. List full orders (header and lines) that match a filter. Dates are inclusive yyyy-mm-dd. Results can be large: set filter.maximumResults.
- `brewman_get_order`: Get an order. Get one order by id, with its header and lines.
- `brewman_list_items`: List items. List items (products, materials, services) that match a filter. Use the item ids with stock and order tools.
- `brewman_get_stock_levels`: Get stock levels. Get the current stock level (all batches summed) per stock item and stock location. Narrow it with the id lists.
- `brewman_get_stock_incoming_outgoing`: Get incoming and outgoing stock. Get the known incoming and outgoing stock totals (on purchase orders, allocated to orders, in transfers) for items and locations.
- `brewman_list_price_lists`: List price lists. List all price lists with their currency and whether they use gross pricing. Use the ids when you create an order.
- `brewman_list_purchase_orders`: List purchase orders. List purchase orders that match a filter (status, supplier, dates). Dates are inclusive yyyy-mm-dd.

### Changes data (4)

- `brewman_create_order`: Create an order. Create a new order for an outlet, in Open status. Then add lines with brewman\_add\_order\_line. Writes to the BrewMan tenant.
- `brewman_add_order_line`: Add a line to an order. Add a stock item line to an open order. Pass a new GUID as order\_line\_id for each line. Writes to the BrewMan tenant.
- `brewman_delete_order_lines`: Delete order lines. Delete one or more lines from an order. This cannot be undone through the API.
- `brewman_cancel_order`: Cancel an order. Cancel an order and give the reason. A cancelled order cannot be reopened through the API.

### Your UsefulAPI plan (4)

- `brewman_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `brewman_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the BrewMan tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `brewman_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for BrewMan (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `brewman_cancel_subscription`: Cancel the paid plan. Cancel every paid BrewMan subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run brewman\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with BrewMan in Claude or ChatGPT?

See open orders for delivery. Check stock levels by location. Look up outlets and their price lists. Track purchase orders still awaiting delivery. Create an order and add its lines. Cancel an order with a reason. See [what you can do](https://usefulapi.io/brewman/#uses) for the details.

### Is this an official BrewMan product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by BrewMan. The server calls the BrewMan API with your own BrewMan access, so it sees only the data that your account can see.

### How do I connect BrewMan to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **BrewMan by UsefulAPI** and the URL `https://brewman.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **BrewMan Api-Token** and **BrewMan tenant ID**. Then turn on **BrewMan by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http brewman https://brewman.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/brewman/#connect).

### How do I connect BrewMan to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **BrewMan by UsefulAPI** and the URL `https://brewman.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **BrewMan Api-Token** and **BrewMan tenant ID**. Then install **BrewMan by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted BrewMan MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **BrewMan Api-Token** and **BrewMan tenant ID**. See [Before you connect](https://usefulapi.io/brewman/#setup) for where to find them.

### Do I put my BrewMan key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **BrewMan Api-Token** and **BrewMan tenant ID**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my BrewMan credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the BrewMan API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in BrewMan.

### Can the AI change my BrewMan data?

Yes, if you approve it. 4 of the 14 BrewMan tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`brewman_usage_status` is free). They do not change the limits of the BrewMan API, which still apply. Each subscription covers this BrewMan server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `brewman_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `brewman_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `brewman_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a BrewMan tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `brewman_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [BrewMan MCP server page](https://usefulapi.io/brewman/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
