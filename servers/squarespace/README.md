# Squarespace MCP server

> Read orders, products, stock and discounts; add shipments and adjust stock in Squarespace. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Squarespace).

- Server URL: https://squarespace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/squarespace/

## Connect Squarespace to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Squarespace by UsefulAPI, URL https://squarespace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Squarespace%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsquarespace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http squarespace https://squarespace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install squarespace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Squarespace by UsefulAPI' https://squarespace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add squarespace --url https://squarespace.usefulapi.io/mcp`, then `codex mcp login squarespace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Squarespace by UsefulAPI, URL https://squarespace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Squarespace by UsefulAPI, URL https://squarespace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://squarespace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Squarespace Commerce API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Squarespace → **Settings → Advanced → Developer API Keys**. Creating a key needs the Commerce Advanced plan. Choose the Commerce APIs and the permission level you need (Read Only or Read/Write). Squarespace shows the key once. It is used only to call the API for your site and to derive a private account id.

## Example requests

- Which orders are still waiting to be fulfilled, and how old are they?
- How many units of each product variant do we have left in stock?
- Show the transactions for order 6123abc from last week.
- Mark order 6123abc as shipped with tracking number 1Z999 and notify the customer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Squarespace server only.

## Tools (18)

### Read only (12)

- `squarespace_get_site_info`: Get site info. Get basic details (id, site title, language, currency, time zone, location) of the website that owns the configured API key. Good first call.
- `squarespace_list_orders`: List orders. List orders (one page per call). Filter by update window, fulfillment status (PENDING, FULFILLED, CANCELED) or payment states.
- `squarespace_get_order`: Get an order. Get one order by id: line items, totals, addresses, payments and fulfillments.
- `squarespace_list_products`: List products. List products with their variants, up to 50 per page, ordered by last modification. Search by text or update window.
- `squarespace_get_products`: Get products. Get up to 50 products by id, with variants and images.
- `squarespace_list_inventory`: List inventory. List stock levels for every product variant (up to 50 per page). Each item is finite (a count) or unlimited (not tracked).
- `squarespace_get_inventory`: Get inventory for variants. Get stock levels for up to 50 variant ids.
- `squarespace_list_transactions`: List transactions. List payment and refund transactions (up to 50 per page), by update window or order id. Transactions hold payment records and customer email.
- `squarespace_get_transactions`: Get transactions. Get up to 50 transactions by document id.
- `squarespace_list_store_pages`: List store pages. List the store pages of the site, one page per call.
- `squarespace_list_contacts`: List contacts. List the site's contacts, one page per call. Contacts hold personal data.
- `squarespace_list_discounts`: List discounts. List discount codes and automatic discounts on the site, filtered by status or search text.

### Changes data (2)

- `squarespace_adjust_inventory`: Adjust inventory. Change stock levels of variants in one atomic request: add (increments), remove (decrements), set an exact count (set\_quantities), or mark unlimited (set\_unlimited). Changes the live store stock. Reuse the same idempotency\_key only to retry the same adjustment.
- `squarespace_fulfill_order`: Add shipment to an order. Add one or more shipments (carrier, service, ship date, tracking number) to an order and mark it fulfilled. With should\_send\_notification true, Squarespace emails the customer the tracking details. This write is not retried: if it fails, check the order before you retry.

### Your UsefulAPI plan (4)

- `squarespace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `squarespace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Squarespace tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `squarespace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Squarespace (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `squarespace_cancel_subscription`: Cancel the paid plan. Cancel every paid Squarespace subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run squarespace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Squarespace in Claude or ChatGPT?

Find orders waiting to be fulfilled. Check stock levels. Review payments and refunds. Ship an order with tracking. Correct a stock count. Review discount codes. See [what you can do](https://usefulapi.io/squarespace/#uses) for the details.

### Is this an official Squarespace product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Squarespace. The server calls the Squarespace API with your own Squarespace access, so it sees only the data that your account can see.

### How do I connect Squarespace to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Squarespace by UsefulAPI** and the URL `https://squarespace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Squarespace Commerce API key**. Then turn on **Squarespace by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http squarespace https://squarespace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/squarespace/#connect).

### How do I connect Squarespace to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Squarespace by UsefulAPI** and the URL `https://squarespace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Squarespace Commerce API key**. Then install **Squarespace by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Squarespace MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Squarespace Commerce API key**. See [Before you connect](https://usefulapi.io/squarespace/#setup) for where to find it.

### Do I put my Squarespace key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Squarespace Commerce API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Squarespace credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Squarespace API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Squarespace.

### Can the AI change my Squarespace data?

Yes, if you approve it. 2 of the 14 Squarespace tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`squarespace_usage_status` is free). They do not change the limits of the Squarespace API, which still apply. Each subscription covers this Squarespace server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `squarespace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `squarespace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `squarespace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Squarespace tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `squarespace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Squarespace MCP server page](https://usefulapi.io/squarespace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
