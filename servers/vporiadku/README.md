# Vporiadku MCP server

> Read invoices, clients and payments; create, issue and send invoices in Vporiadku. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Vporiadku).

- Server URL: https://vporiadku.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/vporiadku/

## Connect Vporiadku to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Vporiadku by UsefulAPI, URL https://vporiadku.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Vporiadku%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fvporiadku.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http vporiadku https://vporiadku.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install vporiadku@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Vporiadku by UsefulAPI' https://vporiadku.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add vporiadku --url https://vporiadku.usefulapi.io/mcp`, then `codex mcp login vporiadku`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Vporiadku by UsefulAPI, URL https://vporiadku.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Vporiadku by UsefulAPI, URL https://vporiadku.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://vporiadku.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Vporiadku account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads and changes invoices, clients, catalogue items, payments and expenses in the company you choose, within the scopes you approve. Only the workspace owner or an admin can approve, and the workspace needs the Firma module. You can disconnect it any time in Vporiadku → Settings → API → Connected apps.

## Example requests

- Which invoices are overdue, and for which clients?
- Create a draft invoice for client Novák s.r.o. with two lines for consulting, due in 14 days.
- Record a bank payment of 1,200 EUR on invoice 2026-0142 dated today.
- Which supplier payments are due this week?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Vporiadku server only.

## Tools (31)

### Read only (16)

- `vporiadku_list_invoices`: List invoices. List invoices and other documents (invoice, proforma, advance, quote, …) with filters. Dates are YYYY-MM-DD. Returns { data, total, page, limit }.
- `vporiadku_get_invoice`: Get an invoice. Get one invoice or document with its lines, VAT, totals, amount due and bank details.
- `vporiadku_list_invoice_payments`: List invoice payments. List the payments recorded against one invoice.
- `vporiadku_list_clients`: List clients. List clients (the client directory) with search by name, IČO, DIČ or e-mail.
- `vporiadku_get_client`: Get a client. Get one client with its address, IČO, DIČ and contacts.
- `vporiadku_list_items`: List catalogue items. List items and services of the catalogue (Profi plan).
- `vporiadku_get_item`: Get a catalogue item. Get one catalogue item with its price, VAT rate and unit.
- `vporiadku_list_expenses`: List expenses. List received documents (expenses) with filters for status, category, period and changes. Profi plan.
- `vporiadku_get_expense`: Get an expense. Get one received document (expense) with its lines, VAT breakdown and payment details.
- `vporiadku_list_due_payments`: List supplier payments due. List the supplier payments that are due up to a date.
- `vporiadku_list_payment_orders`: List payment orders. List payment orders (batches of supplier payments).
- `vporiadku_list_received_invoices`: List received e-invoices. List e-invoices received in the inbox. Reading marks nothing as read.
- `vporiadku_get_received_invoice`: Get a received e-invoice. Get one received e-invoice with its lines and VAT breakdown.
- `vporiadku_list_recurring_invoices`: List recurring invoices. List recurring invoice schedules and their latest runs (read-only).
- `vporiadku_list_companies`: List companies. List the companies the workspace issues documents under; the default one is marked.
- `vporiadku_list_bank_accounts`: List bank accounts. List the bank accounts that documents are paid into; the primary one is marked. Use the id as bank\_account\_id when creating an invoice.

### Changes data (11)

- `vporiadku_create_invoice`: Create an invoice draft. Create an invoice or other document with lines and VAT. It is saved as a draft: it is not issued, not sent, and can still change.
- `vporiadku_update_invoice`: Update an invoice. Change fields of an existing document. Only the fields you pass change. Passing items replaces all lines. The API refuses a change it does not allow (for example to a locked document) and says why.
- `vporiadku_issue_invoice`: Issue an invoice. Issue a draft: it becomes an issued document and is locked for edits. An issued document cannot be changed later; the app issues a credit note or a cancellation instead.
- `vporiadku_send_invoice`: Send an invoice by e-mail. E-mail the document to its client. This sends a real e-mail to the customer; it fails if the client has no e-mail address.
- `vporiadku_send_invoice_reminder`: Send a payment reminder. E-mail a payment reminder for an unpaid document to its client. This sends a real e-mail to the customer.
- `vporiadku_record_invoice_payment`: Record a payment. Record a payment received for an invoice. The document status follows the payments.
- `vporiadku_mark_invoice_paid`: Mark an invoice as paid. Mark the whole open amount of an invoice as paid on a date.
- `vporiadku_create_client`: Create a client. Add a client to the directory. The API checks for a duplicate by IČO, DIČ or name unless allow\_duplicate is true.
- `vporiadku_update_client`: Update a client. Change fields of a client. Only the fields you pass change.
- `vporiadku_create_item`: Create a catalogue item. Add an item or service to the catalogue (Profi plan).
- `vporiadku_create_expense`: Record an expense. Record a received document (an expense) from a supplier, with optional lines. Profi plan.

### Your UsefulAPI plan (4)

- `vporiadku_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `vporiadku_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Vporiadku tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `vporiadku_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Vporiadku (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `vporiadku_cancel_subscription`: Cancel the paid plan. Cancel every paid Vporiadku subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run vporiadku\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Vporiadku in Claude or ChatGPT?

Find invoices and check the payments on each one. Draft an invoice for a client. Issue a draft and e-mail it to the client. Record a bank payment on an invoice. Check supplier payments due this week. See [what you can do](https://usefulapi.io/vporiadku/#uses) for the details.

### Is this an official Vporiadku product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Vporiadku. The server calls the Vporiadku API with your own Vporiadku access, so it sees only the data that your account can see.

### How do I connect Vporiadku to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Vporiadku by UsefulAPI** and the URL `https://vporiadku.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Vporiadku** login page: sign in and approve the access. Then turn on **Vporiadku by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http vporiadku https://vporiadku.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/vporiadku/#connect).

### How do I connect Vporiadku to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Vporiadku by UsefulAPI** and the URL `https://vporiadku.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Vporiadku** login page: sign in and approve the access. Then install **Vporiadku by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Vporiadku MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Vporiadku account. You sign in to Vporiadku and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Vporiadku account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Vporiadku credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Vporiadku API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Vporiadku at any time.

### Can the AI change my Vporiadku data?

Yes, if you approve it. 11 of the 27 Vporiadku tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`vporiadku_usage_status` is free). They do not change the limits of the Vporiadku API, which still apply. Each subscription covers this Vporiadku server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `vporiadku_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `vporiadku_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `vporiadku_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Vporiadku tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `vporiadku_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Vporiadku MCP server page](https://usefulapi.io/vporiadku/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
