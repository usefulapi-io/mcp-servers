# Collmex MCP server

> Review Collmex customers, products, invoices and orders; create customers and addresses. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Collmex).

- Server URL: https://collmex.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/collmex/

## Connect Collmex to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Collmex by UsefulAPI, URL https://collmex.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Collmex%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fcollmex.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http collmex https://collmex.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install collmex@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Collmex by UsefulAPI' https://collmex.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add collmex --url https://collmex.usefulapi.io/mcp`, then `codex mcp login collmex`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Collmex by UsefulAPI, URL https://collmex.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Collmex by UsefulAPI, URL https://collmex.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://collmex.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Collmex customer number**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Collmex create a separate user for this connection under **Verwaltung → Benutzer** and tick **Nur für API** (Collmex requires it for API access, and such users cost nothing extra). The user acts with that user's permissions. Collmex allows 10,000 API calls per day per customer number. Your login is used only to call the Collmex API on your behalf; it is never shown to anyone.

## Example requests

- Which customer invoices are still open and how many days overdue are they?
- Show all invoices to customer 12345 from the last quarter.
- How much stock is available for product A-100?
- Create a new customer Muster GmbH, Hauptstr. 1, 10115 Berlin, DE.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Collmex account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Collmex account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Collmex account, 1,000,000 tool calls / month

Each paid plan covers this Collmex server only.

## Tools (19)

### Read only (13)

- `collmex_list_customers`: List customers. Search Collmex customers (record CUSTOMER\_GET): by customer number, free text (name, city, e-mail ...), postal code or country. Returns address, contact, bank (IBAN/BIC), VAT id, payment terms, agent and status fields. Inactive customers are left out unless asked for.
- `collmex_list_vendors`: List vendors. Search Collmex vendors/suppliers (record VENDOR\_GET): by vendor number, free text, postal code or country. Returns address, contact, bank, VAT id, payment terms and expense account fields.
- `collmex_list_addresses`: List addresses. Search the Collmex address book (record ADDRESS\_GET): customers, vendors and address-book entries in one list, optionally with their contact persons. address\_type: 0 all, 1 customers, 2 vendors, 3 address-book entries.
- `collmex_list_products`: List products. Search Collmex products (record PRODUCT\_GET): by product number, product group, free text (number, description, remark, GTIN, manufacturer) or price group. Returns description, unit, tax class, sales price, purchase data and stock settings.
- `collmex_get_available_stock`: Get available stock. Currently available stock per product (record STOCK\_AVAILABLE\_GET): on-hand stock of the available stock types minus demand due today or earlier. A service product shows (NULL). Leave product\_no empty for every product.
- `collmex_list_invoices`: List invoices. Search Collmex customer invoices and credit notes (record INVOICE\_GET): by invoice number, customer, invoice date range, customer order or product. Each invoice has its header (customer address, dates, payment terms, status code: 0 new, 10 to be posted, 20 open, 30 dunned, 40 settled, 100 deleted) and its positions with quantities, prices and values. Reads only; no PDF/XML export.
- `collmex_list_sales_orders`: List sales orders. Search Collmex customer orders (record SALES\_ORDER\_GET): by order number, customer, order date range or the customer's own order number. Each order has its header (customer address, dates, payment terms, status code: 0 new, 10 confirmed, 30 paid, 50 delivered, 90 invoiced, 100 done, 1000 cancelled) and its positions. Reads only; no PDF export.
- `collmex_list_payment_terms`: List payment terms. The payment terms defined in Collmex (record TERMS\_OF\_PAYMENT\_GET): number, description, payment method and discount periods. The number is what customers, vendors and invoices refer to as payment\_terms.
- `collmex_list_open_items`: List open items. Open items (unpaid invoices) from the Collmex accounting (record OPEN\_ITEMS\_GET), for customers (receivables, default) or vendors (payables). Returns invoice number, document and due date, days overdue, dunning level, amount, paid and outstanding. Optionally as of a key date.
- `collmex_list_accounting_documents`: List accounting postings. Accounting postings (record ACCDOC\_GET), one row per posting position: posting number, date, text, account, debit/credit (0 debit, 1 credit), amount, customer/vendor, invoice number. Filter by fiscal year, account, cost centre, customer, vendor, invoice or document date range. Cancelled postings are excluded unless asked for.
- `collmex_get_account_balances`: Get account balances. Account balances from the Collmex accounting (record ACCBAL\_GET) for a fiscal year: account number, name and balance. Filter by account, account group (1 other, 2 fixed assets, 3 bank/cash, 4 income, 5 expenses, 6 output VAT, 7 input VAT, 8 receivables, 9 payables, 10 depreciation, 11 provisions, 12 inventory, 13 private, 14 non-deductible expenses), cost centre or an up-to date. With a customer or vendor given, the date is ignored.
- `collmex_list_projects`: List projects. Collmex projects (record PROJECT\_GET) with customer, budget, value of recorded activities, completion state and the project's rates (rate number, description, product, hourly or daily rate).
- `collmex_list_activities`: List project activities. Recorded time-tracking activities (record ACTIVITIES\_GET): project, employee, date, from/to times, breaks, description, and the invoice that billed it. Filter by project, employee (needs company), date range, only not-yet-billed or only invoice-relevant activities.

### Changes data (2)

- `collmex_create_customer`: Create customer. WRITE: create a NEW customer in Collmex (record CMXKND without a customer number, so Collmex assigns the next number; an existing customer is never overwritten). Each call creates another customer: check collmex\_list\_customers first to avoid duplicates. Nothing is sent to the customer. Give at least a company or a last name. Returns the new customer number.
- `collmex_create_address`: Create address-book entry. WRITE: create a NEW entry in the Collmex address book (record CMXADR, address type 3, no address number so Collmex assigns one; existing addresses are never overwritten). Each call creates another entry: check collmex\_list\_addresses first to avoid duplicates. Nothing is sent to the person. Give at least a company or a last name. Returns the new address number.

### Your UsefulAPI plan (4)

- `collmex_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `collmex_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Collmex tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `collmex_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Collmex (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `collmex_cancel_subscription`: Cancel the paid plan. Cancel every paid Collmex subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run collmex\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Collmex in Claude or ChatGPT?

Review overdue balances. Check stock before quoting. Review a customer order. Create a customer after checking for duplicates. See [what you can do](https://usefulapi.io/collmex/#uses) for the details.

### Is this an official Collmex product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Collmex. The server calls the Collmex API with your own Collmex access, so it sees only the data that your account can see.

### How do I connect Collmex to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Collmex by UsefulAPI** and the URL `https://collmex.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Collmex customer number**, **API user name** and **API user password**. Then turn on **Collmex by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http collmex https://collmex.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/collmex/#connect).

### How do I connect Collmex to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Collmex by UsefulAPI** and the URL `https://collmex.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Collmex customer number**, **API user name** and **API user password**. Then install **Collmex by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Collmex MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Collmex customer number**, **API user name** and **API user password**. See [Before you connect](https://usefulapi.io/collmex/#setup) for where to find them.

### Do I put my Collmex key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Collmex customer number**, **API user name** and **API user password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Collmex credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Collmex API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Collmex.

### Can the AI change my Collmex data?

Yes, if you approve it. 2 of the 15 Collmex tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`collmex_usage_status` is free). They do not change the limits of the Collmex API, which still apply. Each subscription covers this Collmex server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `collmex_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `collmex_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `collmex_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Collmex tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `collmex_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Collmex MCP server page](https://usefulapi.io/collmex/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
