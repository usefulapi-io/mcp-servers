# Evobulut MCP server

> Read customers, stock, invoices, orders and leads; create company cards and tasks in Evobulut. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Evobulut).

- Server URL: https://evobulut.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/evobulut/

## Connect Evobulut to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Evobulut by UsefulAPI, URL https://evobulut.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Evobulut%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fevobulut.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http evobulut https://evobulut.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install evobulut@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Evobulut by UsefulAPI' https://evobulut.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add evobulut --url https://evobulut.usefulapi.io/mcp`, then `codex mcp login evobulut`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Evobulut by UsefulAPI, URL https://evobulut.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Evobulut by UsefulAPI, URL https://evobulut.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://evobulut.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Evobulut user code** and **Evobulut password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a dedicated Evobulut user for this connection, with only the permissions you need. Evobulut has no separate API key: the server signs in with this user code and password on each request. Requested accounting, customer, stock and order data passes to your chosen AI client and its LLM provider. Two write tools create company cards and tasks; they never delete, issue invoices, record payments or send e-mail. Change the password in Evobulut to stop access. Billing follows the company of the login, so it survives a password change. Your vendor plan and its limit of 60 requests per minute per user still apply.

## Example requests

- Which customers have open invoices, and how much do they owe?
- Show the orders from this month that are still open.
- Which stock items are running low, and how much is in each warehouse?
- Create a task for my colleague to call the customer about the quote by Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Evobulut server only.

## Tools (19)

### Read only (13)

- `evobulut_list_customers`: List customers. List customer, supplier and contact cards (cari) with an optional text search. Evobulut API: POST /cari/base, cmd jq\_list. Use an item's id with evobulut\_get\_customer.
- `evobulut_get_customer`: Get a customer. Get one customer card (cari) by id: name, tax data, addresses and contact fields. Evobulut API: POST /cari/base, cmd sql.
- `evobulut_list_stock`: List stock items. List stock items (products and services) with an optional text search, code, name and prices. Evobulut API: POST /stok/base, cmd jq\_list.
- `evobulut_get_stock`: Get a stock item. Get one stock item by id: code, name, prices, VAT rates, units and barcodes. Evobulut API: POST /stok/base, cmd sql.
- `evobulut_get_stock_by_warehouse`: Get stock by warehouse. Get the stock quantity of one item in each warehouse. Evobulut API: POST /stok/base, cmd sql\_stok\_depo.
- `evobulut_list_invoices`: List invoices. List invoices by text, customer and invoice date range. document\_type is the vendor's document type code (optional, no filter when empty). Evobulut API: POST /fatura/base, cmd jq\_list.
- `evobulut_get_invoice`: Get an invoice. Get one invoice by id: header, customer, dates, totals and lines. Evobulut API: POST /fatura/base, cmd sql (sql\_id).
- `evobulut_list_invoice_payments`: List invoice payments. List the payments (tahsilat) applied to one invoice. Evobulut API: POST /fatura/base, cmd kapama\_list (gg\_id).
- `evobulut_list_quotes`: List quotes. List quotes (teklif) by text, customer and date range. document\_type defaults to 61, the given-quote type in the vendor sample. Evobulut API: POST /Teklif/base, cmd jq\_list.
- `evobulut_get_quote`: Get a quote. Get one quote by id: header, customer, totals and lines. Evobulut API: POST /Teklif/base, cmd sql.
- `evobulut_list_orders`: List orders. List orders (sipariş) by text, customer, date range, and open or partly delivered status. document\_type defaults to 51, the type in the vendor sample. Evobulut API: POST /Siparis/base, cmd jq\_list.
- `evobulut_list_tasks`: List tasks. List tasks (görev) for one assigned user id. Evobulut API: POST /Gorevler/base, cmd jq\_list.
- `evobulut_list_leads`: List leads. List leads (potansiyel müşteri) by text and date range. Evobulut API: POST /Potansiyel/base, cmd jq\_list.

### Changes data (2)

- `evobulut_create_customer`: Create a company card. Create a company card (Firma Ekleme): name, tax office and tax number, with an optional code and related person. Creates a record and returns its new id; nothing is deleted. Evobulut API: POST /Firma/base, cmd ins.
- `evobulut_create_task`: Create a task. Create a task (görev) for an Evobulut user, with a due date. The start date is today. Creates a record; nothing is deleted. Evobulut API: POST /Gorevler/base, cmd gorev\_ins.

### Your UsefulAPI plan (4)

- `evobulut_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `evobulut_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Evobulut tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `evobulut_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Evobulut (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `evobulut_cancel_subscription`: Cancel the paid plan. Cancel every paid Evobulut subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run evobulut\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Evobulut in Claude or ChatGPT?

Review a customer's invoices and their payments. Find stock items and their quantity per warehouse. Review quotes and open orders. Add a company card for a new customer. Assign a follow-up task to a colleague. See [what you can do](https://usefulapi.io/evobulut/#uses) for the details.

### Is this an official Evobulut product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Evobulut. The server calls the Evobulut API with your own Evobulut access, so it sees only the data that your account can see.

### How do I connect Evobulut to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Evobulut by UsefulAPI** and the URL `https://evobulut.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Evobulut user code** and **Evobulut password**. Then turn on **Evobulut by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http evobulut https://evobulut.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/evobulut/#connect).

### How do I connect Evobulut to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Evobulut by UsefulAPI** and the URL `https://evobulut.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Evobulut user code** and **Evobulut password**. Then install **Evobulut by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Evobulut MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Evobulut user code** and **Evobulut password**. See [Before you connect](https://usefulapi.io/evobulut/#setup) for where to find them.

### Do I put my Evobulut key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Evobulut user code** and **Evobulut password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Evobulut credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Evobulut API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Evobulut.

### Can the AI change my Evobulut data?

Yes, if you approve it. 2 of the 15 Evobulut tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`evobulut_usage_status` is free). They do not change the limits of the Evobulut API, which still apply. Each subscription covers this Evobulut server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `evobulut_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `evobulut_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `evobulut_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Evobulut tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `evobulut_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Evobulut MCP server page](https://usefulapi.io/evobulut/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
