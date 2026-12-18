# Zenfulfillment MCP server

> Read Zenfulfillment orders and stock; import or cancel orders and mark returns done. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zenfulfillment).

- Server URL: https://zenfulfillment.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zenfulfillment/

## Connect Zenfulfillment to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zenfulfillment by UsefulAPI, URL https://zenfulfillment.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zenfulfillment%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzenfulfillment.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zenfulfillment https://zenfulfillment.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zenfulfillment@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zenfulfillment by UsefulAPI' https://zenfulfillment.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zenfulfillment --url https://zenfulfillment.usefulapi.io/mcp`, then `codex mcp login zenfulfillment`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zenfulfillment by UsefulAPI, URL https://zenfulfillment.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zenfulfillment by UsefulAPI, URL https://zenfulfillment.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zenfulfillment.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zenfulfillment API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Zenfulfillment support issues API keys: write to support@zenfulfillment.com and ask for an API key for your account. Use Production for your live warehouse, or Test mode for a test key (it does not touch live data or your shop). Requested order, buyer and return records pass to your chosen AI client and its LLM provider. When requested, tools can create or update orders that trigger paid fulfillment and shipping, cancel eligible orders, or mark returns done (status only; no refund is paid). Ask Zenfulfillment to revoke or replace this key to stop vendor access. Billing is per key and environment; rotating the key starts a new usage and billing identity.

## Example requests

- Which orders are still pending or stuck with an invalid address?
- Show the tracking numbers for the orders shipped this week.
- Which SKUs have fewer than 20 units on stock?
- List the returns the warehouse processed this month that are not yet marked refunded.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per API key and environment, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per API key and environment, 100,000 tool calls / month
- Max: $95/mo · $950/yr per API key and environment, 1,000,000 tool calls / month

Each paid plan covers this Zenfulfillment server only.

## Tools (13)

### Read only (6)

- `zenfulfillment_list_orders`: List orders. List or search the fulfillment orders of this Zenfulfillment account (warehouse pick/pack/ship), with status, order reference, shop order number, totals, shipping and billing address, the products ordered/shipped and shipments (tracking number, carrier). Filter by ONE status, created/updated time or free text. The export has one row per product line; rows are grouped into orders. Paging: pass next\_page back as page; an empty page is the end.
- `zenfulfillment_get_order`: Get order. One order by its EXTERNAL reference, i.e. the order number from the connected shop or from your own import (for example 332-11-5599), with addresses, products with quantities (ordered, shipped, returned, refunded) and shipments with tracking numbers. Not the ZF reference: use zenfulfillment\_list\_orders with query for that.
- `zenfulfillment_list_stock`: List stock levels. Stock on hand in the Zenfulfillment warehouse per SKU (sku, quantity\_on\_stock). Filter by SKU text and/or a maximum quantity to find low stock (then sorted lowest first).
- `zenfulfillment_list_inventory_shipments`: List inbound shipments. List inbound inventory shipments (goods you sent to the warehouse) with reference, SKU lines, announced quantity, quantity arrived and note. Filter by ONE status, created/updated time or free text (ZF number, tracking code, type). Rows are grouped per shipment. Paging as in list\_orders.
- `zenfulfillment_get_inventory_shipment`: Get inbound shipment. One inbound inventory shipment by its ZF reference (for example ZF01123700): SKU lines with announced and arrived quantities and the note.
- `zenfulfillment_list_returns`: List returns. List returns processed by the warehouse (PROCESSED = received, DONE = marked refunded), with the return's `_id` (needed by zenfulfillment\_mark\_return\_done), ZF reference, note, products with quantity, reason, condition and whether they were actually returned, and the original order. Filter by ONE status, time or free text. Paging as in list\_orders.

### Changes data (3)

- `zenfulfillment_import_order`: Create or update an order. WRITE: send ONE order to the Zenfulfillment warehouse for picking, packing and shipping to the given address (fulfillment and shipping fees apply per the contract). The reference is your own order number: a reference that already exists UPDATES that order instead of creating a new one. Each item becomes one CSV row (Reference;Date;Name;Company;Street1;Street2;Zip Code;City;Region;Country;Email;Phone;SKU;Quantity). Use SKUs from zenfulfillment\_list\_stock. Check the address with the user first. In test mode nothing ships.
- `zenfulfillment_cancel_orders`: Cancel orders. WRITE, cannot be undone: cancel orders by reference (up to 50). Only orders that can still be cancelled (before the warehouse has packed or shipped them) are cancelled; the others come back in `errors`. Confirm the references with the user first.
- `zenfulfillment_mark_return_done`: Mark return as refunded. WRITE: set a return's status to DONE (refunded) in Zenfulfillment. Zenfulfillment only records the status; refund the customer in your shop yourself. Use the `_id` from zenfulfillment\_list\_returns (not the ZF reference). Cannot be set back through the API.

### Your UsefulAPI plan (4)

- `zenfulfillment_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zenfulfillment_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zenfulfillment tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zenfulfillment_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zenfulfillment (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zenfulfillment_cancel_subscription`: Cancel the paid plan. Cancel every paid Zenfulfillment subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zenfulfillment\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zenfulfillment in Claude or ChatGPT?

Track orders and shipments. Find low-stock SKUs. Check inbound deliveries. Send an order for fulfillment. Mark a processed return done. See [what you can do](https://usefulapi.io/zenfulfillment/#uses) for the details.

### Is this an official Zenfulfillment product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zenfulfillment. The server calls the Zenfulfillment API with your own Zenfulfillment access, so it sees only the data that your account can see.

### How do I connect Zenfulfillment to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zenfulfillment by UsefulAPI** and the URL `https://zenfulfillment.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zenfulfillment API key** and **Environment**. Then turn on **Zenfulfillment by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zenfulfillment https://zenfulfillment.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zenfulfillment/#connect).

### How do I connect Zenfulfillment to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zenfulfillment by UsefulAPI** and the URL `https://zenfulfillment.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zenfulfillment API key** and **Environment**. Then install **Zenfulfillment by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zenfulfillment MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Zenfulfillment API key** and **Environment**. See [Before you connect](https://usefulapi.io/zenfulfillment/#setup) for where to find them.

### Do I put my Zenfulfillment key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Zenfulfillment API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zenfulfillment credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zenfulfillment API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Zenfulfillment.

### Can the AI change my Zenfulfillment data?

Yes, if you approve it. 3 of the 9 Zenfulfillment tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zenfulfillment_usage_status` is free). They do not change the limits of the Zenfulfillment API, which still apply. Each subscription covers this Zenfulfillment server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zenfulfillment_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zenfulfillment_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zenfulfillment_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zenfulfillment tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zenfulfillment_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zenfulfillment MCP server page](https://usefulapi.io/zenfulfillment/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
