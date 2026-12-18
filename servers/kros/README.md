# KROS Fakturácia MCP server

> Read invoices, payments and expenses; create and send invoices in KROS Fakturácia. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by KROS Fakturácia).

- Server URL: https://kros.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kros/

## Connect KROS Fakturácia to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name KROS Fakturácia by UsefulAPI, URL https://kros.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=KROS%20Faktur%C3%A1cia%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkros.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kros https://kros.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kros@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'KROS Fakturácia by UsefulAPI' https://kros.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kros --url https://kros.usefulapi.io/mcp`, then `codex mcp login kros`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name KROS Fakturácia by UsefulAPI, URL https://kros.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name KROS Fakturácia by UsefulAPI, URL https://kros.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kros.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **KROS API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in KROS Fakturácia (or KROS Sklad) → **Settings → API prepojenia** → add a connection and copy the token. KROS shows the token once. Your token is used only to call the KROS API on your behalf; it is never shown to anyone.

## Example requests

- Which customers still owe us money, and how many days overdue is each one?
- List the invoices we issued in November that are not paid yet.
- Create an invoice for Acme s.r.o. for 2 hours of consulting at 80 EUR plus VAT, not sent yet.
- Send invoice 2026-0412 to the customer's e-mail address.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this KROS Fakturácia server only.

## Tools (19)

### Read only (13)

- `kros_check_connection`: Check the KROS connection. Check that the KROS token works and the connection is alive.
- `kros_list_invoices`: List invoices. List issued invoices, optionally by issue date, payment status, due status, external id or order number. Each invoice has its id, number, partner, totals, payment status and sum still to pay.
- `kros_get_invoice`: Get an invoice. Get one invoice by id: items, VAT breakdown, payments, partner, status and the public digital document link.
- `kros_list_proforma_invoices`: List proforma invoices. List proforma invoices (advance payment requests), optionally by issue date, order number or payment status.
- `kros_get_proforma_invoice`: Get a proforma invoice. Get one proforma invoice by id.
- `kros_list_expenses`: List expenses. List received expense documents (supplier invoices and other expense documents), optionally by issue or due date and payment status.
- `kros_get_expense`: Get an expense. Get one expense document by its id (a GUID from kros\_list\_expenses).
- `kros_list_payments`: List bank payments. List payment transactions booked to a bank or cash account (not payments added only to a document), optionally by date, account id or IBAN.
- `kros_list_bank_accounts`: List bank and cash accounts. List the active bank and cash accounts of the company, with their ids for payment filters.
- `kros_list_catalog_items`: List catalogue items. List catalogue (product and service) items, optionally by item code, name or e-shop flag.
- `kros_list_warehouses`: List warehouses. List the warehouses of the company (KROS Sklad).
- `kros_list_numbering_sequences`: List numbering sequences. List the document numbering sequences (číselné rady) of the company. Use the code in kros\_create\_invoice.
- `kros_invoice_aging_report`: Receivables aging report. Report: what customers still owe today on invoices issued in a date range (at most 366 days). Amounts are the balances today. Days overdue count from the due date to today, in buckets: not due, 1-30, 31-60, 61+, and no due date. Per customer (IČO or DIČ when known) and currency, most overdue first. Credit notes and advance invoices are not counted. Reads up to 3,000 invoices; complete is false when more exist or the list changed during the read. Built from KROS GET /api/invoices. Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.

### Changes data (2)

- `kros_create_invoice`: Create an invoice. Create one issued invoice in KROS Fakturácia. It is NOT sent to the customer (use kros\_send\_invoice for that). KROS accepts the invoice and processes it later: the answer is only 'accepted' with a requestId, and the final result arrives by KROS webhook. Do not treat an accepted answer as a created invoice.
- `kros_send_invoice`: Send an invoice to a customer. E-mail an issued invoice to one recipient with a link to the document (an eFaktúra also goes through PEPPOL). The e-mail cannot be taken back. Leave the recipient out to use the partner e-mail on the invoice. KROS answers 202 and the outcome arrives by webhook.

### Your UsefulAPI plan (4)

- `kros_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kros_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the KROS Fakturácia tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kros_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for KROS Fakturácia (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kros_cancel_subscription`: Cancel the paid plan. Cancel every paid KROS Fakturácia subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kros\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with KROS Fakturácia in Claude or ChatGPT?

Chase customers who owe money. Review issued invoices and bank payments. Check received expenses and proforma invoices. Create an invoice that is not sent yet. E-mail an issued invoice to the customer. See [what you can do](https://usefulapi.io/kros/#uses) for the details.

### Is this an official KROS Fakturácia product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by KROS Fakturácia. The server calls the KROS Fakturácia API with your own KROS Fakturácia access, so it sees only the data that your account can see.

### How do I connect KROS Fakturácia to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **KROS Fakturácia by UsefulAPI** and the URL `https://kros.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **KROS API token**. Then turn on **KROS Fakturácia by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kros https://kros.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kros/#connect).

### How do I connect KROS Fakturácia to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **KROS Fakturácia by UsefulAPI** and the URL `https://kros.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **KROS API token**. Then install **KROS Fakturácia by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted KROS Fakturácia MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **KROS API token**. See [Before you connect](https://usefulapi.io/kros/#setup) for where to find it.

### Do I put my KROS Fakturácia key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **KROS API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my KROS Fakturácia credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the KROS Fakturácia API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in KROS Fakturácia.

### Can the AI change my KROS Fakturácia data?

Yes, if you approve it. 2 of the 15 KROS Fakturácia tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kros_usage_status` is free). They do not change the limits of the KROS Fakturácia API, which still apply. Each subscription covers this KROS Fakturácia server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kros_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kros_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kros_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a KROS Fakturácia tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kros_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [KROS Fakturácia MCP server page](https://usefulapi.io/kros/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
