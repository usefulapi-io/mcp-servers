# Briox MCP server

> Read invoices, journals and accounts; create customers, items and unposted invoices in Briox. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Briox).

- Server URL: https://briox.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/briox/

## Connect Briox to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Briox by UsefulAPI, URL https://briox.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Briox%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbriox.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http briox https://briox.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install briox@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Briox by UsefulAPI' https://briox.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add briox --url https://briox.usefulapi.io/mcp`, then `codex mcp login briox`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Briox by UsefulAPI, URL https://briox.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Briox by UsefulAPI, URL https://briox.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://briox.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Country of your Briox account**, **Account ID** and **Authentication token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Briox must first register you as an API developer: email apisupport@briox.se. Then in Briox open **Admin → Users**, click the gear next to your user, scroll to **Application Token** and generate an Authentication token (it works once). The Account ID is the long number in parentheses next to the company name under **Your Account**. They are used only to call the Briox API on your behalf and are never shown to anyone.

## Example requests

- Which of my customer invoices are overdue, and how much is open in total?
- List my supplier invoices from this month.
- Show the voucher entries of the last financial year for account 1930.
- Create an unposted invoice for customer 1023 with two rows.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Briox server only.

## Tools (29)

### Read only (22)

- `briox_get_company_info`: Get the company information. The Briox company the connection belongs to: name, address, bank details, organization number and more. Good first call.
- `briox_list_customers`: List customers. List customers (custno, name, address, e-mail, phone, company number, active flag). Paged: pass next\_page as page.
- `briox_list_suppliers`: List suppliers. List suppliers (supplierno, name, address, e-mail, company number). Paged: pass next\_page as page.
- `briox_list_customer_invoices`: List customer invoices. List customer (sales) invoices with total, saldo (open amount), invoice and due date, customer. Filter by date range, status (for example overdue, unsettled, finalpayed) and type. Paged: pass next\_page as page.
- `briox_list_supplier_invoices`: List supplier invoices. List supplier (purchase) invoices with total, saldo, payment status, invoice and payment date, supplier. Filter by date range. Paged: pass next\_page as page.
- `briox_list_items`: List items (articles). List items (products and services) with description, unit, type, prices, VAT rate and stock. Paged: pass next\_page as page.
- `briox_get_customer`: Get a customer. One customer with addresses, payment terms, VAT number, delivery methods and defaults.
- `briox_get_supplier`: Get a supplier. One supplier with addresses, bank details, payment terms and defaults.
- `briox_get_customer_invoice`: Get a customer invoice. One customer invoice with rows, totals, saldo, payment and reminder state.
- `briox_get_supplier_invoice`: Get a supplier invoice. One supplier invoice with rows, totals, payment status, linked files and deviations.
- `briox_get_item`: Get an item (article). One item (article) with prices, VAT rate, accounts, stock and supplier data.
- `briox_list_accounts`: List accounts (chart of accounts). List ledger accounts with description, VAT code, active flag and incoming balance for a financial year. Paged: pass next\_page as page.
- `briox_list_financial_years`: List financial years. List the financial years (id, from and to date, accounting method). The id is the financial year argument of the journal tools.
- `briox_list_journal_series`: List journal (voucher) series. List the journal series of a financial year (for example A, B).
- `briox_list_journals`: List journals (vouchers). List journal entries (vouchers with their debit/credit rows) of a financial year, optionally of one series and a date range. Paged: pass next\_page as page.
- `briox_get_journal`: Get a journal (voucher). One journal entry with all its debit/credit rows.
- `briox_get_bank_account_balances`: Get bank account balances. The balances of the company's bank accounts.
- `briox_list_vat_codes`: List VAT codes. List VAT codes with description and percentage.
- `briox_list_payment_terms`: List payment terms. List payment terms (the ids usable on customers and invoices).
- `briox_list_projects`: List projects. List projects with leader, status, dates and customers. Paged: pass next\_page as page.
- `briox_list_cost_centers`: List cost centers. List cost centers (code, text, active). Paged: pass next\_page as page.
- `briox_list_sales_orders`: List sales orders. List sales orders, optionally by date range and status. Paged: pass next\_page as page.

### Changes data (3)

- `briox_create_customer`: Create a customer. Create a customer in Briox (the customer number custno is assigned by you; use a free number). Creates a new record; it never changes an existing one.
- `briox_create_item`: Create an item (article). Create an item (a product or service) in Briox. Prices are set in Briox afterwards. Creates a new record only.
- `briox_create_customer_invoice`: Create an unposted customer invoice. Create a customer invoice that is NOT posted (post=false): it is saved for review and the user posts and sends it in Briox. Needs an existing customer and at least one row.

### Your UsefulAPI plan (4)

- `briox_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `briox_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Briox tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `briox_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Briox (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `briox_cancel_subscription`: Cancel the paid plan. Cancel every paid Briox subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run briox\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Briox in Claude or ChatGPT?

Find overdue customer invoices. Review supplier invoices of a period. Look up a voucher in the ledger. Check bank balances and project status. Add a customer and an item. Prepare an invoice for review. See [what you can do](https://usefulapi.io/briox/#uses) for the details.

### Is this an official Briox product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Briox. The server calls the Briox API with your own Briox access, so it sees only the data that your account can see.

### How do I connect Briox to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Briox by UsefulAPI** and the URL `https://briox.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Country of your Briox account**, **Account ID** and **Authentication token**. Then turn on **Briox by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http briox https://briox.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/briox/#connect).

### How do I connect Briox to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Briox by UsefulAPI** and the URL `https://briox.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Country of your Briox account**, **Account ID** and **Authentication token**. Then install **Briox by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Briox MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Country of your Briox account**, **Account ID** and **Authentication token**. See [Before you connect](https://usefulapi.io/briox/#setup) for where to find them.

### Do I put my Briox key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Country of your Briox account**, **Account ID** and **Authentication token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Briox credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Briox API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Briox.

### Can the AI change my Briox data?

Yes, if you approve it. 3 of the 25 Briox tools can create or change data. The other 22 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`briox_usage_status` is free). They do not change the limits of the Briox API, which still apply. Each subscription covers this Briox server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `briox_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `briox_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `briox_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Briox tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `briox_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Briox MCP server page](https://usefulapi.io/briox/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
