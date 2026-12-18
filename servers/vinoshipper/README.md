# Vinoshipper MCP server

> Read orders, products, stock, customers and payouts; add notes and set stock in Vinoshipper. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vinoshipper).

- Server URL: https://vinoshipper.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vinoshipper/

## Connect Vinoshipper to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vinoshipper by UsefulAPI, URL https://vinoshipper.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vinoshipper%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvinoshipper.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vinoshipper https://vinoshipper.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vinoshipper@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vinoshipper by UsefulAPI' https://vinoshipper.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vinoshipper --url https://vinoshipper.usefulapi.io/mcp`, then `codex mcp login vinoshipper`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vinoshipper by UsefulAPI, URL https://vinoshipper.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vinoshipper by UsefulAPI, URL https://vinoshipper.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vinoshipper.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vinoshipper API key** and **Vinoshipper API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create them in Vinoshipper under **Account → Integrations → API Keys → Create New Key** (your account needs ACH enrollment first). The secret is shown only once. The key acts with your account's access, so name it for this connection. Use a dedicated key and revoke it in Vinoshipper to stop vendor access. Customer, order and winery records you request pass to your chosen AI client and its LLM provider. When requested, tools can add customer notes and adjust product inventory. Billing is per Vinoshipper producer account.

## Example requests

- Which orders were placed this week and which are still unshipped?
- Show the order and receipt for order 100234.
- How many bottles of each wine do I have in stock?
- Find the customer jane@example.com and show her club membership and notes.
- List my last five payouts from Vinoshipper.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vinoshipper server only.

## Tools (23)

### Read only (17)

- `vinoshipper_get_producer`: Get producer account. The winery (producer) account this API key belongs to: id, name, website, pickup and local-delivery settings, minimum order quantity, enabled shipping classes and the default shipper.
- `vinoshipper_list_shippers`: List shippers. List the active shippers (inventory locations) of the account, with id and name. Use the ids to filter orders.
- `vinoshipper_list_products`: List products. The product feed of the winery: wines with id, name, vintage, price, availability and per-state availability. Archived and sold-out products are left out unless asked for. Uses the producer id of this API key unless you pass one.
- `vinoshipper_get_product`: Get product. One product from the feed by id (details, price, availability). Uses the producer id of this API key unless you pass one.
- `vinoshipper_get_product_inventory`: Get product inventory. Current inventory of a product (total, and per shipper/location when multi-location inventory is on).
- `vinoshipper_search_orders`: Search orders. Search orders, newest first by default: order number, customer, ship-to address, status, shipping, sale amount, tip and dates. Filter by status, processed or shipped date range, delivery type, channel (cart type), club, shipper, store or order numbers.
- `vinoshipper_get_order`: Get order. One order with products, packs, shipping, taxes, fees, holds, compliance and age-verification details. Pass the order number (for API orders, your own order number).
- `vinoshipper_get_order_receipt`: Get order receipt. The receipt of a completed order: buyer, destination, line items, subtotal, shipping, tax, tip, total charged, payment summary and delivery info.
- `vinoshipper_list_customers`: List customers. Search or filter customers: free-text query (name, email; other filters are then ignored), last-name letter, state, club members only, club ids, club membership status, tag ids, retail or wholesale. Personal data of the winery's customers.
- `vinoshipper_get_customer`: Get customer. One customer: contact details, date of birth, addresses, club memberships, card summary (no card number), stored credit, lifetime orders and value, tags, alerts and age-verification status. Personal data.
- `vinoshipper_list_customer_addresses`: List customer addresses. All addresses on file for a customer (shipping, mailing, others).
- `vinoshipper_list_customer_notes`: List customer notes. Notes on a customer: alert notes, pinned notes and the other notes, newest first, with author and dates.
- `vinoshipper_get_customer_stored_credit`: Get customer stored credit. A customer's stored credit balance.
- `vinoshipper_list_customer_tags`: List customer tags. All customer tags defined on the account (id, name, state). Use the ids to filter customers.
- `vinoshipper_list_club_memberships`: List club membership history. Wine club membership records (joins, changes, cancellations) modified since a date, across all clubs or for one club.
- `vinoshipper_list_payments`: List payments (payouts). Payouts and charges between Vinoshipper and the winery: id, type, payment date, sales amount, adjustments and total. Filter by date.
- `vinoshipper_get_payment`: Get payment statement. One payment statement with the orders and adjustments that make up the payout.

### Changes data (2)

- `vinoshipper_add_customer_note`: Add customer note. WRITE: add a note to a customer's profile (markdown). It is internal to the winery team; it is not emailed to the customer. Notes created this way cannot be deleted by this server. Optionally mark it as an alert or pin it.
- `vinoshipper_update_product_inventory`: Update product inventory. WRITE: set the inventory of a product to a new count. You must pass expected\_inventory (the current count, from vinoshipper\_get\_product\_inventory): Vinoshipper rejects the update when orders or other changes moved the count since, so a stale update cannot overwrite it. Single-location inventory only.

### Your UsefulAPI plan (4)

- `vinoshipper_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vinoshipper_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vinoshipper tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vinoshipper_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vinoshipper (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vinoshipper_cancel_subscription`: Cancel the paid plan. Cancel every paid Vinoshipper subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vinoshipper\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vinoshipper in Claude or ChatGPT?

Check this week's orders. Check stock of each wine. Review a wine club member. Check payouts from Vinoshipper. Add an internal note to a customer. Correct a stock count. See [what you can do](https://usefulapi.io/vinoshipper/#uses) for the details.

### Is this an official Vinoshipper product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vinoshipper. The server calls the Vinoshipper API with your own Vinoshipper access, so it sees only the data that your account can see.

### How do I connect Vinoshipper to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vinoshipper by UsefulAPI** and the URL `https://vinoshipper.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Vinoshipper API key** and **Vinoshipper API secret**. Then turn on **Vinoshipper by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vinoshipper https://vinoshipper.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vinoshipper/#connect).

### How do I connect Vinoshipper to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vinoshipper by UsefulAPI** and the URL `https://vinoshipper.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Vinoshipper API key** and **Vinoshipper API secret**. Then install **Vinoshipper by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vinoshipper MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Vinoshipper API key** and **Vinoshipper API secret**. See [Before you connect](https://usefulapi.io/vinoshipper/#setup) for where to find them.

### Do I put my Vinoshipper key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Vinoshipper API key** and **Vinoshipper API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vinoshipper credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vinoshipper API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Vinoshipper.

### Can the AI change my Vinoshipper data?

Yes, if you approve it. 2 of the 19 Vinoshipper tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vinoshipper_usage_status` is free). They do not change the limits of the Vinoshipper API, which still apply. Each subscription covers this Vinoshipper server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vinoshipper_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vinoshipper_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vinoshipper_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vinoshipper tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vinoshipper_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vinoshipper MCP server page](https://usefulapi.io/vinoshipper/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
