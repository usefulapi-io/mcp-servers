# Daftra MCP server

> Read clients, invoices, expenses and suppliers; create clients, invoices and expenses in Daftra. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Daftra).

- Server URL: https://daftra.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/daftra/

## Connect Daftra to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Daftra by UsefulAPI, URL https://daftra.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Daftra%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fdaftra.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http daftra https://daftra.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install daftra@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Daftra by UsefulAPI' https://daftra.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add daftra --url https://daftra.usefulapi.io/mcp`, then `codex mcp login daftra`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Daftra by UsefulAPI, URL https://daftra.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Daftra by UsefulAPI, URL https://daftra.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://daftra.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Daftra subdomain** and **Daftra API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Daftra open **Settings -\> API -\> API Keys**, click **Generate API key** and give it a name. Your subdomain is the first part of your Daftra address (acme for acme.daftra.com). The key sees the whole account with its owner's rights; in the key's **Roles** you can limit it to the entities you want to share. Your key is used only to call your own Daftra account and is never shown to anyone.

## Example requests

- Which invoices are overdue and who owes me the most?
- Show the expenses I recorded this month by category.
- Create a client named Nile Trading with email accounts@niletrading.example.
- Which products are low on stock in my main warehouse?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Daftra server only.

## Tools (34)

### Read only (24)

- `daftra_get_site_info`: Get account info. The Daftra account this API key belongs to: id, business name, subdomain, country, timezone, date format, default currency and subscription expiry. Check the date format and currency here before creating records.
- `daftra_list_clients`: List clients. List clients (customers), 20 per page by default. Search by name, number, email or phone with `keywords`. Each item is wrapped in a `Client` object.
- `daftra_get_client`: Get client. One client by id (contact details, balance settings, currency, address).
- `daftra_list_invoices`: List invoices. List sales invoices (and debit notes), most recent first. Filter by client, payment status, dates or free text. By default each item has the header and client; set recursive=1 for line items, payments and taxes.
- `daftra_get_invoice`: Get invoice. One standard invoice by id with line items, payments, taxes, custom fields and client. Other document types (estimate, credit note) answer 404.
- `daftra_list_estimates`: List estimates. List estimates (quotes), most recent first. Filter by client, status, dates or free text.
- `daftra_get_estimate`: Get estimate. One estimate (quote) by id with line items, taxes and client.
- `daftra_list_invoice_payments`: List invoice payments. List payments recorded against invoices, most recent first. Opening-balance and client-credit payments are excluded.
- `daftra_list_client_payments`: List client payments. List payments received from clients, most recent first. Opening-balance and client-credit payments are excluded.
- `daftra_list_products`: List products. List products and services (name, code, price, stock) ordered by name. Search by name, code, barcode or tag with `keywords`. Each item is a `Product` object.
- `daftra_get_product`: Get product. One product by id with images and categories.
- `daftra_list_product_categories`: List product categories. List product categories with their parent category.
- `daftra_list_stores`: List stores (warehouses). List stores (warehouses) the key's user may view. Use the ids to filter stock transactions.
- `daftra_list_stock_transactions`: List stock transactions. List processed stock movements (in, out, transfers), most recent first. Filter by product, store or date range.
- `daftra_list_treasuries`: List treasuries and bank accounts. List treasuries and bank accounts the key's user may view, with balances. Use the ids when recording expenses.
- `daftra_list_expenses`: List expenses. List expenses (money out), most recent first, with amount, vendor, category and treasury. Filter by dates, amount, category, vendor or status.
- `daftra_get_expense`: Get expense. One expense by id.
- `daftra_list_incomes`: List incomes. List incomes (money in that is not an invoice payment), most recent first. Same filters as expenses.
- `daftra_list_taxes`: List taxes. List the taxes configured for the account (name, rate, active). Use the ids as tax1/tax2 on invoice lines. All taxes come in one reply.
- `daftra_list_purchase_invoices`: List purchase invoices. List purchase invoices (bills from suppliers), most recent first. Search by supplier or filter by payment status.
- `daftra_get_purchase_invoice`: Get purchase invoice. One purchase invoice by id with line items, supplier, taxes and payments.
- `daftra_list_suppliers`: List suppliers. List suppliers. Filter by name, address, postal code, country or status.
- `daftra_get_supplier`: Get supplier. One supplier by id.
- `daftra_list_notes`: List notes. List notes recorded against clients, invoices, estimates, purchase invoices, staff, suppliers, products and work orders: text, the record it belongs to (item\_type + item\_id), author, follow-up status.

### Changes data (6)

- `daftra_create_client`: Create client. WRITE: create a client (customer). Only business\_name is required. Without an email the client is created as offline (no email sending). Returns the new client's id and client\_number.
- `daftra_update_client`: Update client. WRITE: change fields of an existing client. Partial update: only the fields you pass change; business\_name cannot be emptied.
- `daftra_create_supplier`: Create supplier. WRITE: create a supplier. business\_name is required; email is required unless is\_offline is true. Returns the new supplier's id.
- `daftra_create_expense`: Create expense. WRITE: record an expense (money out of a treasury). amount and date are required; the treasury defaults to the primary one and the currency to the account currency. Pass unique\_id so a retry cannot create it twice. Returns the new expense id and number.
- `daftra_create_invoice`: Create invoice. WRITE: create a sales invoice for a client with line items. It is saved as a DRAFT unless you pass draft=false; a final invoice posts to the books and stock. Returns the new invoice id.
- `daftra_add_note`: Add note. WRITE: add a note to a client, invoice, estimate, purchase invoice, supplier, product, staff member or work order. The note is private unless share\_with\_partner is true.

### Your UsefulAPI plan (4)

- `daftra_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `daftra_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Daftra tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `daftra_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Daftra (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `daftra_cancel_subscription`: Cancel the paid plan. Cancel every paid Daftra subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run daftra\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Daftra in Claude or ChatGPT?

Find overdue invoices and open balances. Review expenses by category and treasury. Check low stock in one warehouse. Look up a client and the notes on it. Create a client and record a note. Create an invoice for a client. See [what you can do](https://usefulapi.io/daftra/#uses) for the details.

### Is this an official Daftra product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Daftra. The server calls the Daftra API with your own Daftra access, so it sees only the data that your account can see.

### How do I connect Daftra to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Daftra by UsefulAPI** and the URL `https://daftra.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Daftra subdomain** and **Daftra API key**. Then turn on **Daftra by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http daftra https://daftra.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/daftra/#connect).

### How do I connect Daftra to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Daftra by UsefulAPI** and the URL `https://daftra.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Daftra subdomain** and **Daftra API key**. Then install **Daftra by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Daftra MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Daftra subdomain** and **Daftra API key**. See [Before you connect](https://usefulapi.io/daftra/#setup) for where to find them.

### Do I put my Daftra key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Daftra subdomain** and **Daftra API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Daftra credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Daftra API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Daftra.

### Can the AI change my Daftra data?

Yes, if you approve it. 6 of the 30 Daftra tools can create or change data. The other 24 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`daftra_usage_status` is free). They do not change the limits of the Daftra API, which still apply. Each subscription covers this Daftra server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `daftra_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `daftra_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `daftra_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Daftra tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `daftra_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Daftra MCP server page](https://usefulapi.io/daftra/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
