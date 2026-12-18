# SuperFaktura MCP server

> Read SuperFaktura invoices, clients, expenses, bank and stock; create clients, expenses and drafts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SuperFaktura).

- Server URL: https://superfaktura.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/superfaktura/

## Connect SuperFaktura to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SuperFaktura by UsefulAPI, URL https://superfaktura.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SuperFaktura%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsuperfaktura.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http superfaktura https://superfaktura.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install superfaktura@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SuperFaktura by UsefulAPI' https://superfaktura.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add superfaktura --url https://superfaktura.usefulapi.io/mcp`, then `codex mcp login superfaktura`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SuperFaktura by UsefulAPI, URL https://superfaktura.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SuperFaktura by UsefulAPI, URL https://superfaktura.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://superfaktura.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SuperFaktura e-mail (the API user)**, **SuperFaktura API key** and **Instance**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In SuperFaktura open **Tools → API access** (Nástroje → API prístup) for the e-mail, API key and company id. **API access is only included in the top SuperFaktura plan** (the price list shows API as not available on the lower plans), so a lower plan cannot connect. The company id is optional (leave it empty for your default company). Pick the instance you log in to (SK, CZ or AT). A dedicated user with the Administrator role is recommended. SuperFaktura allows 1000 API requests per day and 31000 per month per account. Your key is used only to call the SuperFaktura API on your behalf; it is never shown to anyone.

## Example requests

- Which of my issued invoices are still unpaid, and how much is owed?
- Show the expenses I recorded last month with the amounts.
- What is the current balance in my cash register?
- Add a new client called Acme Ltd with email billing@acme.com.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this SuperFaktura server only.

## Tools (29)

### Read only (20)

- `superfaktura_get_company`: Get the company profile and API limits. The company the API key is working in (name, IČO, DIČ, IČ DPH, address, VAT-payer flag, bank accounts) and the remaining API quota (SuperFaktura's fair-use policy is 1000 requests per day and 31000 per month; every tool call here uses one request). Good first call. With all\_companies=true also the other companies the user can access (their ids are the company\_id of the login).
- `superfaktura_list_invoices`: List or search invoices. List issued documents with client, items, totals and payment status. type selects the document kind (default regular = ordinary invoices; also proforma, estimate = quote, order, cancel = credit note, delivery, draft, reverse\_order; several allowed). Without a date filter SuperFaktura returns only the CURRENT YEAR; use created\_period='all' or a date range for older ones. status: issued, partially\_paid, paid, overdue. search matches client name, number, VS ... Paged: pass next\_page as page.
- `superfaktura_get_invoice`: Get an invoice. One document (invoice, proforma, quote ...) with its header (number, dates, status, amounts, currency, symbols, comments), client, items, VAT summary, payments and related documents. The public access token and payment links of the document are not returned.
- `superfaktura_list_clients`: List or search clients. List the address book (clients and suppliers) with contact data and totals. search matches name, IČO, DIČ, IČ DPH, bank account, e-mail, address, city, phone, note and tags. Paged: pass next\_page as page.
- `superfaktura_get_client`: Get a client. One client with address, tax ids, bank data, default currency/due days/discount and statistics.
- `superfaktura_list_contact_persons`: List a client's contact persons. The contact persons (name, e-mail, phone) stored for one client.
- `superfaktura_list_expenses`: List or search expenses. List received documents (expenses: received invoices, bills, internal documents) with amounts, VAT, supplier and payment status. status: issued (new), partially\_paid, paid, overdue. Without a date filter SuperFaktura applies its default period; pass created\_period='all' for everything. Paged: pass next\_page as page.
- `superfaktura_get_expense`: Get an expense. One expense with its items, VAT rates, payments and supplier. Attachments are not returned.
- `superfaktura_list_expense_categories`: List expense categories. The expense category tree (id, name, parent) for the category\_id of expenses.
- `superfaktura_list_bank_accounts`: List bank accounts. The company's bank accounts as stored in SuperFaktura (bank name, IBAN, SWIFT, default flag).
- `superfaktura_list_bank_moves`: List imported bank account moves. Bank transactions imported into SuperFaktura (date, amount, currency, variable symbol, counter account, matching state), newest first by default. Filter by date range, credit/debit or amount. Paged: pass next\_page as page.
- `superfaktura_list_cash_registers`: List cash registers. The company's cash registers with currency, number of entries and current balance (read only).
- `superfaktura_get_cash_register`: Get a cash register. One cash register with currency, number of entries and current balance (read only).
- `superfaktura_list_stock_items`: List or search stock items. List warehouse items (name, SKU, unit, price, VAT, quantity in stock). search matches name, SKU and description; sku matches the SKU. Paged: pass next\_page as page.
- `superfaktura_get_stock_item`: Get a stock item. One warehouse item with SKU, price, VAT, purchase price and quantity in stock.
- `superfaktura_list_stock_movements`: List stock movements of an item. The stock log of one item (quantity changes, notes, related invoice or expense). Paged: pass next\_page as page.
- `superfaktura_list_tags`: List tags. The tags (id and name) usable on invoices, expenses and clients.
- `superfaktura_list_sequences`: List numbering sequences. The document numbering sequences per document type (id, name, mask, next formatted number, default flag); sequence ids are used when creating documents.
- `superfaktura_list_countries`: List countries. SuperFaktura's country ids with ISO code and EU flag, for the country\_id of clients.
- `superfaktura_get_response_by_checksum`: Recover the reply of a create by its checksum. If a superfaktura\_create\_invoice call timed out, fetch the reply of the ORIGINAL request by the checksum it was sent with (kept 3 months), so the document is not created twice.

### Changes data (5)

- `superfaktura_create_client`: Create a client. WRITE: adds a new client to the SuperFaktura address book (only the name is required). Nothing is sent to the client. Not idempotent: calling twice creates two clients, so check superfaktura\_list\_clients first.
- `superfaktura_add_contact_person`: Add a contact person to a client. WRITE: adds a contact person (name and e-mail, optional phone) to an existing client. Nothing is sent to that person. Not idempotent.
- `superfaktura_create_tag`: Create a tag. WRITE: adds a new tag name (usable on invoices, expenses and clients in the SuperFaktura app). A duplicate name is refused by SuperFaktura.
- `superfaktura_create_expense`: Record a received expense. WRITE: records a received document (expense) with ONE total amount and VAT rate, e.g. a supplier invoice or a bill. It is created unpaid: no payment is recorded and nothing is sent. No attachments. Not idempotent: calling twice records two expenses.
- `superfaktura_create_invoice`: Create an unsent invoice document. WRITE: creates ONE document in SuperFaktura for the user to review: type draft (concept, default), estimate (quote), order or proforma. A final regular invoice cannot be created here. It is NOT sent (no e-mail, no post), NOT marked paid or sent, and has no payment link or discount. Give an existing client\_id (its name is read first with one extra GET /clients/view/{id}, so the call uses 2 requests of the daily quota) OR a new client's name (+ optional ico/dic/ic\_dph/address...). Items: name, unit price without VAT, VAT rate, quantity. Not idempotent: pass a checksum (max 32 chars) so a timed-out call can be recovered with superfaktura\_get\_response\_by\_checksum instead of retried.

### Your UsefulAPI plan (4)

- `superfaktura_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `superfaktura_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SuperFaktura tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `superfaktura_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SuperFaktura (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `superfaktura_cancel_subscription`: Cancel the paid plan. Cancel every paid SuperFaktura subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run superfaktura\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SuperFaktura in Claude or ChatGPT?

Find invoices that are still unpaid. Review the expenses you recorded. Check bank moves and cash register balances. Check stock items and their movements. Add a client with a contact person. Record an expense or prepare a draft invoice. See [what you can do](https://usefulapi.io/superfaktura/#uses) for the details.

### Is this an official SuperFaktura product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SuperFaktura. The server calls the SuperFaktura API with your own SuperFaktura access, so it sees only the data that your account can see.

### How do I connect SuperFaktura to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SuperFaktura by UsefulAPI** and the URL `https://superfaktura.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SuperFaktura e-mail (the API user)**, **SuperFaktura API key** and **Instance**. Then turn on **SuperFaktura by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http superfaktura https://superfaktura.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/superfaktura/#connect).

### How do I connect SuperFaktura to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SuperFaktura by UsefulAPI** and the URL `https://superfaktura.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SuperFaktura e-mail (the API user)**, **SuperFaktura API key** and **Instance**. Then install **SuperFaktura by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SuperFaktura MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SuperFaktura e-mail (the API user)**, **SuperFaktura API key** and **Instance**. See [Before you connect](https://usefulapi.io/superfaktura/#setup) for where to find them.

### Do I put my SuperFaktura key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SuperFaktura e-mail (the API user)**, **SuperFaktura API key** and **Instance**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SuperFaktura credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SuperFaktura API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SuperFaktura.

### Can the AI change my SuperFaktura data?

Yes, if you approve it. 5 of the 25 SuperFaktura tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`superfaktura_usage_status` is free). They do not change the limits of the SuperFaktura API, which still apply. Each subscription covers this SuperFaktura server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `superfaktura_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `superfaktura_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `superfaktura_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SuperFaktura tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `superfaktura_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SuperFaktura MCP server page](https://usefulapi.io/superfaktura/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
