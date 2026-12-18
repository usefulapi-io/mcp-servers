# Back Market MCP server

> Read seller orders, listings and product categories; summarize monthly order sales in Back Market. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Back Market).

- Server URL: https://back-market.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/back-market/

## Connect Back Market to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Back Market by UsefulAPI, URL https://back-market.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Back%20Market%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fback-market.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http back-market https://back-market.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install back-market@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Back Market by UsefulAPI' https://back-market.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add back-market --url https://back-market.usefulapi.io/mcp`, then `codex mcp login back-market`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Back Market by UsefulAPI, URL https://back-market.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Back Market by UsefulAPI, URL https://back-market.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://back-market.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Back Market seller API token** and **Back Market marketplace locale**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

A validated Back Market seller account is required. In Back Market Seller Portal, create an integration and copy its API token. Choose the marketplace locale for your seller account. API calls are sent to the matching official regional host and use that locale. The token is sent only to that region's official Back Market API host, used to derive a private account identifier, and never shown to anyone.

## Example requests

- Show me my newest Back Market seller orders.
- Which listings have low stock or are unpublished?
- Summarize monthly order sales by currency for the last quarter.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Back Market server only.

## Tools (10)

### Read only (6)

- `backmarket_list_orders`: List seller orders. List Back Market seller orders. Use creation/modification date filters and the documented page size (up to 50). Prices are vendor strings in each order's currency.
- `backmarket_get_order`: Get seller order. Retrieve one Back Market seller order by its numeric order ID, including order lines and shipping details.
- `backmarket_list_listings`: List seller listings. List your Back Market listings. Results include SKU, available quantity, price, currency, publication state and listing identifiers.
- `backmarket_get_listing`: Get seller listing. Retrieve one Back Market listing by listing ID. The API documents a UUID listing ID; the legacy numeric listing\_id is deprecated.
- `backmarket_list_categories`: List product categories. Retrieve the Back Market category tree used by seller catalog listings.
- `backmarket_orders_report`: Summarize seller orders. Compute paid and payment-validated orders (states 1, 3, and 9) by creation month and currency. Excludes awaiting-validation, pending-payment, and unpaid orders (states 0, 10, and 8). Sums order `price` (tax inclusive, shipping excluded) and never combines currencies. Reads up to 20 pages of 50 orders because the API only documents exact timestamp filters, not date ranges; `complete` is false if the account has more orders than the pages read or a later page failed. The first five rows contain the most orders; amounts are never ranked or combined across currencies. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Your UsefulAPI plan (4)

- `backmarket_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `backmarket_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Back Market tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `backmarket_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Back Market (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `backmarket_cancel_subscription`: Cancel the paid plan. Cancel every paid Back Market subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run backmarket\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Back Market in Claude or ChatGPT?

Review recent seller orders. Find listings with low stock. Summarize monthly paid order sales. Browse seller catalog categories. See [what you can do](https://usefulapi.io/back-market/#uses) for the details.

### Is this an official Back Market product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Back Market. The server calls the Back Market API with your own Back Market access, so it sees only the data that your account can see.

### How do I connect Back Market to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Back Market by UsefulAPI** and the URL `https://back-market.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Back Market seller API token** and **Back Market marketplace locale**. Then turn on **Back Market by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http back-market https://back-market.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/back-market/#connect).

### How do I connect Back Market to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Back Market by UsefulAPI** and the URL `https://back-market.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Back Market seller API token** and **Back Market marketplace locale**. Then install **Back Market by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Back Market MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Back Market seller API token** and **Back Market marketplace locale**. See [Before you connect](https://usefulapi.io/back-market/#setup) for where to find them.

### Do I put my Back Market key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Back Market seller API token** and **Back Market marketplace locale**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Back Market credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Back Market API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Back Market.

### Can the AI change my Back Market data?

All 6 Back Market tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`backmarket_usage_status` is free). They do not change the limits of the Back Market API, which still apply. Each subscription covers this Back Market server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `backmarket_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `backmarket_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `backmarket_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Back Market tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `backmarket_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Back Market MCP server page](https://usefulapi.io/back-market/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
