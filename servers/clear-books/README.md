# Clear Books MCP server

> Read invoices, bills, payments and ledger; create customers, quotes and invoices in Clear Books. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Clear Books).

- Server URL: https://clear-books.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/clear-books/

## Connect Clear Books to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Clear Books by UsefulAPI, URL https://clear-books.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Clear%20Books%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fclear-books.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http clear-books https://clear-books.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install clear-books@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Clear Books by UsefulAPI' https://clear-books.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add clear-books --url https://clear-books.usefulapi.io/mcp`, then `codex mcp login clear-books`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Clear Books by UsefulAPI, URL https://clear-books.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Clear Books by UsefulAPI, URL https://clear-books.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://clear-books.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Clear Books app's client ID and secret, then sign in with your Clear Books account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Open **www.clearbooks.co.uk/support/api**, click **Go to Developer Portal** and sign in with your Clear Books account. Multi-factor sign-in is required. Create a new app and enter any app name. Set the redirect URL to **https://clear-books.usefulapi.io/callback**. Turn on these scopes: businesses:read, accounting.account_codes:read, accounting.bank_accounts:read, accounting.customers:read, accounting.customers:write, accounting.suppliers:read, accounting.suppliers:write, accounting.sales:read, accounting.sales:write, accounting.purchases:read, accounting.payments:read, accounting.allocations:read, accounting.stock_items:read, accounting.vat:read and accounting.transactions:read. Save the app, then enter its client ID and client secret here. You do not need to make the app public: it works for the businesses your Clear Books user can access. The secret is stored encrypted and is used only to sign you in and refresh your Clear Books access.

This server reads your customers, suppliers, sales and purchase documents, payments, allocations, stock items, account codes, bank accounts, VAT settings, transactions, ledger and trial balance. It can create customers, suppliers, quotes and sales invoices when you ask it to; it never changes or deletes existing records and records no payments. It can do only what your Clear Books user is allowed to do. Connecting again with the same app replaces this server's earlier connection for your Clear Books user. You can revoke access any time in Clear Books.

## Example requests

- Which sales invoices are still unpaid, and which of them are overdue?
- Show last quarter's trial balance.
- List the bills from our suppliers that are due this month.
- Create a quote for Acme Ltd for 10 hours of consulting at 90 pounds an hour.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Clear Books server only.

## Tools (30)

### Read only (22)

- `clearbooks_list_businesses`: List businesses. The Clear Books businesses this sign-in covers: id, name, type, address. Pass an id as business\_id to the other tools when there is more than one.
- `clearbooks_get_business`: Get business. One Clear Books business: name, type, address, logo URL.
- `clearbooks_list_account_codes`: List account codes. The chart of accounts (account or nominal codes): id, name, heading, default VAT rate, whether it is used for sales and purchases. Ids are used on document lines and in the ledger.
- `clearbooks_list_bank_accounts`: List bank accounts. The business's bank accounts (real or logical): id, name, account code, currency, payment methods.
- `clearbooks_list_vat_treatments`: List VAT treatments. The VAT treatments that can be set on sales or purchase documents (key and name). The key goes into vat\_treatment when creating a document.
- `clearbooks_list_vat_rates`: List VAT rates. The VAT rates valid for sales or purchases (key, name, rate), optionally for one VAT treatment, date or contact. The key goes into vat\_rate\_key on a document line.
- `clearbooks_list_customers`: List customers. Customers of the business: id, name, contact person, email, phone, address, VAT and company numbers, archived flag. Pages of up to 200.
- `clearbooks_get_customer`: Get customer. One customer by id.
- `clearbooks_list_suppliers`: List suppliers. Suppliers of the business: id, name, contact person, email, phone, address, VAT and company numbers, archived flag. Pages of up to 200.
- `clearbooks_get_supplier`: Get supplier. One supplier by id.
- `clearbooks_list_sales_documents`: List sales documents. Sales invoices, credit notes or quotes: number, date, due date, customer, status, net, VAT, gross and amount due. Pick the kind with type. Pages of up to 200.
- `clearbooks_get_sales_document`: Get sales document. One sales invoice, credit note or quote with its line items and sharing links (web, PDF).
- `clearbooks_list_purchase_documents`: List purchase documents. Purchase bills, credit notes or expenses: number, date, due date, supplier, status, net, VAT, gross and amount due. Pick the kind with type. Pages of up to 200.
- `clearbooks_get_purchase_document`: Get purchase document. One purchase bill, credit note or expense with its line items.
- `clearbooks_list_payments`: List payments. Payments received (positive amount) and made (negative): date, accounting date, description, amount, bank account, contact, payment method. Pages of up to 200.
- `clearbooks_get_payment`: Get payment. One payment by id.
- `clearbooks_list_allocations`: List allocations. Allocations of payments or credit notes to sales invoices or purchase bills (which payment cleared which invoice, and how much). Filter by payment, credit note or invoice.
- `clearbooks_list_stock_items`: List stock items. Stock items (products and services): id, name, SKU, type, sales and purchase prices, account codes, VAT rate keys, stock tracking.
- `clearbooks_get_stock_item`: Get stock item. One stock item by id.
- `clearbooks_list_transactions`: List transactions. Transactions (movements of money between accounts): id, accounting date and the lines (account code id, amount). Optional accounting date range.
- `clearbooks_get_general_ledger`: Get general ledger. General ledger lines (debits and credits): transaction id, accounting date, account code id, amount. Filter by transaction, account code or accounting date range.
- `clearbooks_get_trial_balance`: Get trial balance. The trial balance for an accounting date range: the balance of every account code (account code id, balance). Both dates are required.

### Changes data (4)

- `clearbooks_create_customer`: Create customer. WRITE: add a customer to Clear Books. Check clearbooks\_list\_customers first so you do not create a duplicate. Existing customers are not changed.
- `clearbooks_create_supplier`: Create supplier. WRITE: add a supplier to Clear Books. Check clearbooks\_list\_suppliers first so you do not create a duplicate. Existing suppliers are not changed.
- `clearbooks_create_quote`: Create quote. WRITE: create a sales quote for a customer. A quote does not post to the books. Look up the customer, account codes, VAT treatment and VAT rate keys first (clearbooks\_list\_customers, \_list\_account\_codes, \_list\_vat\_treatments, \_list\_vat\_rates).
- `clearbooks_create_sales_invoice`: Create sales invoice. WRITE: create a sales invoice for a customer. It is booked in Clear Books right away; this server cannot change or void it afterwards, the user does that in Clear Books. Only create it when the user asked for an invoice with these exact lines. Look up the customer, account codes, VAT treatment and VAT rate keys first (clearbooks\_list\_customers, \_list\_account\_codes, \_list\_vat\_treatments, \_list\_vat\_rates).

### Your UsefulAPI plan (4)

- `clearbooks_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `clearbooks_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Clear Books tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `clearbooks_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Clear Books (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `clearbooks_cancel_subscription`: Cancel the paid plan. Cancel every paid Clear Books subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run clearbooks\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Clear Books in Claude or ChatGPT?

Find sales invoices that are still unpaid. Review supplier bills due this month. Read the trial balance for a period. Trace which payment cleared an invoice. Add a customer and draft a quote. Create a sales invoice with exact lines. See [what you can do](https://usefulapi.io/clear-books/#uses) for the details.

### Is this an official Clear Books product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Clear Books. The server calls the Clear Books API with your own Clear Books access, so it sees only the data that your account can see.

### How do I connect Clear Books to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Clear Books by UsefulAPI** and the URL `https://clear-books.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your own **Clear Books** app's client ID and secret, then sign in and approve the access. Then turn on **Clear Books by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http clear-books https://clear-books.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/clear-books/#connect).

### How do I connect Clear Books to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Clear Books by UsefulAPI** and the URL `https://clear-books.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your own **Clear Books** app's client ID and secret, then sign in and approve the access. Then install **Clear Books by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Clear Books MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in with your own Clear Books API app (see [Before you connect](https://usefulapi.io/clear-books/#setup)). You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Clear Books account with API access and your own Clear Books API app (its client ID and secret). See [Before you connect](https://usefulapi.io/clear-books/#setup) for how to create it.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you enter your own Clear Books app's client ID and secret, then sign in with your Clear Books account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Clear Books credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Clear Books API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Clear Books at any time.

### Can the AI change my Clear Books data?

Yes, if you approve it. 4 of the 26 Clear Books tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`clearbooks_usage_status` is free). They do not change the limits of the Clear Books API, which still apply. Each subscription covers this Clear Books server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `clearbooks_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `clearbooks_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `clearbooks_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Clear Books tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `clearbooks_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Clear Books MCP server page](https://usefulapi.io/clear-books/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
