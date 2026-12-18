# Scrada MCP server

> Read journals, cash books and Peppol documents; record payments in Scrada. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Scrada).

- Server URL: https://scrada.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/scrada/

## Connect Scrada to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Scrada by UsefulAPI, URL https://scrada.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Scrada%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fscrada.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http scrada https://scrada.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install scrada@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Scrada by UsefulAPI' https://scrada.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add scrada --url https://scrada.usefulapi.io/mcp`, then `codex mcp login scrada`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Scrada by UsefulAPI, URL https://scrada.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Scrada by UsefulAPI, URL https://scrada.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://scrada.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Scrada company ID**, **Scrada API key** and **Scrada API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Create the key in Scrada's web client → **Settings → API Keys**. The company ID is the GUID of the company that owns the key. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List the journals of our company and show their settings.
- Show all journal lines booked in March 2026, with their amounts.
- Which inbound Peppol invoices are still waiting for confirmation?
- Look up the Peppol participant 0208:0793904121 and show its details.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Scrada server only.

## Tools (24)

### Read only (18)

- `scrada_get_company`: Get company. Get the Scrada company that the API key belongs to: name, active flag and settings.
- `scrada_list_journals`: List journals. List all journals (daily receipts books) of the company, with their settings.
- `scrada_get_journal`: Get journal. Get one journal by its ID.
- `scrada_list_journal_lines`: List journal lines. List the booked lines of a journal, from every source, sorted by marker. Returns \_\_next and \_\_marker: keep calling with afterMarker until \_\_next is null. Use fromDate and tillDate (yyyy-mm-dd) to limit the period.
- `scrada_list_payment_methods`: List payment methods. List the payment methods that belong to one journal.
- `scrada_list_vat_categories`: List VAT categories. List the VAT categories that belong to one journal.
- `scrada_list_vat_periods`: List VAT periods. List all VAT periods of the company.
- `scrada_list_cash_books`: List cash books. List all cash books (bank accounts and cash registers) of the company.
- `scrada_get_cash_book`: Get cash book. Get one cash book by its ID.
- `scrada_list_transaction_types`: List transaction types. List the transaction types (booking categories) of one cash book.
- `scrada_list_sales_invoice_journals`: List sales invoice journals. List all sales invoice journals of the company, including inactive ones.
- `scrada_get_sales_invoice_journal`: Get sales invoice journal. Get one sales invoice journal by its ID.
- `scrada_get_sales_invoice_send_status`: Get sales invoice send status. Get the send status of a sales invoice that was created through the API.
- `scrada_list_pos_receipts`: List POS receipts. List POS receipts of the company, sorted by marker. Returns \_\_next and \_\_marker: keep calling with afterMarker until \_\_next is null. A receipt can reappear when it changes, so match on receiptID.
- `scrada_peppol_lookup`: Look up a Peppol participant. Search the Peppol network for a participant. The id has two parts joined by a colon: the scheme code and the value, for example 0208:0793904121 (0208 is the Belgian enterprise number scheme).
- `scrada_list_unconfirmed_peppol_documents`: List unconfirmed Peppol documents. List inbound Peppol documents that are not confirmed yet (metadata only, up to 100 per call). Confirmed documents leave the list, so confirm each processed document to see the next ones.
- `scrada_get_peppol_inbound_document`: Get Peppol inbound document. Get one inbound Peppol document as UBL/XML (returned as text).
- `scrada_get_peppol_outbound_status`: Get Peppol outbound document status. Get the status and delivery information of an outbound Peppol document.

### Changes data (2)

- `scrada_add_sales_invoice_payment`: Add sales invoice payment. Record a payment on an existing final sales invoice. It updates the invoice payment status but is not booked to a journal or cash book. Not safe to repeat: each call adds another payment. A positive amount settles the invoice; a negative amount reverses a settlement.
- `scrada_confirm_peppol_inbound_document`: Confirm Peppol inbound document. Mark an inbound Peppol document as processed, so it leaves the unconfirmed list. Confirming it again is expected to change nothing.

### Your UsefulAPI plan (4)

- `scrada_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `scrada_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Scrada tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `scrada_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Scrada (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `scrada_cancel_subscription`: Cancel the paid plan. Cancel every paid Scrada subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run scrada\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Scrada in Claude or ChatGPT?

Read the booked journal lines of a period. Check the cash books and VAT periods. Look up a Peppol participant and a delivery status. Work through unconfirmed inbound Peppol invoices. Record a payment on a sales invoice. See [what you can do](https://usefulapi.io/scrada/#uses) for the details.

### Is this an official Scrada product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Scrada. The server calls the Scrada API with your own Scrada access, so it sees only the data that your account can see.

### How do I connect Scrada to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Scrada by UsefulAPI** and the URL `https://scrada.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Scrada company ID**, **Scrada API key** and **Scrada API password**. Then turn on **Scrada by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http scrada https://scrada.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/scrada/#connect).

### How do I connect Scrada to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Scrada by UsefulAPI** and the URL `https://scrada.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Scrada company ID**, **Scrada API key** and **Scrada API password**. Then install **Scrada by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Scrada MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Scrada company ID**, **Scrada API key** and **Scrada API password**. See [Before you connect](https://usefulapi.io/scrada/#setup) for where to find them.

### Do I put my Scrada key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Scrada company ID**, **Scrada API key** and **Scrada API password**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Scrada credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Scrada API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Scrada.

### Can the AI change my Scrada data?

Yes, if you approve it. 2 of the 20 Scrada tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`scrada_usage_status` is free). They do not change the limits of the Scrada API, which still apply. Each subscription covers this Scrada server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `scrada_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `scrada_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `scrada_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Scrada tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `scrada_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Scrada MCP server page](https://usefulapi.io/scrada/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
