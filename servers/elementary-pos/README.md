# Elementary POS MCP server

> List receipts, stock and customers, edit customers and add stock changes in Elementary POS. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Elementary POS).

- Server URL: https://elementary-pos.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/elementary-pos/

## Connect Elementary POS to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Elementary POS by UsefulAPI, URL https://elementary-pos.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Elementary%20POS%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Felementary-pos.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http elementary-pos https://elementary-pos.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install elementary-pos@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Elementary POS by UsefulAPI' https://elementary-pos.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add elementary-pos --url https://elementary-pos.usefulapi.io/mcp`, then `codex mcp login elementary-pos`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Elementary POS by UsefulAPI, URL https://elementary-pos.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Elementary POS by UsefulAPI, URL https://elementary-pos.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://elementary-pos.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Elementary POS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create or copy the key in the Elementary POS app under **API**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- What were our total sales yesterday, by cash register?
- Which items are low on stock right now?
- Show the cash journal entries for today and who added or removed the cash.
- Find the customer Anna Novak and add the note 'prefers window table'.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Elementary POS server only.

## Tools (25)

### Read only (18)

- `elementarypos_list_receipts`: List receipts. List sales receipts, filtered by date range, last-modified time or cash register. Good for sales summaries.
- `elementarypos_get_receipt`: Get a receipt. Get one receipt with its items, totals, payment type and cashier.
- `elementarypos_list_open_bills`: List open bills. List the open bills (tabs) on the cash registers right now.
- `elementarypos_get_bill`: Get a bill. Get one open bill with its name, total, type and customer.
- `elementarypos_get_order`: Get an order. Get one order (items added to a bill) with its state, quantity and note.
- `elementarypos_list_cash_journal`: List cash journal. List the cash journal: cash added to or removed from the drawer, with amount, note and cashier.
- `elementarypos_list_devices`: List cash register devices. List the cash register devices of the account, with name, model, mode and whether each is active.
- `elementarypos_list_items`: List sales items. List the sales items (products and services) with price, currency, tax id, category and on-sale flag. Optional filter by category.
- `elementarypos_list_categories`: List categories. List the item categories with their parent category and visibility.
- `elementarypos_get_category`: Get a category. Get one item category by id.
- `elementarypos_get_tax_settings`: Get tax settings. Read the tax rates and tax ids the sales items use.
- `elementarypos_list_customers`: List customers. List the customers with contact details, loyalty id and loyalty points.
- `elementarypos_get_customer`: Get a customer. Get one customer with contact details, loyalty points and last visit.
- `elementarypos_list_suppliers`: List suppliers. List the suppliers with contact details.
- `elementarypos_get_supplier`: Get a supplier. Get one supplier by id.
- `elementarypos_get_stock`: Get current stock. Read the actual stock quantity per item SKU, with unit and a low-stock flag.
- `elementarypos_list_stock_changes`: List stock changes. List stock changes since a sync timestamp. Returns a new syncTimestamp to pass next time.
- `elementarypos_get_webhook_status`: Get webhook status. Read whether the account's POS webhook is active, its URL and any error.

### Changes data (3)

- `elementarypos_create_customer`: Create a customer. Create a new customer record. Creates a new record on every call, so check list\_customers first.
- `elementarypos_edit_customer`: Edit a customer. Change a customer's name, e-mail, phone, note or loyalty id. Sends only the fields you pass; the same values again give the same result.
- `elementarypos_add_stock_change`: Add a stock change. Add a stock movement for one SKU (quantity can be negative for a sale or write-off). Use a new request\_id for every change: a repeated request\_id can be rejected or counted twice.

### Your UsefulAPI plan (4)

- `elementarypos_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `elementarypos_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Elementary POS tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `elementarypos_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Elementary POS (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `elementarypos_cancel_subscription`: Cancel the paid plan. Cancel every paid Elementary POS subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run elementarypos\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Elementary POS in Claude or ChatGPT?

Review sales by cash register for a day. Check which items are low on stock. Follow open bills and the cash drawer. Update a customer's contact details. Record a stock delivery or write-off. See [what you can do](https://usefulapi.io/elementary-pos/#uses) for the details.

### Is this an official Elementary POS product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Elementary POS. The server calls the Elementary POS API with your own Elementary POS access, so it sees only the data that your account can see.

### How do I connect Elementary POS to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Elementary POS by UsefulAPI** and the URL `https://elementary-pos.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Elementary POS API key**. Then turn on **Elementary POS by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http elementary-pos https://elementary-pos.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/elementary-pos/#connect).

### How do I connect Elementary POS to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Elementary POS by UsefulAPI** and the URL `https://elementary-pos.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Elementary POS API key**. Then install **Elementary POS by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Elementary POS MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Elementary POS API key**. See [Before you connect](https://usefulapi.io/elementary-pos/#setup) for where to find it.

### Do I put my Elementary POS key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Elementary POS API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Elementary POS credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Elementary POS API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Elementary POS.

### Can the AI change my Elementary POS data?

Yes, if you approve it. 3 of the 21 Elementary POS tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`elementarypos_usage_status` is free). They do not change the limits of the Elementary POS API, which still apply. Each subscription covers this Elementary POS server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `elementarypos_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `elementarypos_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `elementarypos_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Elementary POS tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `elementarypos_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Elementary POS MCP server page](https://usefulapi.io/elementary-pos/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
