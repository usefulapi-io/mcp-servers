# Bukku MCP server

> Read Bukku contacts, accounts, invoices, bills and journals; create contacts and sales invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bukku).

- Server URL: https://bukku.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bukku/

## Connect Bukku to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bukku by UsefulAPI, URL https://bukku.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bukku%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbukku.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bukku https://bukku.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bukku@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bukku by UsefulAPI' https://bukku.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bukku --url https://bukku.usefulapi.io/mcp`, then `codex mcp login bukku`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bukku by UsefulAPI, URL https://bukku.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bukku by UsefulAPI, URL https://bukku.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bukku.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company subdomain** and **Bukku access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Bukku open **Control Panel → Integrations**, switch **API Access** on and click **Save** to show the Access Token. The subdomain is the name before `.bukku.my` in your Bukku address. The token has full access to the company, so keep it private. It is used only to call the Bukku API on your behalf and is never shown to anyone.

## Example requests

- Which sales invoices are overdue, and how much does each customer owe?
- Show last month's purchase bills from my suppliers.
- Create a draft invoice for Alpha Company Sdn Bhd for 3 hours of consulting at RM 200.
- List the bank money-in transactions for this week.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Bukku server only.

## Tools (31)

### Read only (20)

- `bukku_list_contacts`: List contacts. List contacts (customers, suppliers, employees) with name, code, type, receivable and payable balances. Search matches the name, receivable, payable and created date.
- `bukku_get_contact`: Get contact. One contact with its persons, addresses, tax and registration numbers, default accounts and credit limit.
- `bukku_list_contact_groups`: List contact groups. List the contact groups; use their ids to filter bukku\_list\_contacts.
- `bukku_list_accounts`: List accounts (chart of accounts). List ledger accounts from the chart of accounts, optionally by category. Account ids are used on invoice lines.
- `bukku_get_account`: Get account. One ledger account by id.
- `bukku_list_products`: List products. List products and bundles (sales and purchase details, SKU, stock).
- `bukku_get_product`: Get product. One product with its units, prices, accounts and tax settings.
- `bukku_list_product_groups`: List product groups. List the product groups.
- `bukku_list_sales_invoices`: List sales invoices. List sales invoices with number, date, contact, amount, balance and payment status. Filter by date, customer, payment status (PAID, OUTSTANDING, OVERDUE) or keywords.
- `bukku_list_sales_documents`: List other sales documents. List quotes, sales orders, delivery orders, credit notes, customer payments or refunds (invoices have their own tool, bukku\_list\_sales\_invoices). payment\_status applies to credit notes, payments and refunds only.
- `bukku_get_sales_document`: Get sales document. One sales document in full (lines, taxes, terms, payments, status): an invoice, quote, order, delivery order, credit note, payment or refund.
- `bukku_list_purchase_bills`: List purchase bills. List purchase bills with number, date, supplier, amount, balance and payment status. Filter by date, supplier, payment status (PAID, OUTSTANDING, OVERDUE) or keywords.
- `bukku_list_purchase_documents`: List other purchase documents. List purchase orders, goods received notes, supplier credit notes, supplier payments or refunds (bills have their own tool, bukku\_list\_purchase\_bills). payment\_status applies to credit notes, payments and refunds only.
- `bukku_get_purchase_document`: Get purchase document. One purchase document in full (lines, taxes, terms, payments, status): a bill, order, goods received note, credit note, payment or refund.
- `bukku_list_journal_entries`: List journal entries. List manual journal entries by date, status or keywords.
- `bukku_get_journal_entry`: Get journal entry. One journal entry with its debit and credit lines.
- `bukku_list_bank_transactions`: List bank transactions. List banking transactions: money in (incomes), money out (expenses) or transfers between accounts. contact\_id and sort\_by do not apply to transfers.
- `bukku_get_bank_transaction`: Get bank transaction. One money in, money out or transfer transaction in full.
- `bukku_list_tags`: List tags. List the tags (labels) that can be put on transactions.
- `bukku_get_lookup_lists`: Get lookup lists. Reference data needed to fill in documents: tax codes, payment terms, payment methods, currencies, countries, accounts, contact groups, product groups, price levels, tag groups, number formats, custom fields and company settings. Read-only (POST /v2/lists is a read endpoint).

### Changes data (7)

- `bukku_create_contact`: Create contact. WRITE: create a contact (customer, supplier and/or employee) in Bukku. The contact code must be unique (A-Z, 0-9, \_ and -, max 15 characters).
- `bukku_set_contact_archived`: Archive or unarchive contact. WRITE: archive (is\_archived true) or restore (false) a contact. Archiving hides it from active lists; nothing is deleted.
- `bukku_create_sales_invoice`: Create sales invoice. WRITE: create a sales invoice for a customer. status defaults to draft (nothing posted to the ledger), status ready finalizes it and affects the books. payment\_mode credit needs term\_items, cash needs deposit\_items. Companies with MyInvois submission switched on must pass myinvois\_action when status is ready: NORMAL (not sent), EXTERNAL (already validated elsewhere) or VALIDATE (submits the invoice to LHDN MyInvois, which cannot be taken back). Look up contact, account, term and tax code ids first.
- `bukku_create_sales_document`: Create sales document. WRITE: create a sales quote, order, delivery order or credit note for a customer. status defaults to draft (nothing posted); ready finalizes it. A credit\_note previews until confirm is true: ask the user before confirm true. term\_items apply to quote and order only; link\_items (invoices the credit applies to) to credit\_note only; myinvois\_action to a credit\_note with status ready only. Look up contact, account and tax code ids first.
- `bukku_update_sales_document`: Update draft sales document. WRITE: change a DRAFT sales quote, order, delivery order or invoice. Read it first with bukku\_get\_sales\_document. Only what you give changes; Bukku keeps the rest. Lines: items change lines by id (give the whole line) and add lines without id; delete\_line\_ids deletes lines; every other current line stays as it is in Bukku. term\_items replace the payment terms the same way (quote, order and credit invoice). fields set custom field values by field\_id and remove\_field\_ids clears them; other current values stay. Refuses documents that are not draft, cash invoices and documents with bundle or subtotal lines. Previews until confirm is true: show the preview to the user and ask before confirm true.
- `bukku_create_purchase_document`: Create purchase document. WRITE: create a purchase order, bill, goods received note, payment or refund for a supplier, or for an employee on a payment or claim bill. A bill needs payment\_mode: cash (needs deposit\_items), credit (term\_id or due\_date) or claim (employee contact\_id, supplier contact2\_id). A payment needs amount and deposit\_items; a refund needs deposit\_items and records cash received, never money paid out. payment and refund preview until confirm is true; a bill with deposit\_items or myinvois\_action VALIDATE previews too: ask the user before confirm true. link\_items apply a payment or refund to the transactions Bukku accepts for it. Look up contact, account, term, payment method and tax code ids first.
- `bukku_create_bank_transaction`: Create bank transaction. WRITE: create a money in (receipt, POST /banking/incomes) or money out (payment, POST /banking/expenses) bank transaction. bank\_items give the accounts and amounts; deposit\_items give the payment method breakdown. Previews until confirm is true: ask the user before confirm true. status defaults to draft; ready posts it to the ledger. Look up account, payment method and tax code ids first.

### Your UsefulAPI plan (4)

- `bukku_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bukku_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bukku tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bukku_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bukku (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bukku_cancel_subscription`: Cancel the paid plan. Cancel every paid Bukku subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bukku\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bukku in Claude or ChatGPT?

Chase overdue sales invoices. Review supplier bills. Draft a sales invoice. Add a customer or supplier. Review bank activity. Browse accounts and journals. See [what you can do](https://usefulapi.io/bukku/#uses) for the details.

### Is this an official Bukku product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bukku. The server calls the Bukku API with your own Bukku access, so it sees only the data that your account can see.

### How do I connect Bukku to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bukku by UsefulAPI** and the URL `https://bukku.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Company subdomain** and **Bukku access token**. Then turn on **Bukku by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bukku https://bukku.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bukku/#connect).

### How do I connect Bukku to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bukku by UsefulAPI** and the URL `https://bukku.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Company subdomain** and **Bukku access token**. Then install **Bukku by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bukku MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Company subdomain** and **Bukku access token**. See [Before you connect](https://usefulapi.io/bukku/#setup) for where to find them.

### Do I put my Bukku key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Company subdomain** and **Bukku access token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bukku credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bukku API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bukku.

### Can the AI change my Bukku data?

Yes, if you approve it. 7 of the 27 Bukku tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bukku_usage_status` is free). They do not change the limits of the Bukku API, which still apply. Each subscription covers this Bukku server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bukku_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bukku_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bukku_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bukku tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bukku_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bukku MCP server page](https://usefulapi.io/bukku/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
