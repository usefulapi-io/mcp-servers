# Kvittia MCP server

> Read receipts, invoices and bank lines; upload and update receipts in Kvittia. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Kvittia).

- Server URL: https://kvittia.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/kvittia/

## Connect Kvittia to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Kvittia by UsefulAPI, URL https://kvittia.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Kvittia%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fkvittia.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http kvittia https://kvittia.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install kvittia@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Kvittia by UsefulAPI' https://kvittia.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add kvittia --url https://kvittia.usefulapi.io/mcp`, then `codex mcp login kvittia`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Kvittia by UsefulAPI, URL https://kvittia.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Kvittia by UsefulAPI, URL https://kvittia.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://kvittia.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kvittia API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create it in Kvittia under **Inställningar → API → Skapa nyckel**. Choose **Läsa** for read-only tools, or **Läsa och skriva** to upload and change receipts. The key is used only to call the Kvittia API on your behalf. It is tied to one company and stops working if its creator is no longer a company admin.

## Example requests

- Which receipts from last week are still new and not booked?
- List supplier invoices that are approved but not yet paid.
- Which bank transactions have no receipt or invoice attached?
- Look up the risk analysis for the company with org number 556677-8899.
- Mark receipt 9b2f6c1e as booked.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Kvittia server only.

## Tools (18)

### Read only (12)

- `kvittia_get_company`: Get the company. Get the Kvittia company behind the API key: name, org number, plan (paket), the services in the plan, and the key's name and permission. Good first call.
- `kvittia_list_references`: List reference values. List the allowed categories, VAT rates, payment methods and statuses for receipts. Use these exact values when you upload or change a receipt.
- `kvittia_list_receipts`: List receipts. List the company's receipts, newest first, with amount, VAT, category, account and status. Filter by date, status, category or text. Use uppdaterad\_efter to sync changes.
- `kvittia_get_receipt`: Get a receipt. Get one receipt: store, date, amount, VAT, net, category, account, status, uploader and the matched bank transaction.
- `kvittia_list_suppliers`: List suppliers. Search the supplier register by name or organisation number. Returns bank and payment details.
- `kvittia_list_supplier_invoices`: List supplier invoices. List supplier invoices with approval status (granska, godkand, betald) and payment status. Needs the supplier-invoices service.
- `kvittia_get_supplier_invoice`: Get a supplier invoice. Get one supplier invoice: invoice number, OCR, dates, amount, VAT, bank details, status and category. Needs the supplier-invoices service.
- `kvittia_list_customer_invoices`: List customer invoices. List customer invoices from the connected invoicing system, with whether each is paid (matched to a deposit). Needs the customer-invoices service.
- `kvittia_list_bank_transactions`: List bank transactions. List bank statement lines and the receipt or invoice each one is matched to. matched=false returns lines with no supporting document. Needs the bank reconciliation service.
- `kvittia_list_invoices`: List invoices. List invoices and credit notes created in Kvittia: status, customer, dates, amount and due status. Personal numbers are never returned. Needs the invoicing service.
- `kvittia_get_invoice`: Get an invoice. Get one invoice by id or invoice number: customer, lines, VAT, totals, payment status and the PDF link. Needs the invoicing service.
- `kvittia_lookup_company`: Look up a company. Look up ONE Swedish company by organisation number: registration, SNI codes, latest financial figures and Kvittia's risk analysis. Single lookups only; no bulk lists. Needs the company-search service.

### Changes data (2)

- `kvittia_upload_receipt`: Upload a receipt. Upload a receipt file (JPG, PNG, WebP or PDF, up to 10 MB). Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. By default Kvittia reads store, date, amount, VAT and category from the file. Set las\_av=false and give the fields yourself to skip reading. A duplicate returns HTTP 409 with the existing id.
- `kvittia_update_receipt`: Update a receipt. Change a receipt's status (ny, bokford = booked, avvisad = rejected), category, account, payment method or note. Give at least one field. Mark a receipt bokford after it is booked in the accounting system.

### Your UsefulAPI plan (4)

- `kvittia_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `kvittia_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Kvittia tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `kvittia_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Kvittia (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `kvittia_cancel_subscription`: Cancel the paid plan. Cancel every paid Kvittia subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run kvittia\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Kvittia in Claude or ChatGPT?

Find receipts that are new or not booked. Review supplier invoices waiting for payment. Find bank lines with no receipt or invoice. Check a Swedish company by organisation number. Upload a receipt and mark it booked. See [what you can do](https://usefulapi.io/kvittia/#uses) for the details.

### Is this an official Kvittia product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Kvittia. The server calls the Kvittia API with your own Kvittia access, so it sees only the data that your account can see.

### How do I connect Kvittia to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Kvittia by UsefulAPI** and the URL `https://kvittia.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Kvittia API key**. Then turn on **Kvittia by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http kvittia https://kvittia.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/kvittia/#connect).

### How do I connect Kvittia to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Kvittia by UsefulAPI** and the URL `https://kvittia.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Kvittia API key**. Then install **Kvittia by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Kvittia MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Kvittia API key**. See [Before you connect](https://usefulapi.io/kvittia/#setup) for where to find it.

### Do I put my Kvittia key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Kvittia API key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Kvittia credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Kvittia API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Kvittia.

### Can the AI change my Kvittia data?

Yes, if you approve it. 2 of the 14 Kvittia tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`kvittia_usage_status` is free). They do not change the limits of the Kvittia API, which still apply. Each subscription covers this Kvittia server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `kvittia_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `kvittia_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `kvittia_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Kvittia tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `kvittia_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Kvittia MCP server page](https://usefulapi.io/kvittia/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
