# Zoho Inventory MCP server

> Read items, orders, invoices and bills; create contacts and sales orders in Zoho Inventory. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Zoho Inventory).

- Server URL: https://zoho-inventory.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/zoho-inventory/

## Connect Zoho Inventory to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Zoho Inventory by UsefulAPI, URL https://zoho-inventory.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zoho%20Inventory%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fzoho-inventory.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http zoho-inventory https://zoho-inventory.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install zoho-inventory@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Zoho Inventory by UsefulAPI' https://zoho-inventory.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add zoho-inventory --url https://zoho-inventory.usefulapi.io/mcp`, then `codex mcp login zoho-inventory`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Zoho Inventory by UsefulAPI, URL https://zoho-inventory.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Zoho Inventory by UsefulAPI, URL https://zoho-inventory.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://zoho-inventory.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Zoho data centre**, then sign in with your Zoho Inventory account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Pick the region where your Zoho account is hosted: the United States, the European Union, India, Australia, Japan, Canada, Saudi Arabia or China. This server reads your items, contacts, sales orders, invoices, purchase orders and bills, creates contacts and sales orders, and confirms sales orders, when you ask it to. It can do only what your Zoho user may do in Zoho Inventory. You can revoke access any time in Zoho → Settings → Connected apps.

## Example requests

- Which items are low on stock, and what is the stock on hand for SKU-1042?
- List the sales orders for Acme Ltd and show the open ones.
- Create a sales order for Anna Novak: 3 units of item 982000000567050 at 80 EUR each.
- Find the vendor bills that are still open.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Zoho Inventory server only.

## Tools (19)

### Read only (12)

- `zohoinventory_list_organizations`: List organizations. List the Zoho Inventory organizations this sign-in can see, with their organization\_id. Call it first when you need an organization\_id other than the default.
- `zohoinventory_list_items`: List items. List items (SKU, name, rate, status). Filter by status or free text. For stock on hand, get one item with zohoinventory\_get\_item.
- `zohoinventory_get_item`: Get an item. Get one item with its rates, stock on hand, units, tax and warehouse stock.
- `zohoinventory_list_contacts`: List contacts. List customers and vendors (name, company, type, status). Use search\_text to find one by name.
- `zohoinventory_get_contact`: Get a contact. Get one customer or vendor with its contact persons, addresses, payment terms and balances.
- `zohoinventory_list_salesorders`: List sales orders. List sales orders (number, customer, date, status, total).
- `zohoinventory_get_salesorder`: Get a sales order. Get one sales order with its line items, taxes, totals, shipment and status.
- `zohoinventory_list_invoices`: List invoices. List invoices (number, customer, date, due date, status, totals, balance). Filter by status, customer or free text.
- `zohoinventory_get_invoice`: Get an invoice. Get one invoice with its line items, taxes, total amount paid, balance, status and the customer.
- `zohoinventory_list_purchaseorders`: List purchase orders. List purchase orders, including drafts (number, vendor, date, status, total).
- `zohoinventory_get_purchaseorder`: Get a purchase order. Get one purchase order with its line items, vendor, totals and status.
- `zohoinventory_list_bills`: List bills. List vendor bills (number, vendor, date, due date, status, total, balance).

### Changes data (3)

- `zohoinventory_create_contact`: Create a contact. Create a customer or a vendor. Writes one contact record in Zoho Inventory.
- `zohoinventory_create_salesorder`: Create a sales order. Create a sales order for a customer with one or more line items. Zoho saves it as a draft until it is confirmed.
- `zohoinventory_confirm_salesorder`: Confirm a sales order. Mark a draft sales order as confirmed. Confirming does not ship or invoice it.

### Your UsefulAPI plan (4)

- `zohoinventory_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `zohoinventory_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Zoho Inventory tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `zohoinventory_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Zoho Inventory (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `zohoinventory_cancel_subscription`: Cancel the paid plan. Cancel every paid Zoho Inventory subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run zohoinventory\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Zoho Inventory in Claude or ChatGPT?

Check stock on hand of an item. Review sales orders and their lines. Create a sales order and confirm it. Track open invoices and vendor bills. Add a new customer or vendor. See [what you can do](https://usefulapi.io/zoho-inventory/#uses) for the details.

### Is this an official Zoho Inventory product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Zoho Inventory. The server calls the Zoho Inventory API with your own Zoho Inventory access, so it sees only the data that your account can see.

### How do I connect Zoho Inventory to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Zoho Inventory by UsefulAPI** and the URL `https://zoho-inventory.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Zoho data centre**, then sign in to **Zoho Inventory** and approve the access. Then turn on **Zoho Inventory by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http zoho-inventory https://zoho-inventory.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/zoho-inventory/#connect).

### How do I connect Zoho Inventory to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Zoho Inventory by UsefulAPI** and the URL `https://zoho-inventory.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Zoho data centre**, then sign in to **Zoho Inventory** and approve the access. Then install **Zoho Inventory by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Zoho Inventory MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Zoho Inventory account. You sign in to Zoho Inventory and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your **Zoho data centre**, then sign in with your Zoho Inventory account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Zoho Inventory credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Zoho Inventory API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Zoho Inventory at any time.

### Can the AI change my Zoho Inventory data?

Yes, if you approve it. 3 of the 15 Zoho Inventory tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`zohoinventory_usage_status` is free). They do not change the limits of the Zoho Inventory API, which still apply. Each subscription covers this Zoho Inventory server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `zohoinventory_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `zohoinventory_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `zohoinventory_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Zoho Inventory tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `zohoinventory_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Zoho Inventory MCP server page](https://usefulapi.io/zoho-inventory/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
