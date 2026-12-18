# TapGoods MCP server

> List rentals, products, inventory and locations, and find stock availability in TapGoods. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TapGoods).

- Server URL: https://tapgoods.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tapgoods/

## Connect TapGoods to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TapGoods by UsefulAPI, URL https://tapgoods.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TapGoods%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftapgoods.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tapgoods https://tapgoods.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tapgoods@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TapGoods by UsefulAPI' https://tapgoods.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tapgoods --url https://tapgoods.usefulapi.io/mcp`, then `codex mcp login tapgoods`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TapGoods by UsefulAPI, URL https://tapgoods.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TapGoods by UsefulAPI, URL https://tapgoods.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tapgoods.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TapGoods PRO API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in TapGoods PRO → **Admin → WordPress Plugin**, then generate an API key. The key is used only to call the TapGoods API for your business and to derive a private account id; it is never shown to anyone.

## Example requests

- Which rentals start this weekend, and what is still unpaid?
- Show the rental with token ABC123, its customer and its totals.
- How many of product 42 are in stock at our main location?
- Which locations near Berlin have 6 chairs free from 1 to 3 August?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this TapGoods server only.

## Tools (11)

### Read only (7)

- `tapgoods_list_rentals`: List rentals. List rentals (quotes, reservations, and orders) for the business, with customers, status, dates and totals. Filter by status, location, customer, name or date range. Read only. GraphQL: getRentals.
- `tapgoods_get_rental`: Get a rental. Get one rental by its id or token, with customers, location, products and totals. Read only. GraphQL: getRentalById.
- `tapgoods_list_products`: List products. List rental products for the business or for given locations, with prices and quantities. Filter by search text or ids. Read only. GraphQL: getProducts.
- `tapgoods_list_inventory`: List inventory. List inventory items at one location, with the quantity held for each product, bundle, accessory or add-on. Read only. GraphQL: getInventories.
- `tapgoods_get_location`: Get a location. Get one location's details: name, status, contact email, locale and location code. Read only. GraphQL: getLocationDetails.
- `tapgoods_list_pick_list_statuses`: List pick list statuses. List the pick list statuses of one location, for checking items out and in. Read only. GraphQL: getPickListStatuses.
- `tapgoods_find_locations_with_availability`: Find locations with available inventory. Find locations within a radius of a point that have enough inventory for the items and dates given. Read only. GraphQL: getLocationsWithAvailableInventory.

### Your UsefulAPI plan (4)

- `tapgoods_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tapgoods_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TapGoods tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tapgoods_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TapGoods (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tapgoods_cancel_subscription`: Cancel the paid plan. Cancel every paid TapGoods subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tapgoods\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TapGoods in Claude or ChatGPT?

See which rentals start soon and what is unpaid. Review the rentals of one customer. Check stock before you confirm a customer. Check a location and its pick list status. Compare product prices across locations. See [what you can do](https://usefulapi.io/tapgoods/#uses) for the details.

### Is this an official TapGoods product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TapGoods. The server calls the TapGoods API with your own TapGoods access, so it sees only the data that your account can see.

### How do I connect TapGoods to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TapGoods by UsefulAPI** and the URL `https://tapgoods.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **TapGoods PRO API key**. Then turn on **TapGoods by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tapgoods https://tapgoods.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tapgoods/#connect).

### How do I connect TapGoods to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TapGoods by UsefulAPI** and the URL `https://tapgoods.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **TapGoods PRO API key**. Then install **TapGoods by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TapGoods MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **TapGoods PRO API key**. See [Before you connect](https://usefulapi.io/tapgoods/#setup) for where to find it.

### Do I put my TapGoods key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **TapGoods PRO API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TapGoods credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TapGoods API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TapGoods.

### Can the AI change my TapGoods data?

All 7 TapGoods tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tapgoods_usage_status` is free). They do not change the limits of the TapGoods API, which still apply. Each subscription covers this TapGoods server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tapgoods_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tapgoods_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tapgoods_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TapGoods tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tapgoods_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TapGoods MCP server page](https://usefulapi.io/tapgoods/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
