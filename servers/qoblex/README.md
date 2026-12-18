# Qoblex MCP server

> Read products, stock levels, sale and purchase orders, customers and suppliers in Qoblex. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Qoblex).

- Server URL: https://qoblex.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/qoblex/

## Connect Qoblex to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Qoblex by UsefulAPI, URL https://qoblex.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Qoblex%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fqoblex.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http qoblex https://qoblex.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install qoblex@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Qoblex by UsefulAPI' https://qoblex.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add qoblex --url https://qoblex.usefulapi.io/mcp`, then `codex mcp login qoblex`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Qoblex by UsefulAPI, URL https://qoblex.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Qoblex by UsefulAPI, URL https://qoblex.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://qoblex.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qoblex API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in Qoblex → **Account Settings → API Access**. The API is a paid add-on on the Starter and Business plans. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which products are running low on stock, and which sale orders are waiting for them?
- List the open sale orders created this week with their status and totals.
- Show the open purchase orders for supplier 42 and when they were created.
- What is the current stock of variant 4821, including incoming stock?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Qoblex server only.

## Tools (18)

### Read only (14)

- `qoblex_get_current_user`: Get the current user. Return the user that owns the API key: id, name, email, timezone and permissions. Good first call to confirm the connection.
- `qoblex_get_account`: Get account details. Return the Qoblex account (company) details and settings for this key.
- `qoblex_list_products`: List products. List products in the catalogue, with optional filters, sorting and related records (variants, images, mappings).
- `qoblex_get_product`: Get a product. Return one product by id, optionally with related records expanded.
- `qoblex_list_variants`: List product variants. List product variants (the stock-keeping level: size, colour, SKU), with optional filters and sorting.
- `qoblex_get_variant_inventory`: Get variant inventory. Return the stock levels for one product variant, including incoming stock.
- `qoblex_list_sale_orders`: List sale orders. List sale orders with their line items, shipments, invoices and status. Filter by status (Quote, Open, Closed, Canceled) and by creation or update date.
- `qoblex_get_sale_order`: Get a sale order. Return one sale order by id, with line items, status and related records when expanded.
- `qoblex_list_purchase_orders`: List purchase orders. List purchase orders sent to suppliers, with optional filters, sorting and related records (for example the supplier).
- `qoblex_get_purchase_order`: Get a purchase order. Return one purchase order by id, optionally with related records expanded.
- `qoblex_list_customers`: List customers. List customers, with optional filters and sorting.
- `qoblex_get_customer`: Get a customer. Return one customer by id.
- `qoblex_list_suppliers`: List suppliers. List suppliers, with optional filters and sorting.
- `qoblex_get_supplier`: Get a supplier. Return one supplier by id.

### Your UsefulAPI plan (4)

- `qoblex_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `qoblex_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Qoblex tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `qoblex_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Qoblex (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `qoblex_cancel_subscription`: Cancel the paid plan. Cancel every paid Qoblex subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run qoblex\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Qoblex in Claude or ChatGPT?

Find products that are low on stock. Check open sale orders. Review purchase orders for a supplier. Look up a customer record. Confirm the account and the API user. See [what you can do](https://usefulapi.io/qoblex/#uses) for the details.

### Is this an official Qoblex product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Qoblex. The server calls the Qoblex API with your own Qoblex access, so it sees only the data that your account can see.

### How do I connect Qoblex to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Qoblex by UsefulAPI** and the URL `https://qoblex.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Qoblex API key**. Then turn on **Qoblex by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http qoblex https://qoblex.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/qoblex/#connect).

### How do I connect Qoblex to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Qoblex by UsefulAPI** and the URL `https://qoblex.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Qoblex API key**. Then install **Qoblex by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Qoblex MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Qoblex API key**. See [Before you connect](https://usefulapi.io/qoblex/#setup) for where to find it.

### Do I put my Qoblex key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Qoblex API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Qoblex credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Qoblex API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Qoblex.

### Can the AI change my Qoblex data?

All 14 Qoblex tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`qoblex_usage_status` is free). They do not change the limits of the Qoblex API, which still apply. Each subscription covers this Qoblex server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `qoblex_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `qoblex_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `qoblex_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Qoblex tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `qoblex_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Qoblex MCP server page](https://usefulapi.io/qoblex/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
