# Invoice Ninja MCP server

> Manage Invoice Ninja clients, invoices, quotes, expenses, tasks and projects. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Invoice Ninja).

- Server URL: https://invoice-ninja.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/invoice-ninja/

## Connect Invoice Ninja to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Invoice Ninja by UsefulAPI, URL https://invoice-ninja.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Invoice%20Ninja%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Finvoice-ninja.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http invoice-ninja https://invoice-ninja.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install invoice-ninja@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Invoice Ninja by UsefulAPI' https://invoice-ninja.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add invoice-ninja --url https://invoice-ninja.usefulapi.io/mcp`, then `codex mcp login invoice-ninja`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Invoice Ninja by UsefulAPI, URL https://invoice-ninja.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Invoice Ninja by UsefulAPI, URL https://invoice-ninja.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://invoice-ninja.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Invoice Ninja API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create a token in Invoice Ninja → **Settings → Account Management → Integrations → API tokens**. On hosted invoicing.co the API needs the Pro or Enterprise plan. Leave the instance URL blank for hosted invoicing.co; for a self-hosted install enter its public `https://` address. Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are overdue and how much does each client owe?
- Show my 25 newest payments with their amounts and payment dates.
- List my open quotes and which clients they are for.
- Create a draft invoice for Acme Ltd for 10 hours of consulting.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Invoice Ninja server only.

## Tools (28)

### Read only (13)

- `invoiceninja_list_clients`: List clients. List clients with balances and contacts, optionally searched by name, email or number.
- `invoiceninja_get_client`: Get one client. Fetch one client by id, with contacts, address, balance and paid-to-date.
- `invoiceninja_list_invoices`: List invoices. List invoices, filterable by client and payment status (paid / unpaid / overdue). status\_id on each invoice: 1 draft, 2 sent, 3 partial, 4 paid, 5 cancelled, 6 reversed.
- `invoiceninja_get_invoice`: Get one invoice. Fetch one invoice by id — line items, totals, balance, dates, status and invitations.
- `invoiceninja_list_quotes`: List quotes. List quotes (estimates), filterable by client and quote status.
- `invoiceninja_get_quote`: Get one quote. Fetch one quote by id — line items, totals, status and the invoice it was converted to (invoice\_id), if any.
- `invoiceninja_list_products`: List products. List products / services in the catalog with price, cost and default taxes.
- `invoiceninja_list_payments`: List payments. List payments received, with amount, date, refunded/applied totals and the invoices each was applied to (paymentables). Read-only: this server never records or refunds payments.
- `invoiceninja_list_expenses`: List expenses. List expenses, filterable by client and invoicing/payment state.
- `invoiceninja_list_vendors`: List vendors. List vendors (suppliers) with contacts and address.
- `invoiceninja_list_tasks`: List tasks. List tasks / time entries with their time\_log, duration, rate and linked client, project and invoice.
- `invoiceninja_list_projects`: List projects. List projects with client, budgeted hours, task rate, current hours and due date.
- `invoiceninja_list_recurring_invoices`: List recurring invoices. List recurring invoice schedules with frequency, next send date and remaining cycles. Read-only.

### Changes data (11)

- `invoiceninja_create_client`: Create a client. Create a client, optionally with contacts. Give at least a name or one contact.
- `invoiceninja_update_client`: Update a client. Update a client's details; only the fields you pass change. Passing contacts replaces the contact list.
- `invoiceninja_create_invoice`: Create an invoice. Create a DRAFT invoice for a client. It is not sent or emailed — use invoiceninja\_mark\_invoice\_sent or invoiceninja\_email\_invoice afterwards.
- `invoiceninja_update_invoice`: Update an invoice. Edit an invoice; only the fields you pass change, but line\_items (if passed) replace every existing line. Does not send anything.
- `invoiceninja_mark_invoice_sent`: Mark an invoice sent. Mark a draft invoice as sent WITHOUT emailing it. This moves it out of draft and adds its amount to the client's balance.
- `invoiceninja_email_invoice`: Email an invoice to the client. OUTWARD-FACING: sends a real email with the invoice to the client's invited contacts, and marks the invoice sent. Cannot be unsent — confirm with the user first. Invoice Ninja: POST /api/v1/invoices/bulk with action=email.
- `invoiceninja_create_quote`: Create a quote. Create a DRAFT quote (estimate) for a client. Nothing is emailed.
- `invoiceninja_convert_quote_to_invoice`: Convert a quote to an invoice. Convert a quote into a new invoice (the quote is marked converted and links to it). Returns the new invoice.
- `invoiceninja_create_expense`: Create an expense. Log an expense, optionally tied to a vendor, client or project and flagged to be re-invoiced.
- `invoiceninja_create_task`: Create a task / log time. Create a task, optionally with logged time entries, for a client or project.
- `invoiceninja_create_project`: Create a project. Create a project for a client, with an optional hourly task rate, budget and due date.

### Your UsefulAPI plan (4)

- `invoiceninja_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `invoiceninja_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Invoice Ninja tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `invoiceninja_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Invoice Ninja (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `invoiceninja_cancel_subscription`: Cancel the paid plan. Cancel every paid Invoice Ninja subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run invoiceninja\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Invoice Ninja in Claude or ChatGPT?

Find overdue invoices and what each client owes. Review payments, quotes and recurring invoices. Create a draft invoice or quote for a client. Send an invoice or convert a quote to an invoice. Track time, expenses and projects. Log time, an expense or a new project. See [what you can do](https://usefulapi.io/invoice-ninja/#uses) for the details.

### Is this an official Invoice Ninja product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Invoice Ninja. The server calls the Invoice Ninja API with your own Invoice Ninja access, so it sees only the data that your account can see.

### How do I connect Invoice Ninja to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Invoice Ninja by UsefulAPI** and the URL `https://invoice-ninja.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Invoice Ninja API token**. Then turn on **Invoice Ninja by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http invoice-ninja https://invoice-ninja.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/invoice-ninja/#connect).

### How do I connect Invoice Ninja to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Invoice Ninja by UsefulAPI** and the URL `https://invoice-ninja.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Invoice Ninja API token**. Then install **Invoice Ninja by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Invoice Ninja MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Invoice Ninja API token**. See [Before you connect](https://usefulapi.io/invoice-ninja/#setup) for where to find it.

### Do I put my Invoice Ninja key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Invoice Ninja API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Invoice Ninja credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Invoice Ninja API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Invoice Ninja.

### Can the AI change my Invoice Ninja data?

Yes, if you approve it. 11 of the 24 Invoice Ninja tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`invoiceninja_usage_status` is free). They do not change the limits of the Invoice Ninja API, which still apply. Each subscription covers this Invoice Ninja server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `invoiceninja_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `invoiceninja_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `invoiceninja_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Invoice Ninja tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `invoiceninja_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Invoice Ninja MCP server page](https://usefulapi.io/invoice-ninja/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
