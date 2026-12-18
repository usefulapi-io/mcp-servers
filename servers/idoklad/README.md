# iDoklad MCP server

> Read invoices, contacts and statistics; create invoices, mark them paid and send them in iDoklad. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by iDoklad).

- Server URL: https://idoklad.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/idoklad/

## Connect iDoklad to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name iDoklad by UsefulAPI, URL https://idoklad.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=iDoklad%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fidoklad.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http idoklad https://idoklad.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install idoklad@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'iDoklad by UsefulAPI' https://idoklad.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add idoklad --url https://idoklad.usefulapi.io/mcp`, then `codex mcp login idoklad`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name iDoklad by UsefulAPI, URL https://idoklad.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name iDoklad by UsefulAPI, URL https://idoklad.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://idoklad.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client Id** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In iDoklad open **Settings → Application (API)**, generate a Client Id and Client Secret and press **Save** (an unsaved pair does not work). The pair belongs to one company and user; generate one just for this connection so you can replace it at any time. It is used only to get iDoklad access tokens and call the API on your behalf; it is never shown to anyone. The API needs an iDoklad plan that includes it. Leave the Application ID empty unless you registered your own application at developer.idoklad.cz.

## Example requests

- Which of my issued invoices are overdue, and how much is owed in total?
- Show the invoices I issued to ACME s.r.o. this year.
- Create an invoice for ACME s.r.o.: 10 hours of consulting at 1500 CZK.
- Mark invoice 2026001 as paid today.
- Who are my top five debtors?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this iDoklad server only.

## Tools (25)

### Read only (16)

- `idoklad_get_agenda`: Get the company (agenda). The iDoklad company (agenda) behind the credentials: name, VAT payer status, default currency, bank accounts, address, default price type and VAT rate, subscription and settings. Start here.
- `idoklad_list_contacts`: List contacts. List or search contacts (customers and suppliers): company name, address, IC (identification number), DIC, e-mail, bank account, default maturity. Filters are optional and combined with AND.
- `idoklad_get_contact`: Get a contact. One contact by id, with delivery addresses.
- `idoklad_list_issued_invoices`: List issued invoices. List issued (sales) invoices with partner, dates, totals (Prices.TotalWithVat, TotalPaid) and PaymentStatus (0 unpaid, 1 paid, 2 partially paid, 3 overpaid). Filters are optional and combined with AND; overdue=true lists invoices past maturity that are not fully paid.
- `idoklad_get_issued_invoice`: Get an issued invoice. One issued invoice by id with items, prices, partner address and payment status.
- `idoklad_list_received_invoices`: List received invoices. List received (purchase) invoices from suppliers: supplier, dates, totals and PaymentStatus (0 unpaid, 1 paid, 2 partially paid, 3 overpaid). Filters are optional and combined with AND.
- `idoklad_get_received_invoice`: Get a received invoice. One received invoice by id with items, prices, supplier address and payment status.
- `idoklad_list_proforma_invoices`: List proforma (advance) invoices. List proforma (advance payment) invoices: partner, dates, totals and PaymentStatus. Filters optional, combined with AND.
- `idoklad_list_credit_notes`: List credit notes. List credit notes (dobropisy): partner, dates, totals, the credited invoice. Filters optional, combined with AND.
- `idoklad_list_issued_payments`: List payments of issued invoices. List the payments received against issued invoices: date, amount, payment method, invoice. Filters optional, combined with AND.
- `idoklad_list_received_payments`: List payments of received invoices. List the payments made against received invoices: date, amount, payment method, invoice. Filters optional, combined with AND.
- `idoklad_list_price_list_items`: List price list items. List price list (catalog) items: code, name, unit price, unit, VAT rate.
- `idoklad_list_bank_accounts`: List bank accounts. List the company's bank accounts in iDoklad: account number, IBAN, currency, default flag.
- `idoklad_list_numeric_sequences`: List numbering sequences. List document numbering sequences (číselné řady): id, document type, format, last number.
- `idoklad_list_codebook`: List a codebook (lookup list). List one of iDoklad's lookup lists, to find the ids other tools need: currencies, payment\_options, vat\_rates, vat\_codes, countries, constant\_symbols, banks, vat\_reverse\_charge\_codes.
- `idoklad_get_statistics`: Get statistics. Ready-made statistics: agenda\_summary (document counts), top\_debtors and top\_partners (count = how many), debt\_intervals (unpaid overdue invoices by age), invoicing\_for\_year (year = actual or last), invoicing\_for\_period (period = month, quarter or year; periods = how many periods back).

### Changes data (5)

- `idoklad_create_contact`: Create a contact. WRITE: create a new contact (customer or supplier) in iDoklad. company\_name and country\_id are required (country ids: idoklad\_list\_codebook countries). Does not check for duplicates: search with idoklad\_list\_contacts first.
- `idoklad_create_issued_invoice`: Create an issued invoice. WRITE: create an issued (sales) invoice for a contact. Starts from the agenda's default invoice (GET /v3/IssuedInvoices/Default: currency, exchange rate, numbering and serial number, payment method, maturity, VAT regime) and applies your values; the currency and numbering sequence are always the agenda's defaults (foreign-currency invoices are not supported here), then POST /v3/IssuedInvoices. It books a real, numbered invoice (it is not sent to anyone; use idoklad\_send\_issued\_invoice for that). Items: name, unit\_price, amount (default 1), vat\_rate (basic, reduced1, reduced2 or zero; default basic) and price\_type (without\_vat or with\_vat; default without\_vat).
- `idoklad_mark_issued_invoice_paid`: Mark an issued invoice as paid. WRITE: record a full payment of an issued invoice on the given date (creates the payment; the invoice becomes paid).
- `idoklad_send_issued_invoice`: E-mail an issued invoice. WRITE: e-mail an issued invoice (PDF or link) to the customer's address on the contact. This sends a real e-mail; send\_to\_partner defaults to true. Optionally also a copy to yourself, your accountant (set in iDoklad) or up to 5 other recipients. The subject and body default to your iDoklad template.
- `idoklad_mark_received_invoice_paid`: Mark a received invoice as paid. WRITE: record a full payment of a received invoice on the given date (creates the payment; the invoice becomes paid).

### Your UsefulAPI plan (4)

- `idoklad_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `idoklad_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the iDoklad tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `idoklad_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for iDoklad (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `idoklad_cancel_subscription`: Cancel the paid plan. Cancel every paid iDoklad subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run idoklad\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with iDoklad in Claude or ChatGPT?

Find overdue invoices and top debtors. Review an issued invoice and its payments. Create an invoice for a new customer. Mark invoices as paid. E-mail an invoice to the customer. See [what you can do](https://usefulapi.io/idoklad/#uses) for the details.

### Is this an official iDoklad product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by iDoklad. The server calls the iDoklad API with your own iDoklad access, so it sees only the data that your account can see.

### How do I connect iDoklad to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **iDoklad by UsefulAPI** and the URL `https://idoklad.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Client Id** and **Client Secret**. Then turn on **iDoklad by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http idoklad https://idoklad.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/idoklad/#connect).

### How do I connect iDoklad to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **iDoklad by UsefulAPI** and the URL `https://idoklad.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Client Id** and **Client Secret**. Then install **iDoklad by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted iDoklad MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Client Id** and **Client Secret**. See [Before you connect](https://usefulapi.io/idoklad/#setup) for where to find them.

### Do I put my iDoklad key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Client Id** and **Client Secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my iDoklad credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the iDoklad API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in iDoklad.

### Can the AI change my iDoklad data?

Yes, if you approve it. 5 of the 21 iDoklad tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`idoklad_usage_status` is free). They do not change the limits of the iDoklad API, which still apply. Each subscription covers this iDoklad server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `idoklad_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `idoklad_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `idoklad_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a iDoklad tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `idoklad_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [iDoklad MCP server page](https://usefulapi.io/idoklad/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
