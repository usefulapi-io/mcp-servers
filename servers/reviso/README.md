# Reviso MCP server

> Read customers, invoices and ledger entries; create customers and draft invoices in Reviso. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Reviso).

- Server URL: https://reviso.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/reviso/

## Connect Reviso to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Reviso by UsefulAPI, URL https://reviso.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Reviso%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Freviso.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http reviso https://reviso.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install reviso@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Reviso by UsefulAPI' https://reviso.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add reviso --url https://reviso.usefulapi.io/mcp`, then `codex mcp login reviso`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Reviso by UsefulAPI, URL https://reviso.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Reviso by UsefulAPI, URL https://reviso.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://reviso.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Agreement Grant Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Get the token in Reviso: open [the UsefulAPI request-access page](https://app.reviso.com/api1/requestaccess.aspx?appId=kmQMhLjVLVle2z9XpWG6PLRBWXAClwJPmR5PRIdyAB41&locale=en-GB), sign in with a Reviso user that has the **Superuser** role, grant access to your company, then copy the token Reviso shows and paste it here. The grant is valid for 360 days, and you can remove it in Reviso at any time. The token is used only to call the Reviso API on your behalf; it is never shown to anyone.

## Example requests

- Which customer invoices are overdue, and how much is outstanding per customer?
- Show me all invoices booked to Schmidt & Co. this year.
- Create a draft invoice for customer 102 with 3 hours of product 110.
- List the ledger entries on account 4000 for the current accounting year.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Reviso server only.

## Tools (27)

### Read only (19)

- `reviso_get_company`: Get the connected company. The connected Reviso agreement: company name, address, VAT number, bank details, base currency, VAT reporting frequency, agreement number and country type, the granting user and the app. Good first call.
- `reviso_list_customers`: List or search customers. List customers with number, name, address, VAT number, currency, payment terms, VAT zone and balance. search matches the name (contains, case-insensitive); filter and sort take the raw Reviso syntax. Paged: pass next\_page as page.
- `reviso_get_customer`: Get a customer. One customer by customer number: address, contacts reference, groups, payment terms, VAT zone, credit limit, balance and bank details.
- `reviso_list_suppliers`: List or search suppliers. List suppliers with number, name, address, VAT number, currency, payment terms and VAT zone. search matches the name (contains). Paged: pass next\_page as page.
- `reviso_get_supplier`: Get a supplier. One supplier by supplier number: address, group, payment terms, VAT zone, bank account and default voucher template.
- `reviso_list_products`: List or search products. List products and services with number, name, group, unit, sales price, cost price and (with the inventory module) stock. search matches the name (contains). Paged: pass next\_page as page.
- `reviso_get_product`: Get a product. One product by product number (a string): name, description, group, unit, prices, barcode, stock.
- `reviso_list_invoices`: List sales invoices. List sales invoices by state: drafts (not yet booked), booked (all issued), unpaid, paid, overdue, not-due. Each row has number, customer, date, due date, currency, net/gross/VAT amounts and remaining balance. Filter by customer\_number and dates; filter and sort take the raw Reviso syntax. Paged: pass next\_page as page.
- `reviso_get_invoice`: Get a sales invoice. One sales invoice with its lines, recipient, payment terms and totals. A draft is addressed by its draft number (the id of a drafts row), a booked invoice by its bookedInvoiceNumber (the voucher number shown in booked, unpaid, paid, overdue and not-due rows).
- `reviso_list_orders`: List sales orders. List sales orders with number, customer, date, currency, net/gross amounts, sent and archived flags. Filter by customer\_number; filter and sort take the raw Reviso syntax. Paged: pass next\_page as page.
- `reviso_get_order`: Get a order. One order with its lines, recipient, delivery, payment terms and totals, by its id (the id of a reviso\_list\_orders row).
- `reviso_list_quotations`: List quotations. List quotations with number, customer, date, currency, net/gross amounts, sent and archived flags. Filter by customer\_number; filter and sort take the raw Reviso syntax. Paged: pass next\_page as page.
- `reviso_get_quotation`: Get a quotation. One quotation with its lines, recipient, delivery, payment terms and totals, by its id (the id of a reviso\_list\_quotations row).
- `reviso_list_accounts`: List the chart of accounts. List ledger accounts with number, name, type (heading, profitAndLoss, status, sum, ...), debit/credit side, current balance and barred flag. search matches the name. Paged: pass next\_page as page.
- `reviso_list_accounting_years`: List accounting years. List the agreement's accounting years with their year label, start and end date and closed flag. The year label is what reviso\_list\_account\_totals and reviso\_list\_entries need.
- `reviso_list_account_totals`: Get account totals for a year. Total posted per ledger account (in base currency) for one accounting year: a trial balance. Use reviso\_list\_accounting\_years for the year label. Paged: pass next\_page as page.
- `reviso_list_entries`: List ledger entries for a year. Ledger entries (postings) of one accounting year: account, date, amount, amount in base currency, currency, entry type (customerInvoice, supplierInvoice, financeVoucher, ...) and voucher number. With account\_number only that ledger account's postings are listed. Filter by dates (date\_from/date\_to); the raw filter works on currency and date. Paged: pass next\_page as page.
- `reviso_list_projects`: List projects. List projects (needs the Projects module) with number, name, customer, dates and status. Paged: pass next\_page as page.
- `reviso_list_reference`: List reference data. List one lookup table: customer-groups, supplier-groups, product-groups, payment-terms, payment-types, vat-zones, vat-accounts, currencies, units, layouts (invoice layouts), departments, employees, employee-groups, price-groups or country-codes. The numbers in these rows are what the create tools and invoices reference (customerGroupNumber, paymentTermsNumber, vatZoneNumber, layoutNumber, ...). Paged: pass next\_page as page.

### Changes data (4)

- `reviso_create_customer`: Create a customer. Create a new customer in Reviso. Needs a name, currency and three reference numbers from reviso\_list\_reference (customer-groups, payment-terms, vat-zones). Not idempotent: calling it twice creates two customers, so search with reviso\_list\_customers first. Returns the new customer with its customerNumber.
- `reviso_create_supplier`: Create a supplier. Create a new supplier in Reviso. Needs a name, currency and three reference numbers from reviso\_list\_reference (supplier-groups, payment-terms, vat-zones). Not idempotent: calling it twice creates two suppliers, so search with reviso\_list\_suppliers first. Returns the new supplier with its supplierNumber.
- `reviso_create_product`: Create a product. Create a new product or service in Reviso. Needs a product number (your own code, unique), a name and a product group number (reviso\_list\_reference, resource product-groups). Not idempotent in effect: an existing product number is rejected by Reviso. Returns the new product.
- `reviso_create_draft_invoice`: Create a draft sales invoice. Create a DRAFT sales invoice for an existing customer. It is not booked and not sent: the user reviews, books and sends it in Reviso. Currency, invoice layout, payment terms and the recipient address are copied from the customer (override with the optional fields). Each line names a product\_number and a quantity; the product's unit and sales price apply unless unit\_net\_price is given. Not idempotent: calling it twice creates two drafts. Returns the new draft with its draft number. Makes up to 3 requests.

### Your UsefulAPI plan (4)

- `reviso_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `reviso_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Reviso tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `reviso_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Reviso (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `reviso_cancel_subscription`: Cancel the paid plan. Cancel every paid Reviso subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run reviso\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Reviso in Claude or ChatGPT?

Chase overdue invoices by customer. Look up a customer or supplier record. Review the trial balance and ledger postings. Create a draft invoice for an existing customer. Add a new customer with the right reference numbers. See [what you can do](https://usefulapi.io/reviso/#uses) for the details.

### Is this an official Reviso product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Reviso. The server calls the Reviso API with your own Reviso access, so it sees only the data that your account can see.

### How do I connect Reviso to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Reviso by UsefulAPI** and the URL `https://reviso.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Agreement Grant Token**. Then turn on **Reviso by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http reviso https://reviso.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/reviso/#connect).

### How do I connect Reviso to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Reviso by UsefulAPI** and the URL `https://reviso.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Agreement Grant Token**. Then install **Reviso by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Reviso MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Agreement Grant Token**. See [Before you connect](https://usefulapi.io/reviso/#setup) for where to find it.

### Do I put my Reviso key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Agreement Grant Token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Reviso credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Reviso API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Reviso.

### Can the AI change my Reviso data?

Yes, if you approve it. 4 of the 23 Reviso tools can create or change data. The other 19 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`reviso_usage_status` is free). They do not change the limits of the Reviso API, which still apply. Each subscription covers this Reviso server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `reviso_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `reviso_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `reviso_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Reviso tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `reviso_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Reviso MCP server page](https://usefulapi.io/reviso/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
