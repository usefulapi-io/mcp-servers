# GoSweetSpot MCP server

> Get rates, track shipments, check addresses; save orders and delete shipments in GoSweetSpot. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by GoSweetSpot).

- Server URL: https://gosweetspot.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/gosweetspot/

## Connect GoSweetSpot to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name GoSweetSpot by UsefulAPI, URL https://gosweetspot.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=GoSweetSpot%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fgosweetspot.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http gosweetspot https://gosweetspot.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install gosweetspot@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'GoSweetSpot by UsefulAPI' https://gosweetspot.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add gosweetspot --url https://gosweetspot.usefulapi.io/mcp`, then `codex mcp login gosweetspot`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name GoSweetSpot by UsefulAPI, URL https://gosweetspot.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name GoSweetSpot by UsefulAPI, URL https://gosweetspot.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://gosweetspot.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GoSweetSpot API key (access_key)** and **GoSweetSpot site number (site_id)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the key in GoSweetSpot → **Administration → Integrations & Apps**, search for the **API** integration and create a key. The site number is the site this server acts for. The key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which carriers and services can I book for this site, and what do they cost to New Zealand addresses?
- Show me all pending orders from today and create ones that are missing from the queue.
- Where is consignment WRR1406658 now, and when was it delivered?
- Validate this rural address and tell me which services reach it.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this GoSweetSpot server only.

## Tools (16)

### Read only (10)

- `gosweetspot_list_services`: List carriers and services. List the carriers and services this API key can book, with account numbers. Good first call before creating shipments or rates.
- `gosweetspot_list_stock_sizes`: List stock sizes. List the package stock sizes set up for this site, with their dimensions. Use a stock size name in gosweetspot\_get\_rates.
- `gosweetspot_list_printers`: List printers. List the printers available to this user, with label type and online status.
- `gosweetspot_list_customer_orders`: List customer orders. List customer orders published to the GoSweetSpot queue, with optional filters by packing slip number, created date range and completion.
- `gosweetspot_list_pending_orders`: List pending orders. List orders that were published but not yet processed (no shipment ticket).
- `gosweetspot_get_order_status`: Get order status. Get the current status of one order by its packing slip number: PENDING, PICKED or DELIVERED, with ticket number and tracking URL.
- `gosweetspot_list_shipments`: List shipments. List shipments with their status and last update, filtered by consignment numbers, order numbers or a last-update window. If consignments or order numbers are given, the window is ignored.
- `gosweetspot_get_shipment_status`: Get shipment status. Get the current status, pickup and delivery times, tracking URL and line events for up to the consignment numbers given.
- `gosweetspot_get_rates`: Get shipping rates. Get the courier services and prices for one destination and its packages, without creating a shipment. Returns available rates with QuoteId, plus rejected rates and validation errors.
- `gosweetspot_validate_address`: Validate an address. Check one address for state, suburb, postcode and country. For NZ it also flags rural, Saturday and residential delivery, and lists the services that reach it.

### Changes data (2)

- `gosweetspot_save_customer_orders`: Save customer orders. Create orders in GoSweetSpot or update pending ones, in one batch. An order whose packing slip number was already processed is ignored. Does not book any carrier.
- `gosweetspot_delete_shipments`: Delete unprocessed shipments. Delete consignments that are not yet picked up, in one call (max 50). Returns the outcome per consignment, e.g. Deleted, or the reason it could not be deleted (already in transit, delivered or manifested).

### Your UsefulAPI plan (4)

- `gosweetspot_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `gosweetspot_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the GoSweetSpot tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `gosweetspot_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for GoSweetSpot (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `gosweetspot_cancel_subscription`: Cancel the paid plan. Cancel every paid GoSweetSpot subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run gosweetspot\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with GoSweetSpot in Claude or ChatGPT?

Compare carriers, services and rates before booking. Validate a delivery address. Find pending orders and their packing slips. Follow an order or consignment to delivery. Save new orders or remove unprocessed consignments. See [what you can do](https://usefulapi.io/gosweetspot/#uses) for the details.

### Is this an official GoSweetSpot product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by GoSweetSpot. The server calls the GoSweetSpot API with your own GoSweetSpot access, so it sees only the data that your account can see.

### How do I connect GoSweetSpot to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **GoSweetSpot by UsefulAPI** and the URL `https://gosweetspot.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **GoSweetSpot API key (access_key)** and **GoSweetSpot site number (site_id)**. Then turn on **GoSweetSpot by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http gosweetspot https://gosweetspot.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/gosweetspot/#connect).

### How do I connect GoSweetSpot to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **GoSweetSpot by UsefulAPI** and the URL `https://gosweetspot.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **GoSweetSpot API key (access_key)** and **GoSweetSpot site number (site_id)**. Then install **GoSweetSpot by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted GoSweetSpot MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **GoSweetSpot API key (access_key)** and **GoSweetSpot site number (site_id)**. See [Before you connect](https://usefulapi.io/gosweetspot/#setup) for where to find them.

### Do I put my GoSweetSpot key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **GoSweetSpot API key (access_key)** and **GoSweetSpot site number (site_id)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my GoSweetSpot credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the GoSweetSpot API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in GoSweetSpot.

### Can the AI change my GoSweetSpot data?

Yes, if you approve it. 2 of the 12 GoSweetSpot tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`gosweetspot_usage_status` is free). They do not change the limits of the GoSweetSpot API, which still apply. Each subscription covers this GoSweetSpot server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `gosweetspot_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `gosweetspot_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `gosweetspot_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a GoSweetSpot tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `gosweetspot_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [GoSweetSpot MCP server page](https://usefulapi.io/gosweetspot/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
