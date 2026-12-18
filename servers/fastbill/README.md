# FastBill MCP server

> Read FastBill customers, invoices, estimates, expenses; create customers, invoices, projects. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by FastBill).

- Server URL: https://fastbill.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fastbill/

## Connect FastBill to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name FastBill by UsefulAPI, URL https://fastbill.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=FastBill%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffastbill.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fastbill https://fastbill.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fastbill@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'FastBill by UsefulAPI' https://fastbill.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fastbill --url https://fastbill.usefulapi.io/mcp`, then `codex mcp login fastbill`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name FastBill by UsefulAPI, URL https://fastbill.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name FastBill by UsefulAPI, URL https://fastbill.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fastbill.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FastBill login e-mail address** and **FastBill API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the API key in FastBill under **Einstellungen (Settings) → Integrationen / API**. The e-mail address is the one you log in to FastBill with. FastBill limits API calls per hour by plan (Solo 50, Solo-Plus 100, Pro 500, Premium 1000), so every tool call counts against it. Your key is used only to call the FastBill API on your behalf; it is never shown to anyone.

## Example requests

- Which of my invoices are overdue, and who are the customers?
- Show all invoices for customer Acme GmbH from this year.
- Create a draft invoice for customer 5376 with 10 hours of consulting at 120 EUR plus 19% VAT.
- List my expenses from last month.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this FastBill server only.

## Tools (26)

### Read only (13)

- `fastbill_list_customers`: List customers. List customers (name, address, e-mail, VAT id, payment terms and bank details as stored in FastBill). Filter by search term (organization, name, address, zip, e-mail or tags), customer number, country or city. customer.get.
- `fastbill_get_customer`: Get customer. One customer by FastBill customer id. customer.get with CUSTOMER\_ID.
- `fastbill_list_contacts`: List contacts. List contact persons of customers (name, position, e-mail, phone). Filter by customer, search term or contact id. contact.get.
- `fastbill_list_invoices`: List invoices. List outgoing invoices, drafts and credit notes with totals, state (draft, unpaid, overdue, paid, canceled), dates and line items. Filter by customer, number, type, date ranges (invoice date, due date, paid date, last update). invoice.get.
- `fastbill_get_invoice`: Get invoice. One invoice by FastBill invoice id, with all line items, VAT, payments and the document URL. invoice.get with INVOICE\_ID.
- `fastbill_list_recurring_invoices`: List recurring invoices. List recurring invoice templates (customer, interval data, totals, items). recurring.get.
- `fastbill_list_estimates`: List estimates. List estimates (quotes) with state (a created, b sent, c negotiation, d accepted, e rejected, f invoiced), totals and items. estimate.get.
- `fastbill_list_expenses`: List expenses. List expense entries (supplier, category, net/VAT/gross, dates, document URL). Filter by invoice number or date ranges. expense.get.
- `fastbill_list_revenues`: List revenues. List revenue entries (income booked in FastBill: customer, totals, dates, payments). Takes the same filters as invoices. revenue.get.
- `fastbill_list_articles`: List products. List products and services (article number, type, title, unit price, VAT, unit). article.get.
- `fastbill_list_projects`: List projects. List projects (name, customer, hourly rate, VAT, start/end date). project.get.
- `fastbill_list_time_entries`: List time entries. List work time entries (customer, project, date, minutes, billable minutes, comment, invoice). Without filters FastBill returns the latest entries of the current month. time.get.
- `fastbill_list_templates`: List document templates. List the invoice/estimate templates (template id, name, hash). Use a template id with the create tools. Ids change whenever a template is edited. template.get.

### Changes data (9)

- `fastbill_create_customer`: Create customer. WRITE: create a customer. customer\_type is required; a business needs organization, a consumer needs last\_name. Bank details are not accepted by this tool. FastBill does not check for duplicates, so search with fastbill\_list\_customers first. customer.create.
- `fastbill_update_customer`: Update customer. WRITE: update fields of an existing customer; only the fields you pass change. Bank details are not accepted by this tool. customer.update.
- `fastbill_create_invoice`: Create invoice. WRITE: create an invoice for a customer from line items. FastBill stores it as a draft; it gets its number and becomes final only with fastbill\_complete\_invoice, and it is never sent by this tool. Check the result with fastbill\_get\_invoice. invoice.create.
- `fastbill_complete_invoice`: Finalize invoice. WRITE, NOT REVERSIBLE: turn a draft invoice into a final invoice. FastBill assigns the invoice number and PDF; a final invoice can no longer be edited (it can only be canceled in FastBill). Nothing is sent to the customer. Only call this after the user confirmed the draft. invoice.complete.
- `fastbill_set_invoice_paid`: Mark invoice paid. WRITE: mark a final invoice as paid, with the payment date and method. invoice.setpaid.
- `fastbill_create_estimate`: Create estimate. WRITE: create an estimate (quote) for a customer from line items. It is not sent. estimate.create.
- `fastbill_create_article`: Create product. WRITE: create a product or service (article number, title and unit price are required). article.create.
- `fastbill_create_project`: Create project. WRITE: create a project for a customer (name and customer are required). project.create.
- `fastbill_create_time_entry`: Create time entry. WRITE: book a work time entry on a project (customer, project and start time are required). time.create.

### Your UsefulAPI plan (4)

- `fastbill_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fastbill_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the FastBill tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fastbill_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for FastBill (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fastbill_cancel_subscription`: Cancel the paid plan. Cancel every paid FastBill subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fastbill\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with FastBill in Claude or ChatGPT?

Find overdue invoices and who owes them. Draft an invoice from a job. Finalize a checked draft. Record a payment. Log billable time on a project. Review last month's expenses and revenue. See [what you can do](https://usefulapi.io/fastbill/#uses) for the details.

### Is this an official FastBill product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by FastBill. The server calls the FastBill API with your own FastBill access, so it sees only the data that your account can see.

### How do I connect FastBill to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **FastBill by UsefulAPI** and the URL `https://fastbill.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **FastBill login e-mail address** and **FastBill API key**. Then turn on **FastBill by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fastbill https://fastbill.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fastbill/#connect).

### How do I connect FastBill to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **FastBill by UsefulAPI** and the URL `https://fastbill.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **FastBill login e-mail address** and **FastBill API key**. Then install **FastBill by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted FastBill MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **FastBill login e-mail address** and **FastBill API key**. See [Before you connect](https://usefulapi.io/fastbill/#setup) for where to find them.

### Do I put my FastBill key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **FastBill login e-mail address** and **FastBill API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my FastBill credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the FastBill API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in FastBill.

### Can the AI change my FastBill data?

Yes, if you approve it. 9 of the 22 FastBill tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fastbill_usage_status` is free). They do not change the limits of the FastBill API, which still apply. Each subscription covers this FastBill server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fastbill_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fastbill_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fastbill_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a FastBill tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fastbill_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [FastBill MCP server page](https://usefulapi.io/fastbill/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
