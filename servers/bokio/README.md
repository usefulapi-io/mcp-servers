# Bokio MCP server

> Read Bokio accounts, invoices and customers; create drafts and journal entries. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bokio).

- Server URL: https://bokio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bokio/

## Connect Bokio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bokio by UsefulAPI, URL https://bokio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bokio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbokio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bokio https://bokio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bokio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bokio by UsefulAPI' https://bokio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bokio --url https://bokio.usefulapi.io/mcp`, then `codex mcp login bokio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bokio by UsefulAPI, URL https://bokio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bokio by UsefulAPI, URL https://bokio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bokio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Bokio account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads the company's information, fiscal years, chart of accounts, journal entries, customers, invoices, credit notes, items, suppliers and supplier invoices. It can create customers and invoice drafts and, only when you ask, publish or bookkeep an invoice, or post or reverse a journal entry (bookkeeping steps that cannot be undone). It never deletes anything. The company needs a Bokio plan with API access. You can revoke access any time in Bokio under Integrations.

## Example requests

- Show the company's fiscal years and chart of accounts.
- List invoices and show the details of one invoice.
- Create an invoice draft for an existing customer.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this Bokio server only.

## Tools (27)

### Read only (17)

- `bokio_get_company_information`: Get company information. The connected Bokio company: name, organisation number, company type, address, contact details.
- `bokio_list_fiscal_years`: List fiscal years. Fiscal years (id, start and end date, cash or accrual accounting method, open or closed).
- `bokio_get_fiscal_year`: Get a fiscal year. One fiscal year by id.
- `bokio_list_chart_of_accounts`: List chart of accounts. The company's complete chart of accounts (account number, name, base-plan or custom). Not paginated.
- `bokio_get_account`: Get an account. One account of the chart of accounts by its number (for example 1930).
- `bokio_list_journal_entries`: List journal entries. Bookkeeping journal entries (verifications) with their debit/credit lines. Filter by date or number.
- `bokio_get_journal_entry`: Get a journal entry. One journal entry (verification) with its lines.
- `bokio_list_customers`: List customers. Customers of the company, highest customer number first.
- `bokio_get_customer`: Get a customer. One customer by id.
- `bokio_list_invoices`: List invoices. Sales invoices (draft, published, paid, overdue, credited) with line items and totals.
- `bokio_get_invoice`: Get an invoice. One sales invoice by id, with line items.
- `bokio_list_invoice_payments`: List invoice payments. Payments registered against one sales invoice.
- `bokio_list_credit_notes`: List credit notes. Credit notes (draft or published).
- `bokio_get_credit_note`: Get a credit note. One credit note by id, with line items.
- `bokio_list_items`: List items (products and services). Reusable invoice items: description, product type, unit price, tax rate, bookkeeping account.
- `bokio_list_suppliers`: List suppliers. Suppliers of the company with payment details.
- `bokio_list_supplier_invoices`: List supplier invoices. Supplier (purchase) invoices with remaining amounts and their journal entry.

### Changes data (6)

- `bokio_create_customer`: Create a customer. Create a customer in the company's Bokio. If customerNumber is omitted Bokio picks the next number. Not idempotent: calling twice creates two customers; check bokio\_list\_customers first.
- `bokio_create_invoice_draft`: Create an invoice draft. Create a DRAFT sales invoice. Nothing is bookkept and nothing is sent until bokio\_publish\_invoice. Not idempotent: calling twice creates two drafts.
- `bokio_publish_invoice`: Publish an invoice (IRREVERSIBLE). IRREVERSIBLE: publish a draft invoice. It becomes official and immutable and gets its invoice number. This does NOT bookkeep it (use bokio\_record\_invoice for that) and Bokio does NOT e-mail it to the customer through the API. Only call when the user has confirmed this exact invoice.
- `bokio_record_invoice`: Bookkeep an invoice (IRREVERSIBLE). IRREVERSIBLE: record (bookkeep) a published invoice: Bokio posts it to the ledger using the accounts of its line items. Call after bokio\_publish\_invoice, only when the user has confirmed.
- `bokio_create_journal_entry`: Create a journal entry (IRREVERSIBLE). IRREVERSIBLE bookkeeping: post a journal entry (verification) to the ledger. Debits must equal credits. It can only be undone by reversing it with bokio\_reverse\_journal\_entry, which posts a counter-entry. Not idempotent: calling twice posts two entries. Only call when the user has confirmed the exact lines.
- `bokio_reverse_journal_entry`: Reverse a journal entry (IRREVERSIBLE). IRREVERSIBLE: post a counter-entry that cancels a journal entry. Only entries created through the API can be reversed; the original stays in the ledger. Only call when the user has confirmed.

### Your UsefulAPI plan (4)

- `bokio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bokio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bokio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bokio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bokio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bokio_cancel_subscription`: Cancel the paid plan. Cancel every paid Bokio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bokio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bokio in Claude or ChatGPT?

Review bookkeeping setup. Inspect invoices and payments. Prepare an invoice draft. See [what you can do](https://usefulapi.io/bokio/#uses) for the details.

### Is this an official Bokio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bokio. The server calls the Bokio API with your own Bokio access, so it sees only the data that your account can see.

### How do I connect Bokio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bokio by UsefulAPI** and the URL `https://bokio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Bokio** login page: sign in and approve the access. Then turn on **Bokio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bokio https://bokio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bokio/#connect).

### How do I connect Bokio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bokio by UsefulAPI** and the URL `https://bokio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Bokio** login page: sign in and approve the access. Then install **Bokio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bokio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Bokio account. You sign in to Bokio and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Bokio account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bokio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bokio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Bokio at any time.

### Can the AI change my Bokio data?

Yes, if you approve it. 6 of the 23 Bokio tools can create or change data. The other 17 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bokio_usage_status` is free). They do not change the limits of the Bokio API, which still apply. Each subscription covers this Bokio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bokio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bokio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bokio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bokio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bokio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bokio MCP server page](https://usefulapi.io/bokio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
