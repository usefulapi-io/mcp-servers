# ReturnLogic MCP server

> Read returns, orders and products; flag returns and mark items received in ReturnLogic. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ReturnLogic).

- Server URL: https://returnlogic.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/returnlogic/

## Connect ReturnLogic to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ReturnLogic by UsefulAPI, URL https://returnlogic.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ReturnLogic%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Freturnlogic.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http returnlogic https://returnlogic.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install returnlogic@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ReturnLogic by UsefulAPI' https://returnlogic.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add returnlogic --url https://returnlogic.usefulapi.io/mcp`, then `codex mcp login returnlogic`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ReturnLogic by UsefulAPI, URL https://returnlogic.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ReturnLogic by UsefulAPI, URL https://returnlogic.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://returnlogic.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ReturnLogic API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In ReturnLogic open **Settings → Applications → Private** and generate a token. It stays valid until you revoke it there. Your token is used only to call the ReturnLogic API on your behalf; it is never shown to anyone.

## Example requests

- Which returns are waiting for my action right now?
- Show me all refund returns requested this week and their reasons.
- Look up the return for order #1042 and tell me what has been received.
- Flag RMA 5120 with the comment 'customer called, damaged item'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this ReturnLogic server only.

## Tools (22)

### Read only (15)

- `returnlogic_list_rmas`: List returns (RMAs). List return merchandise authorizations (RMAs, i.e. customer returns) with workflow status, return type (refund, exchange, warranty, giftcard), items, customer email and order. Filter by status, type, reason, email, order, date range, flags or 'requires action'.
- `returnlogic_count_rmas`: Count returns (RMAs). Count RMAs matching the same filters as returnlogic\_list\_rmas (for example how many returns are Requested or require action).
- `returnlogic_get_rma`: Get return (RMA). One RMA by id: status, comments, order link, shopper and warehouse addresses, items with quantities, reasons, approval/receipt state, labels and timeline.
- `returnlogic_get_rma_item_type_history`: Get return type history of an RMA item. The history of return-type changes (e.g. refund changed to exchange) of one RMA item.
- `returnlogic_get_rma_metafields`: Get RMA metafields. Custom metafields (key, value, reportable) stored on an RMA.
- `returnlogic_get_rma_item_metafields`: Get RMA item metafields. Custom metafields stored on one item of an RMA.
- `returnlogic_list_orders`: List orders. List orders known to ReturnLogic (synced from the store) with items, customer, amounts and statuses. Filter by order number/name, email, date range or financial status.
- `returnlogic_count_orders`: Count orders. Count orders matching the same filters as returnlogic\_list\_orders.
- `returnlogic_get_order`: Get order. One order by ReturnLogic order id (rlOrderId) with its line items, addresses and statuses.
- `returnlogic_list_customers`: List customers. List customers, or find one by email or external customer id.
- `returnlogic_get_customer`: Get customer. One customer by ReturnLogic customer id (rlCustomerId).
- `returnlogic_list_products`: List products. List products with their variants (SKUs, barcodes). Filter by SKU, category id, status or external (store) product ids.
- `returnlogic_count_products`: Count products. Count products matching a SKU, category or status filter.
- `returnlogic_get_product`: Get product. One product by ReturnLogic product id (rlProductId) with its variants.
- `returnlogic_list_product_categories`: List product categories. List product categories (used for return rules). Search by name or external category ids.

### Changes data (3)

- `returnlogic_flag_rma`: Flag an RMA. WRITE: flag an RMA so the team can filter for it, with an optional comment. A flag cannot be removed afterwards. It sends nothing to the customer.
- `returnlogic_mark_rma_items_received`: Mark RMA items received. WRITE: record the warehouse receipt of one or more RMA items (received true/false, optional disposition code that must already exist in ReturnLogic). When every item is received the RMA becomes Received, and if the store uses Automated Processing for Received, the RMA may then be processed automatically (refund, exchange or gift card issued, and the customer notified by ReturnLogic). Use only on the operator's instruction.
- `returnlogic_add_rma_metafields`: Add RMA metafields. WRITE: add custom metafields (key/value notes or reference numbers) to an RMA. A key can be used once per RMA. 'reportable' true makes the field visible on RMAs and reports; false keeps it API-only. Nothing is sent to the customer.

### Your UsefulAPI plan (4)

- `returnlogic_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `returnlogic_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ReturnLogic tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `returnlogic_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ReturnLogic (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `returnlogic_cancel_subscription`: Cancel the paid plan. Cancel every paid ReturnLogic subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run returnlogic\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ReturnLogic in Claude or ChatGPT?

Find returns that need action. Review one return and its history. Look up an order and its customer. Check products and return categories. Flag a return for the team. Mark return items received. See [what you can do](https://usefulapi.io/returnlogic/#uses) for the details.

### Is this an official ReturnLogic product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ReturnLogic. The server calls the ReturnLogic API with your own ReturnLogic access, so it sees only the data that your account can see.

### How do I connect ReturnLogic to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ReturnLogic by UsefulAPI** and the URL `https://returnlogic.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ReturnLogic API token**. Then turn on **ReturnLogic by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http returnlogic https://returnlogic.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/returnlogic/#connect).

### How do I connect ReturnLogic to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ReturnLogic by UsefulAPI** and the URL `https://returnlogic.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ReturnLogic API token**. Then install **ReturnLogic by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ReturnLogic MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ReturnLogic API token**. See [Before you connect](https://usefulapi.io/returnlogic/#setup) for where to find it.

### Do I put my ReturnLogic key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ReturnLogic API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ReturnLogic credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ReturnLogic API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ReturnLogic.

### Can the AI change my ReturnLogic data?

Yes, if you approve it. 3 of the 18 ReturnLogic tools can create or change data. The other 15 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`returnlogic_usage_status` is free). They do not change the limits of the ReturnLogic API, which still apply. Each subscription covers this ReturnLogic server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `returnlogic_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `returnlogic_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `returnlogic_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ReturnLogic tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `returnlogic_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ReturnLogic MCP server page](https://usefulapi.io/returnlogic/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
