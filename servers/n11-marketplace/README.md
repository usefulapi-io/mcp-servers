# n11 MCP server

> Read products and shipment packages, confirm order lines in n11. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by n11).

- Server URL: https://n11-marketplace.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/n11-marketplace/

## Connect n11 to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name n11 by UsefulAPI, URL https://n11-marketplace.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=n11%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fn11-marketplace.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http n11-marketplace https://n11-marketplace.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install n11-marketplace@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'n11 by UsefulAPI' https://n11-marketplace.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add n11-marketplace --url https://n11-marketplace.usefulapi.io/mcp`, then `codex mcp login n11-marketplace`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name n11 by UsefulAPI, URL https://n11-marketplace.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name n11 by UsefulAPI, URL https://n11-marketplace.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://n11-marketplace.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **n11 API Key** and **n11 API Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create API credentials in n11 Seller Office → Account → API Accounts. n11 issues the API Secret to your seller account email. Your credentials are used only to access your own seller account and are never shown to anyone.

## Example requests

- List my n11 products that are out of stock.
- Show me today's shipment packages that are waiting for confirmation.
- Confirm order line 426659152 for fulfillment.
- Summarize package activity by status for the last 30 days.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this n11 server only.

## Tools (8)

### Read only (3)

- `n11marketplace_list_products`: List seller products. List products from the connected n11 seller account. Supports product id, seller stock code, status, category and brand filters.
- `n11marketplace_list_shipment_packages`: List shipment packages. Read the seller's n11 order packages, including package status, shipping and billing fields, buyer contact/address fields, product lines and amounts. By default n11 returns sender=SELLER; choose sender=n11 or ALL to include n11depom warehouse packages. A single date window must be no wider than 14 days because n11 may truncate wider date ranges to 15 days before endDate. n11: GET /rest/delivery/v1/shipmentPackages. Dates are Unix milliseconds in GMT+3; the API supports at most 600 calls per minute.
- `n11marketplace_order_report`: Order activity report. Compute order package counts and item quantities by status or month from all n11 sender types, for a real date range up to 280 days. n11 can truncate wide date windows, so the report reads disjoint 14-day windows, up to 20 pages of 100 packages across the whole report. If the page cap or a paging shift prevents full coverage, complete is false and read\_period shows the last fully covered date; unread\_from identifies where to continue. Rows are sorted by package count, then item quantity, so the Free preview surfaces busiest groups. Does not sum money or combine currencies. n11: GET /rest/delivery/v1/shipmentPackages. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (1)

- `n11marketplace_confirm_order_line`: Confirm one order line. Confirm exactly one n11 order line by moving it to Picking. n11 only accepts eligible lines whose item-level status is Created (lines\[\].orderItemLineItemStatusName), even when the package status differs. This accepts the item for fulfillment and changes its status. The line id comes from lines\[\].orderLineId in n11marketplace\_list\_shipment\_packages.

### Your UsefulAPI plan (4)

- `n11marketplace_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `n11marketplace_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the n11 tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `n11marketplace_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for n11 (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `n11marketplace_cancel_subscription`: Cancel the paid plan. Cancel every paid n11 subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run n11marketplace\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with n11 in Claude or ChatGPT?

Find products that need attention. Review shipment packages for a date range. Confirm an eligible order line for fulfillment. Summarize package activity by status or month. See [what you can do](https://usefulapi.io/n11-marketplace/#uses) for the details.

### Is this an official n11 product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by n11. The server calls the n11 API with your own n11 access, so it sees only the data that your account can see.

### How do I connect n11 to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **n11 by UsefulAPI** and the URL `https://n11-marketplace.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **n11 API Key** and **n11 API Secret**. Then turn on **n11 by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http n11-marketplace https://n11-marketplace.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/n11-marketplace/#connect).

### How do I connect n11 to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **n11 by UsefulAPI** and the URL `https://n11-marketplace.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **n11 API Key** and **n11 API Secret**. Then install **n11 by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted n11 MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **n11 API Key** and **n11 API Secret**. See [Before you connect](https://usefulapi.io/n11-marketplace/#setup) for where to find them.

### Do I put my n11 key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **n11 API Key** and **n11 API Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my n11 credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the n11 API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in n11.

### Can the AI change my n11 data?

Yes, if you approve it. 1 of the 4 n11 tools can create or change data. The other 3 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`n11marketplace_usage_status` is free). They do not change the limits of the n11 API, which still apply. Each subscription covers this n11 server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `n11marketplace_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `n11marketplace_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `n11marketplace_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a n11 tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `n11marketplace_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [n11 MCP server page](https://usefulapi.io/n11-marketplace/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
