# SalesDrive MCP server

> Read and update orders, add order notes, and find managers by phone in SalesDrive. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SalesDrive).

- Server URL: https://salesdrive.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/salesdrive/

## Connect SalesDrive to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SalesDrive by UsefulAPI, URL https://salesdrive.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SalesDrive%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsalesdrive.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http salesdrive https://salesdrive.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install salesdrive@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SalesDrive by UsefulAPI' https://salesdrive.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add salesdrive --url https://salesdrive.usefulapi.io/mcp`, then `codex mcp login salesdrive`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SalesDrive by UsefulAPI, URL https://salesdrive.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SalesDrive by UsefulAPI, URL https://salesdrive.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://salesdrive.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SalesDrive account subdomain** and **SalesDrive API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The subdomain is the part before .salesdrive.me in your SalesDrive address. Create the key in SalesDrive → **Установки → Загальні налаштування і інтеграції → Інші сервіси → API → API-ключі**. Tick **Заявки - читання** to read orders, and the order edit right to change them. The key is shown once. It acts with the access you give it, so changes it makes are real changes to your orders. Your key is used only to call the SalesDrive API on your behalf; it is never shown to anyone.

## Example requests

- Show me the orders placed today and their status.
- Which orders are still in progress, and who is the manager on each?
- Move order 42957 to the status that means shipped.
- Add a note to order 42957: the customer asked for a call back on Monday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SalesDrive server only.

## Tools (12)

### Read only (6)

- `salesdrive_list_orders`: List orders. List orders (заявки) with their status, contact, products, delivery and payment fields. Filter by status, order number range, change date, order date or organization. At most 100 per page.
- `salesdrive_get_order`: Get an order. Get one order by its order number. Returns the order object, or a message when no order has that number. SalesDrive API: GET /api/order/list/ with filter\[id\].
- `salesdrive_list_statuses`: List order statuses. List the order statuses of the account with their ids and type (1 in progress, 2 sale, 3 unsuccessful, 4 deleted). Use the ids in salesdrive\_update\_order.
- `salesdrive_list_payment_methods`: List payment methods. List the payment methods of the account with their ids.
- `salesdrive_list_delivery_methods`: List delivery methods. List the delivery methods of the account with their ids.
- `salesdrive_find_contact_by_phone`: Find a contact by phone. Find the client and the responsible manager for a phone number. Returns the manager (name, internal number) and the client record, if one matches.

### Changes data (2)

- `salesdrive_update_order`: Update an order. Update an order's fields, for example statusId (order status), salesdrive\_manager (responsible manager), comment, or paymentDate. Give order\_id or external\_id. Sends only the fields you pass. The API cannot change the city, branch or address of a Nova Poshta or Ukrposhta delivery.
- `salesdrive_add_order_note`: Add a note to an order. Add a note to an order's client communications block. The note gets the current time. Each call adds a new note.

### Your UsefulAPI plan (4)

- `salesdrive_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `salesdrive_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SalesDrive tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `salesdrive_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SalesDrive (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `salesdrive_cancel_subscription`: Cancel the paid plan. Cancel every paid SalesDrive subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run salesdrive\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SalesDrive in Claude or ChatGPT?

Check today's orders and their status. Look up an order and its payment and delivery options. Find the manager for a caller's phone number. Move an order to another status or manager. Add a call-back note to an order. See [what you can do](https://usefulapi.io/salesdrive/#uses) for the details.

### Is this an official SalesDrive product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SalesDrive. The server calls the SalesDrive API with your own SalesDrive access, so it sees only the data that your account can see.

### How do I connect SalesDrive to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SalesDrive by UsefulAPI** and the URL `https://salesdrive.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SalesDrive account subdomain** and **SalesDrive API key**. Then turn on **SalesDrive by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http salesdrive https://salesdrive.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/salesdrive/#connect).

### How do I connect SalesDrive to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SalesDrive by UsefulAPI** and the URL `https://salesdrive.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SalesDrive account subdomain** and **SalesDrive API key**. Then install **SalesDrive by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SalesDrive MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SalesDrive account subdomain** and **SalesDrive API key**. See [Before you connect](https://usefulapi.io/salesdrive/#setup) for where to find them.

### Do I put my SalesDrive key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SalesDrive account subdomain** and **SalesDrive API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SalesDrive credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SalesDrive API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SalesDrive.

### Can the AI change my SalesDrive data?

Yes, if you approve it. 2 of the 8 SalesDrive tools can create or change data. The other 6 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`salesdrive_usage_status` is free). They do not change the limits of the SalesDrive API, which still apply. Each subscription covers this SalesDrive server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `salesdrive_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `salesdrive_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `salesdrive_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SalesDrive tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `salesdrive_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SalesDrive MCP server page](https://usefulapi.io/salesdrive/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
