# Invoiced MCP server

> Read Invoiced customers, invoices, payments, subscriptions; create customers, draft invoices, notes. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Invoiced).

- Server URL: https://invoiced.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/invoiced/

## Connect Invoiced to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Invoiced by UsefulAPI, URL https://invoiced.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Invoiced%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finvoiced.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http invoiced https://invoiced.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install invoiced@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Invoiced by UsefulAPI' https://invoiced.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add invoiced --url https://invoiced.usefulapi.io/mcp`, then `codex mcp login invoiced`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Invoiced by UsefulAPI, URL https://invoiced.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Invoiced by UsefulAPI, URL https://invoiced.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://invoiced.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Invoiced API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Invoiced go to **Settings → Developers → API Keys** and create a key (one key per application is recommended). Choose **Production** for your live account or **Sandbox** for sandbox.invoiced.com. Your key is used only to call the Invoiced API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are past due, and how much does each customer owe?
- What is Acme Ltd's current outstanding balance?
- List the payments we received this month.
- Add a note to Acme Ltd saying they promised to pay on Friday.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Invoiced server only.

## Tools (31)

### Read only (23)

- `invoiced_list_customers`: List customers. List customers (accounts receivable debtors): name, number, email, payment terms, currency, autopay and chasing settings, owner. Filter by open balance, saved payment method, update time or any exact-match column.
- `invoiced_get_customer`: Get customer. One customer by id: contact details, address, terms, currency, autopay, chasing cadence, credit hold/limit, parent customer, metadata.
- `invoiced_get_customer_balance`: Get customer balance. A customer's current balance: total outstanding, past due, and available credit, in the customer's currency (or `currency`).
- `invoiced_list_contacts`: List customer contacts. List the contacts of one customer: name, title, email, phone, whether primary (copied on communications) and SMS-enabled.
- `invoiced_list_invoices`: List invoices. List invoices with number, customer, status (draft, not\_sent, sent, viewed, past\_due, pending, paid, voided), dates, totals, balance and line items. Filter by customer, paid flag, invoice date range, update time or any exact-match column.
- `invoiced_get_invoice`: Get invoice. One invoice by id: status, dates, payment terms, totals, balance, line items, discounts, taxes, ship-to, payment and PDF links. `expand` replaces ids with full objects (e.g. customer).
- `invoiced_get_invoice_payment_plan`: Get invoice payment plan. The payment plan (installments with dates, amounts and balances, and approval status) attached to an invoice. Errors with 404 when the invoice has none.
- `invoiced_list_payments`: List payments. List payments received: customer, date, amount, unapplied balance, method (check, wire, ACH, card, ...), reference, whether matched or voided. Read only.
- `invoiced_get_payment`: Get payment. One payment by id, including which invoices and credit notes it was applied to (`applied_to`).
- `invoiced_list_credit_notes`: List credit notes. List credit notes: customer, status (draft, open, paid, closed, voided), totals, remaining balance, line items.
- `invoiced_get_credit_note`: Get credit note. One credit note by id with line items, totals and balance.
- `invoiced_list_estimates`: List estimates. List estimates (quotes): customer, status (draft, not\_sent, sent, approved, invoiced, declined, voided), expiration date, deposit, totals, resulting invoice.
- `invoiced_get_estimate`: Get estimate. One estimate by id with line items, totals, deposit and approval state.
- `invoiced_list_items`: List catalog items. List the item catalog (products and services): id, name, currency, unit cost, type, taxable. Use item ids as `catalog_item` when creating a draft invoice.
- `invoiced_get_item`: Get catalog item. One catalog item by its id (a string such as "delivery").
- `invoiced_list_tax_rates`: List tax rates. List tax rates: id, name, value, whether a percentage, whether inclusive, currency.
- `invoiced_list_plans`: List subscription plans. List subscription plans: id, name, currency, amount, pricing mode, billing interval, tiers.
- `invoiced_get_plan`: Get subscription plan. One subscription plan by its id (a string).
- `invoiced_list_subscriptions`: List subscriptions. List recurring subscriptions: customer, plan, quantity, billing period, status (not\_started, active, past\_due, finished, canceled), recurring total and MRR, contract renewal.
- `invoiced_get_subscription`: Get subscription. One subscription by id with plan, add-ons, billing period, contract terms, recurring total and MRR.
- `invoiced_list_notes`: List notes. List collection notes, newest first, for one customer or one invoice (give exactly one), or all notes when neither is given.
- `invoiced_list_tasks`: List tasks. List collection tasks (call, letter, email, review): name, action, customer, assignee, due date, whether complete.
- `invoiced_list_events`: List events. The activity feed, newest first: event type (such as invoice.paid, customer.created), time, the object it concerns and who did it. Optionally only the events of one object.

### Changes data (4)

- `invoiced_create_customer`: Create customer. WRITE: create a customer in Invoiced. Nothing is sent to anyone and no money moves. Name is required; Invoiced generates the customer number unless given.
- `invoiced_create_draft_invoice`: Create draft invoice. WRITE: create a DRAFT invoice for a customer. It is always created as a draft: it is not issued, not emailed, not charged and cannot trigger AutoPay until a person finalizes it in Invoiced. At least one line item is required. POST /invoices with draft=true.
- `invoiced_add_note`: Add note. WRITE: add an internal note to a customer or an invoice (give exactly one). Notes are internal; nothing is sent.
- `invoiced_create_task`: Create task. WRITE: create a collection task for a customer (a reminder to call, write, email or review). Nothing is sent to the customer.

### Your UsefulAPI plan (4)

- `invoiced_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `invoiced_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Invoiced tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `invoiced_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Invoiced (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `invoiced_cancel_subscription`: Cancel the paid plan. Cancel every paid Invoiced subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run invoiced\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Invoiced in Claude or ChatGPT?

Find past-due invoices and what each customer owes. Check one customer's balance and contacts. Review the payments you received. Review subscriptions and plans. Create a customer or a draft invoice. Add a collection note or task. See [what you can do](https://usefulapi.io/invoiced/#uses) for the details.

### Is this an official Invoiced product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Invoiced. The server calls the Invoiced API with your own Invoiced access, so it sees only the data that your account can see.

### How do I connect Invoiced to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Invoiced by UsefulAPI** and the URL `https://invoiced.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Invoiced API key** and **Environment**. Then turn on **Invoiced by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http invoiced https://invoiced.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/invoiced/#connect).

### How do I connect Invoiced to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Invoiced by UsefulAPI** and the URL `https://invoiced.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Invoiced API key** and **Environment**. Then install **Invoiced by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Invoiced MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Invoiced API key** and **Environment**. See [Before you connect](https://usefulapi.io/invoiced/#setup) for where to find them.

### Do I put my Invoiced key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Invoiced API key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Invoiced credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Invoiced API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Invoiced.

### Can the AI change my Invoiced data?

Yes, if you approve it. 4 of the 27 Invoiced tools can create or change data. The other 23 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`invoiced_usage_status` is free). They do not change the limits of the Invoiced API, which still apply. Each subscription covers this Invoiced server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `invoiced_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `invoiced_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `invoiced_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Invoiced tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `invoiced_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Invoiced MCP server page](https://usefulapi.io/invoiced/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
