# Defontana MCP server

> Read sales, purchases, stock, receivables and accounting vouchers in Defontana. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Defontana).

- Server URL: https://defontana.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/defontana/

## Connect Defontana to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Defontana by UsefulAPI, URL https://defontana.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Defontana%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdefontana.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http defontana https://defontana.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install defontana@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Defontana by UsefulAPI' https://defontana.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add defontana --url https://defontana.usefulapi.io/mcp`, then `codex mcp login defontana`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Defontana by UsefulAPI, URL https://defontana.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Defontana by UsefulAPI, URL https://defontana.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://defontana.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client code**, **Company code**, **User** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The client and company codes are assigned by Defontana (your account manager or Postventa). Use a **dedicated integration user**: every new Defontana login replaces the earlier token of the same user, so signing in here signs out other integrations that use that user. The server only reads data; it never issues documents or accounting entries. Credentials are used only to call the Defontana API on your behalf.

## Example requests

- List the sales documents issued in September 2026 and total them by client.
- Which supplier invoices are still unpaid for provider 76.123.456-7?
- How much stock of product 10001 is there in each storage?
- Show accounting voucher EGRESO 1 of fiscal year 2026.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Defontana server only.

## Tools (32)

### Read only (28)

- `defontana_get_company`: Get company. The Defontana company the login belongs to: id, name, tax id (legalCode), website and e-mail.
- `defontana_list_users`: List users. List the users of the Defontana company (name, phone, e-mail, tax id, user id).
- `defontana_list_clients`: List clients. List the company's clients (customers): tax id (legalCode), name, address, e-mail, payment condition, price list, seller, active flag. Filter by tax id or name.
- `defontana_search_client_by_legal_code`: Search client by tax id. Look up one client by tax id (RUT): name, taxpayer type, business line, region, province and commune.
- `defontana_get_client_credit`: Get client credit. A client's credit position: credit amount, pending balance and the overdue-amount limit.
- `defontana_list_products`: List products. List the company's products (articles): code, name, unit, currency, sell price and stock. Filter by code, name or state.
- `defontana_list_services`: List services. List the company's service items: code, description, sell price, unit and unit cost.
- `defontana_list_sellers`: List sellers. List the sales people (vendedores): code and name.
- `defontana_list_shops`: List shops. List the points of sale (locales): code, description, address, business code and default storage.
- `defontana_list_storages`: List storages. List the storages (bodegas): code, description, whether sales are allowed and the active flag.
- `defontana_get_storage_stock`: Get storage stock. Stock per product in one storage (bodega), with the price-list prices. Get storage codes from defontana\_list\_storages.
- `defontana_list_payment_conditions`: List payment conditions. The payment conditions (condiciones de pago): code, name, type, number of dues and days between payments.
- `defontana_list_taxes`: List taxes. The taxes the company uses (for example IVA): code, name, value and type.
- `defontana_list_sales`: List sales documents. Sales documents (invoices, receipts, credit notes) issued between two dates, with client, seller, lines, net/exempt totals, tax and total. Optionally one document type.
- `defontana_get_sale`: Get sales document. One sales document by document type and folio number: client, lines, totals, tax, attached documents and accounting voucher.
- `defontana_list_orders`: List orders. Customer orders (pedidos) created between two dates: number, creation date and client. Use defontana\_get\_order for the detail.
- `defontana_get_order`: Get order. One customer order by number: client, seller, shop, lines, discounts and totals.
- `defontana_list_purchases`: List purchase documents. Purchase documents (supplier invoices) between two dates: provider, document type and number, total, emission date, SII status and whether it is integrated. Optionally one SII document code (33, 34, ...).
- `defontana_get_purchase`: Get purchase document. One purchase document by provider code, document type and number, with lines and totals.
- `defontana_list_purchase_orders`: List purchase orders. Purchase orders (órdenes de compra) between two dates: provider, status, emission date, totals, series and number. Filter by provider name or tax id, or by status.
- `defontana_get_purchase_order`: Get purchase order. One purchase order by number (and series, if the company uses series): provider, lines, taxes and totals.
- `defontana_list_providers`: List providers. List the company's providers (suppliers): tax id, name, address, contact data and the active flag. Filter by tax id or name.
- `defontana_get_account_plan`: Get chart of accounts. The chart of accounts (plan de cuentas) as a tree: account code, description and the related IFRS account.
- `defontana_list_vouchers`: List accounting vouchers. Accounting vouchers (comprobantes) with type, fiscal year, date, entry date, user and number. Filter by type, fiscal year, date range, entering user or number range. Use defontana\_get\_voucher for the lines.
- `defontana_get_voucher`: Get accounting voucher. One accounting voucher with its header and every line (account, debit, credit, file id, document, business center, classifiers).
- `defontana_get_business_center`: Get business center. One business center (centro de negocio) by code: description, active and postable flags.
- `defontana_list_receivables`: List documents to collect. Open (unpaid) sales documents of one client: document type, series, number, due date and amount. The client is the file id, usually the tax id.
- `defontana_list_payables`: List documents to pay. Open (unpaid) purchase documents of one provider: document type, series, number, due date and amount. The provider is the file id, usually the tax id.

### Your UsefulAPI plan (4)

- `defontana_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `defontana_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Defontana tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `defontana_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Defontana (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `defontana_cancel_subscription`: Cancel the paid plan. Cancel every paid Defontana subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run defontana\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Defontana in Claude or ChatGPT?

Total sales by client for a period. Follow unpaid supplier invoices. Check client receivables and credit. Check stock in each storage. Trace an accounting voucher. See [what you can do](https://usefulapi.io/defontana/#uses) for the details.

### Is this an official Defontana product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Defontana. The server calls the Defontana API with your own Defontana access, so it sees only the data that your account can see.

### How do I connect Defontana to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Defontana by UsefulAPI** and the URL `https://defontana.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client code**, **Company code**, **User** and **Password**. Then turn on **Defontana by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http defontana https://defontana.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/defontana/#connect).

### How do I connect Defontana to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Defontana by UsefulAPI** and the URL `https://defontana.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client code**, **Company code**, **User** and **Password**. Then install **Defontana by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Defontana MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client code**, **Company code**, **User** and **Password**. See [Before you connect](https://usefulapi.io/defontana/#setup) for where to find them.

### Do I put my Defontana key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client code**, **Company code**, **User** and **Password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Defontana credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Defontana API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Defontana.

### Can the AI change my Defontana data?

All 28 Defontana tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`defontana_usage_status` is free). They do not change the limits of the Defontana API, which still apply. Each subscription covers this Defontana server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `defontana_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `defontana_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `defontana_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Defontana tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `defontana_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Defontana MCP server page](https://usefulapi.io/defontana/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
