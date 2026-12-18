# ChargeOver MCP server

> Read ChargeOver customers, invoices, transactions, subscriptions, reports; create customers, quotes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by ChargeOver).

- Server URL: https://chargeover.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/chargeover/

## Connect ChargeOver to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name ChargeOver by UsefulAPI, URL https://chargeover.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ChargeOver%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fchargeover.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http chargeover https://chargeover.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install chargeover@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'ChargeOver by UsefulAPI' https://chargeover.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add chargeover --url https://chargeover.usefulapi.io/mcp`, then `codex mcp login chargeover`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name ChargeOver by UsefulAPI, URL https://chargeover.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name ChargeOver by UsefulAPI, URL https://chargeover.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://chargeover.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ChargeOver app subdomain**, **REST API username** and **REST API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In ChargeOver open **Settings (gear) → Developer → REST API**, enable the API and copy the **username** and **password** shown there. They are API credentials, not your ChargeOver login. The subdomain is the part before **.chargeover.com** in your address. Your credentials are used only to call the ChargeOver API on your behalf; they are never shown to anyone.

## Example requests

- Which invoices are unpaid right now and what is the total balance?
- List the active subscriptions for customer Acme Ltd.
- Show payments and refunds we processed last month.
- Add a note on Acme Ltd's account that they asked for a quote update.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this ChargeOver server only.

## Tools (29)

### Read only (20)

- `chargeover_list_customers`: List or search customers. List customers (companies that are billed). Filterable fields: customer\_id, parent\_customer\_id, bill\_state, ship\_state, bill\_country, ship\_country, external\_key, token, company, superuser\_id, superuser\_email, customer\_status\_state (a = active, i = inactive), customer\_status\_str (active-current, active-overdue, inactive-manual, inactive-activity), custom\_1..custom\_50, write\_datetime, mod\_datetime. Paged: pass next\_offset as offset.
- `chargeover_list_contacts`: List or search contacts. List contacts (the people at customers; the API calls them users). Filterable fields: user\_id, external\_key, first\_name, last\_name, email, phone, user\_type\_id, username, customers.customer\_id (contacts of one customer). Paged: pass next\_offset as offset.
- `chargeover_list_invoices`: List or search invoices. List invoices with status, totals, credits, payments and balance. Filterable fields: invoice\_id, refnumber, customer\_id, invoice\_status\_str (open-unpaid, open-overdue, open-collections, closed-void, closed-paid), invoice\_status\_state (o = open, c = closed), package\_id, package\_token, date, currency\_id, total, balance, subtotal, token, bill\_state, bill\_country, line\_items.item\_id, write\_datetime, mod\_datetime. Paged: pass next\_offset as offset.
- `chargeover_list_transactions`: List or search transactions (read only). List transactions (payments, refunds and credits that already happened; this tool only reads them). Filterable fields: transaction\_id, customer\_id, gateway\_id, currency\_id, creditcard\_id, ach\_id, tokenized\_id, token, external\_key, gateway\_status, gateway\_transid, amount, fee, transaction\_type, transaction\_method, transaction\_detail, transaction\_datetime, transaction\_status.state, transaction\_status.str, applied\_to.invoice\_id, applied\_to.package\_id. Paged: pass next\_offset as offset.
- `chargeover_list_quotes`: List or search quotes. List quotes (proposals for a customer or lead; the list has no line items, get one quote for those). Filterable fields: quote\_id, customer\_id, brand\_id, currency\_id, refnumber, token, external\_key, date, bill\_state, bill\_country, quote\_status\_str (open-new, open-sent, closed-won, closed-lost), quote\_status\_state (o = open, c = closed). Paged: pass next\_offset as offset.
- `chargeover_list_subscriptions`: List or search subscriptions. List subscriptions (the API calls them packages): recurring billing plans of customers. Filterable fields: package\_id, customer\_id, token, brand\_id, paymethod, paycycle (mon, qtr, yrl...), nickname, package\_status\_state (a active, c cancelled, e expired, s suspended), package\_status\_str (active-trial, active-current, active-overdue, canceled-nonpayment, canceled-manual, expired-expired, expired-trial, suspended-suspended), external\_key, write\_datetime, mod\_datetime, cancel\_datetime, line\_items.item\_id, customer.superuser\_email, customer.users.email. Paged: pass next\_offset as offset.
- `chargeover_list_items`: List or search items (products and discounts). List items: the products, services and discounts that go on invoices, quotes and subscriptions, with their pricing tiers. Filterable fields: item\_id, name, external\_key, accounting\_sku, item\_type (service or discount), custom\_1, custom\_2, custom\_3. Paged: pass next\_offset as offset.
- `chargeover_list_notes`: List notes. List notes attached to customers, subscriptions, invoices, contacts, quotes and items. Filterable fields: context\_str (customer, billing\_package, invoice, user, quote, item), context\_id. Paged: pass next\_offset as offset.
- `chargeover_list_usage`: List usage (metered) data. List usage (metered billing) data points recorded against subscription line items. Filterable fields: line\_item\_id, external\_key, from (date), to (date). Paged: pass next\_offset as offset.
- `chargeover_list_coupons`: List coupons. List coupons (code, description, type, enabled, linked discount item). Filterable fields: none documented; the list is small. Paged: pass next\_offset as offset.
- `chargeover_get_customer`: Get a customer. Get one customer by customer\_id: company, status, addresses, primary contact, terms, balance fields, custom fields.
- `chargeover_get_contact`: Get a contact. Get one contact (user) by user\_id: name, email, phone, username, the customers they belong to.
- `chargeover_get_invoice`: Get an invoice. Get one invoice by invoice\_id: status, line items, totals, balance, payments and credits applied, billing address.
- `chargeover_get_transaction`: Get a transaction (read only). Get one transaction (payment, refund or credit that already happened) by transaction\_id: amount, method, status, the invoices it was applied to, related refunds.
- `chargeover_get_quote`: Get a quote. Get one quote by quote\_id: status, line items, totals, memo, links to the invoice or subscription it became.
- `chargeover_get_subscription`: Get a subscription. Get one subscription (package) by package\_id: status, payment cycle, pay method, next invoice date, line items.
- `chargeover_get_item`: Get an item. Get one item (product, service or discount) by item\_id: name, type, SKU, pricing tiers per currency.
- `chargeover_list_reports`: List reports. List the account's saved reports (report\_id and name). Run one with chargeover\_run\_report.
- `chargeover_get_report`: Get a report's definition. A report's name, its available\_filters (field names and allowed operators), available\_columns and default\_columns. Read this before chargeover\_run\_report to know which filters and columns to use.
- `chargeover_run_report`: Run a report. Run a saved report and return its rows (read only; nothing is changed). Filters use the report's own field names from chargeover\_get\_report, for example \[{field:'transaction\_transaction\_date',op:'GTE',value:'2026-01-01'}\]. Operators vary by field (dates GTE/LTE/EQUALS, ids EQUALS, strings CONTAINS/DOES\_NOT\_CONTAIN). To page (offset \> 0) an order is required. Max 1000 rows per page.

### Changes data (5)

- `chargeover_create_customer`: Create a customer. WRITE: create a new customer (no charge, no invoice, no email is sent by this call). Returns the new customer\_id. Add a primary contact with the superuser\_\* fields. Use chargeover\_list\_customers first to avoid a duplicate (external\_key is unique).
- `chargeover_update_customer`: Update a customer. WRITE: change fields of an existing customer; send only the fields to change. Cannot touch payment methods, balances or status. Replaces the previous values of the fields you send.
- `chargeover_create_contact`: Add a contact to a customer. WRITE: add a contact (person) to an existing customer. No email is sent by this call. Returns the new user\_id.
- `chargeover_create_note`: Add a note. WRITE: add a note to a customer, subscription, invoice, contact, quote or item (shown in the ChargeOver UI to the team; never sent to the customer). Returns the note id.
- `chargeover_create_quote`: Create a quote. WRITE: create a quote (a proposal) for an existing customer. Nothing is billed and no email is sent: the quote stays open until someone sends or accepts it in ChargeOver. Each line refers to an existing item (chargeover\_list\_items). paycycle: one = one-time invoice, mon = monthly, 2mn = every 2 months, qtr = quarterly, six = every 6 months, yrl = yearly, 2yr, 3yr, 1wk = weekly, 2wk. Returns the new quote\_id.

### Your UsefulAPI plan (4)

- `chargeover_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `chargeover_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the ChargeOver tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `chargeover_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for ChargeOver (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `chargeover_cancel_subscription`: Cancel the paid plan. Cancel every paid ChargeOver subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run chargeover\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with ChargeOver in Claude or ChatGPT?

Find unpaid and overdue invoices. Check a customer's subscriptions and payments. Run a saved report. Review items, coupons, usage and notes. Add a customer, contact, note or quote. Correct a customer's details. See [what you can do](https://usefulapi.io/chargeover/#uses) for the details.

### Is this an official ChargeOver product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by ChargeOver. The server calls the ChargeOver API with your own ChargeOver access, so it sees only the data that your account can see.

### How do I connect ChargeOver to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **ChargeOver by UsefulAPI** and the URL `https://chargeover.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **ChargeOver app subdomain**, **REST API username** and **REST API password**. Then turn on **ChargeOver by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http chargeover https://chargeover.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/chargeover/#connect).

### How do I connect ChargeOver to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **ChargeOver by UsefulAPI** and the URL `https://chargeover.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **ChargeOver app subdomain**, **REST API username** and **REST API password**. Then install **ChargeOver by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted ChargeOver MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **ChargeOver app subdomain**, **REST API username** and **REST API password**. See [Before you connect](https://usefulapi.io/chargeover/#setup) for where to find them.

### Do I put my ChargeOver key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **ChargeOver app subdomain**, **REST API username** and **REST API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my ChargeOver credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the ChargeOver API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in ChargeOver.

### Can the AI change my ChargeOver data?

Yes, if you approve it. 5 of the 25 ChargeOver tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`chargeover_usage_status` is free). They do not change the limits of the ChargeOver API, which still apply. Each subscription covers this ChargeOver server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `chargeover_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `chargeover_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `chargeover_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a ChargeOver tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `chargeover_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [ChargeOver MCP server page](https://usefulapi.io/chargeover/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
