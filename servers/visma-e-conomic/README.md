# e-conomic MCP server

> Read invoices, customers, accounts and products, and create draft invoices in e-conomic. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by e-conomic).

- Server URL: https://visma-e-conomic.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/visma-e-conomic/

## Connect e-conomic to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name e-conomic by UsefulAPI, URL https://visma-e-conomic.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=e-conomic%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvisma-e-conomic.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http visma-e-conomic https://visma-e-conomic.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install visma-e-conomic@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'e-conomic by UsefulAPI' https://visma-e-conomic.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add visma-e-conomic --url https://visma-e-conomic.usefulapi.io/mcp`, then `codex mcp login visma-e-conomic`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name e-conomic by UsefulAPI, URL https://visma-e-conomic.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name e-conomic by UsefulAPI, URL https://visma-e-conomic.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://visma-e-conomic.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Agreement grant token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

You can also find the grant token later in e-conomic under All settings, Extensions, Apps. The token is used only to call the e-conomic API on your behalf and to derive a private account id; it is never shown to anyone. The tools read the books and can create customers, products, draft invoices, draft orders and journal vouchers (drafts in a journal). They never book or send an invoice.

## Example requests

- Which customers have overdue invoices, and how much is owed in total?
- Draft an invoice for customer 12 with 3 hours of consulting at 950 DKK.
- Show the booked invoices from October 2026 with their amounts.
- What is the balance of account 1000 in the current accounting year?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this e-conomic server only.

## Tools (34)

### Read only (25)

- `economic_get_self`: Get agreement. The agreement behind the grant token: agreement number and type, company details, the user, the app and the enabled modules. Use it to confirm which company the tools read.
- `economic_list_customers`: List customers. List customers with optional filter, pagesize and skippages. Returns customer numbers, names, contact data and balances.
- `economic_get_customer`: Get customer. One customer by customer number: contacts, delivery locations, terms, group, VAT zone and totals.
- `economic_list_booked_invoices`: List booked invoices. List booked (issued) invoices with optional filter, e.g. date$gte:2026-01-01 or customer filters where the API allows.
- `economic_get_booked_invoice`: Get booked invoice. One booked invoice by number: customer, amounts, VAT, due date, lines and whether it was sent.
- `economic_list_unpaid_invoices`: List unpaid invoices. Booked invoices that are not paid yet (not yet due or overdue).
- `economic_list_overdue_invoices`: List overdue invoices. Booked invoices past their due date that are not paid.
- `economic_list_draft_invoices`: List draft invoices. Draft invoices that are not booked yet.
- `economic_get_draft_invoice`: Get draft invoice. One draft invoice by number, with its lines.
- `economic_list_products`: List products. List products and services with optional filter: number, name, prices and barred state.
- `economic_get_product`: Get product. One product by product number: name, description, prices, unit, product group and inventory.
- `economic_list_accounts`: List accounts. The chart of accounts: account number, name, type, balance and debit or credit side.
- `economic_get_account`: Get account. One account by account number, with its balance and links to accounting years.
- `economic_list_journals`: List journals. Journals (kladder) that vouchers are posted to.
- `economic_list_journal_vouchers`: List journal vouchers. Vouchers (drafts) in one journal.
- `economic_list_suppliers`: List suppliers. List suppliers with optional filter.
- `economic_get_supplier`: Get supplier. One supplier by supplier number.
- `economic_list_currencies`: List currencies. Currencies enabled on the agreement, with ISO codes and exchange rates.
- `economic_list_payment_terms`: List payment terms. Payment terms with their numbers (used when creating customers and invoices).
- `economic_list_vat_zones`: List VAT zones. VAT zones (domestic, EU, abroad, …) with their numbers.
- `economic_list_customer_groups`: List customer groups. Customer groups with their numbers (required when creating a customer).
- `economic_list_product_groups`: List product groups. Product groups with their numbers (used when creating products).
- `economic_list_units`: List units. Units of measure with their numbers (used on products and invoice lines).
- `economic_list_layouts`: List layouts. Invoice and document layouts with their numbers.
- `economic_list_accounting_years`: List accounting years. Accounting years with their start and end dates and status.

### Changes data (5)

- `economic_create_customer`: Create customer. Create a customer. Name, customer group, VAT zone and payment terms are needed; read the numbers with the list tools first. Writes master data to the company's books.
- `economic_create_draft_invoice`: Create draft invoice. Create a DRAFT invoice for a customer with its lines. It is not booked and not sent: a person books it in e-conomic. The recipient comes from the customer. Currency, payment terms and layout come from the customer unless given. Every line needs a product number and a description; e-conomic accepts a price only on a line with a product.
- `economic_create_draft_order`: Create draft order. WRITE: create a DRAFT order for a customer with its lines. It is not an invoice and it is not sent. Ask the user before creating it. The recipient comes from the customer. Currency, payment terms and layout come from the customer unless given. Each line needs a product number. Not available when the agreement has the inventory module.
- `economic_create_product`: Create product. Create a product or service with a unique product number, a name and a sales price.
- `economic_create_journal_voucher`: Create journal voucher. WRITE: create a journal voucher with finance lines in one journal (kladde). It stays a draft in the journal: a person books it in e-conomic. Ask the user before creating it. To retry after a lost reply, send the same idempotency\_key (kept one hour by e-conomic) and the same voucher\_number.

### Your UsefulAPI plan (4)

- `economic_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `economic_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the e-conomic tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `economic_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for e-conomic (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `economic_cancel_subscription`: Cancel the paid plan. Cancel every paid e-conomic subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run economic\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with e-conomic in Claude or ChatGPT?

Find customers with overdue invoices. Draft an invoice for a customer. Review the booked invoices of a period. Check the balance of a ledger account. Create a customer with the right terms. Add a product or service with a sales price. See [what you can do](https://usefulapi.io/visma-e-conomic/#uses) for the details.

### Is this an official e-conomic product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by e-conomic. The server calls the e-conomic API with your own e-conomic access, so it sees only the data that your account can see.

### How do I connect e-conomic to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **e-conomic by UsefulAPI** and the URL `https://visma-e-conomic.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Agreement grant token**. Then turn on **e-conomic by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http visma-e-conomic https://visma-e-conomic.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/visma-e-conomic/#connect).

### How do I connect e-conomic to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **e-conomic by UsefulAPI** and the URL `https://visma-e-conomic.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Agreement grant token**. Then install **e-conomic by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted e-conomic MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Agreement grant token**. See [Before you connect](https://usefulapi.io/visma-e-conomic/#setup) for where to find it.

### Do I put my e-conomic key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Agreement grant token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my e-conomic credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the e-conomic API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in e-conomic.

### Can the AI change my e-conomic data?

Yes, if you approve it. 5 of the 30 e-conomic tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`economic_usage_status` is free). They do not change the limits of the e-conomic API, which still apply. Each subscription covers this e-conomic server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `economic_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `economic_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `economic_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a e-conomic tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `economic_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [e-conomic MCP server page](https://usefulapi.io/visma-e-conomic/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
