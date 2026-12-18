# Redo MCP server

> Read returns, orders, stock and invoices; comment on returns and set return status in Redo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Redo).

- Server URL: https://redo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/redo/

## Connect Redo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Redo by UsefulAPI, URL https://redo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Redo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fredo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http redo https://redo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install redo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Redo by UsefulAPI' https://redo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add redo --url https://redo.usefulapi.io/mcp`, then `codex mcp login redo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Redo by UsefulAPI, URL https://redo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Redo by UsefulAPI, URL https://redo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://redo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store ID** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the API client in the Redo Dashboard → **Settings → Developer → Add API Client**. Copy the secret: Redo shows it only once. Find the Store ID in the same page under **General**. Grant the scopes you need (for example returns_read, returns_write, orders_read, inventory_read). The Store ID identifies your account. Your secret is used only to call the API on your behalf; it is never shown to anyone.

## Example requests

- Which returns are waiting for review, and how old is the oldest one?
- Show me the return for order #1025 and its current status.
- Which products are low on stock at our main warehouse?
- Add a comment to return ret\_123 that the item arrived damaged.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Redo server only.

## Tools (23)

### Read only (16)

- `redo_list_returns`: List returns. List returns for the store, most recent first, with the orders they belong to. Filter by status, type, order name or update time. Needs returns\_read.
- `redo_get_return`: Get a return. Get one return by id with its details. Needs returns\_read.
- `redo_get_return_status`: Get return status. Get the current status of one return. Needs returns\_read.
- `redo_list_return_tags`: List return tags. List every return tag defined for the store. Needs returns\_read.
- `redo_get_order`: Get an order. Get one order with its fulfillments. The order id can be the external order id you gave Redo, the internal Redo order id, or a Shopify order name such as #1001. Needs orders\_read.
- `redo_get_customer`: Get a customer. Get a customer profile by email address, with custom fields. Needs customers\_read.
- `redo_list_inventory_items`: List inventory items. List in-stock inventory items (on-hand quantity above zero), most recently updated first. Filter by location, SKU, kind or lot number. Needs inventory\_read.
- `redo_get_inventory_item`: Get an inventory item. Get one in-stock inventory item by id. Needs inventory\_read.
- `redo_list_inventory_levels`: List inventory levels. List inventory levels: the total quantity of a product at one location, most recently updated first. Needs inventory\_read.
- `redo_get_inventory_level`: Get an inventory level. Get one inventory level by id, with external ids and the product UPC. Needs inventory\_read.
- `redo_list_inbound_shipments`: List inbound shipments. List inbound shipments: stock in transit to or received at a location, most recently updated first. Needs inbound\_shipments\_read.
- `redo_get_inbound_shipment`: Get an inbound shipment. Get one inbound shipment with purchase orders, transfer orders, volume and item discrepancies. Needs inbound\_shipments\_read.
- `redo_list_invoices`: List invoices. List the store's invoices. Needs invoices\_read.
- `redo_list_bundles`: List bundles. List the bundles stored for the store, with the SKU and name of each product in them.
- `redo_list_webhooks`: List webhooks. List the webhook subscriptions of the store. Needs webhooks\_read.
- `redo_list_checkout_experiences`: List checkout experiences. List the store's checkout experiences with a summary of each one's shipping methods (summaries only, no prices).

### Changes data (3)

- `redo_create_return_comment`: Add a return comment. Add a text comment to a return, visible to the store team in Redo. It cannot be edited or removed through this tool. Needs returns\_write.
- `redo_update_return_status`: Update return status. Change a return's status to open (approved, awaiting shipment), complete, flagged or rejected. The reset status 'deleted' is not offered here. Changes what the shopper sees. Needs returns\_write.
- `redo_upsert_customer`: Create or update a customer. Create a customer, or update the profile with this email address. Only the fields you send change. Needs customers\_write.

### Your UsefulAPI plan (4)

- `redo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `redo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Redo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `redo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Redo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `redo_cancel_subscription`: Cancel the paid plan. Cancel every paid Redo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run redo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Redo in Claude or ChatGPT?

Work through the returns waiting for review. Look up an order by its number. Read or update a customer profile by email. Check stock levels at a warehouse. Track stock on inbound shipments. Comment on a return or set its status. See [what you can do](https://usefulapi.io/redo/#uses) for the details.

### Is this an official Redo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Redo. The server calls the Redo API with your own Redo access, so it sees only the data that your account can see.

### How do I connect Redo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Redo by UsefulAPI** and the URL `https://redo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Store ID** and **API secret**. Then turn on **Redo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http redo https://redo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/redo/#connect).

### How do I connect Redo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Redo by UsefulAPI** and the URL `https://redo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Store ID** and **API secret**. Then install **Redo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Redo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Store ID** and **API secret**. See [Before you connect](https://usefulapi.io/redo/#setup) for where to find them.

### Do I put my Redo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Store ID** and **API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Redo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Redo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Redo.

### Can the AI change my Redo data?

Yes, if you approve it. 3 of the 19 Redo tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`redo_usage_status` is free). They do not change the limits of the Redo API, which still apply. Each subscription covers this Redo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `redo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `redo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `redo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Redo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `redo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Redo MCP server page](https://usefulapi.io/redo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
