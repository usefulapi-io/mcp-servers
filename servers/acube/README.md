# A-Cube MCP server

> Read Italian invoices, receipts and SDI notices; validate, prepare and submit agreed drafts. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by A-Cube).

- Server URL: https://acube.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/acube/

## Connect A-Cube to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name A-Cube by UsefulAPI, URL https://acube.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=A-Cube%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Facube.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http acube https://acube.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install acube@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'A-Cube by UsefulAPI' https://acube.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add acube --url https://acube.usefulapi.io/mcp`, then `codex mcp login acube`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name A-Cube by UsefulAPI, URL https://acube.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name A-Cube by UsefulAPI, URL https://acube.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://acube.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **A-Cube account email**, **A-Cube account password** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use your authorized A-Cube API account and choose sandbox or production. Production Italy API access must already be enabled and permit this hosted connection under your vendor contract; vendor charges are separate. Your password is sent to A-Cube only for this login and is not stored. We retain only the encrypted vendor JWT, valid for up to24hours; reconnect when it expires or is revoked. Requested fiscal invoices, tax identifiers and receipts reach your connected AI client/provider. Connect only data you are authorized to process there. Production draft submission is a legal act and may be billed; it requires explicit confirmation. A-Cube acceptance does not prove SDI delivery: inspect invoice notifications. No operation is automatically replayed; check A-Cube after an uncertain write. Disconnect UsefulAPI to stop this connection; an issued JWT may remain valid until vendor expiry or revocation.

## Example requests

- Which invoices did we send in September, and have the SDI delivery receipts arrived?
- Show the SDI notifications of invoice number 2026/118: was it delivered or rejected?
- List my draft invoices and show me the oldest one before I send it.
- Check whether the VAT number 12345678901 is valid and look up the company.

## Pricing

- Free: $0 per A-Cube account, 50 tool calls / month
- Pro: $15/mo · $150/yr per A-Cube account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per A-Cube account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per A-Cube account, 1,000,000 tool calls / month

Each paid plan covers this A-Cube server only.

## Tools (28)

### Read only (21)

- `acube_list_invoices`: List invoices. Sent and received Italian e-invoices (SDI) of the account: uuid, invoice number and date, document type (TD01...), sender and recipient, amounts, marking and notification status. Filter by date, number, document type, party name or VAT number.
- `acube_get_invoice`: Get an invoice. One invoice by uuid: metadata plus the FatturaPA JSON payload (parties, lines, VAT, payment), or the XML file sent to the SDI.
- `acube_list_invoice_notifications`: List an invoice's SDI notifications. The SDI notifications of one invoice (delivery receipt RC, rejection NS, outcome NE, failed delivery MC, deadline expiry DT...), with their type, date and status: how you tell whether an invoice was delivered or rejected.
- `acube_get_notification`: Get an SDI notification. One SDI notification by uuid, with its payload.
- `acube_get_invoice_stats`: Get invoice statistics. Counters of invoices and notifications for a year (annual; monthly or daily detail only if A-Cube activated it), for the whole account or one fiscal id.
- `acube_list_draft_invoices`: List draft invoices. Draft invoices that were created but not yet sent to the SDI. Same filters as acube\_list\_invoices.
- `acube_get_draft_invoice`: Get a draft invoice. One draft invoice by uuid, with its FatturaPA JSON content.
- `acube_validate_invoice`: Validate an invoice (no save). Checks an invoice against the FatturaPA rules without creating or sending anything; returns the validation result or A-Cube's errors.
- `acube_list_receipts`: List electronic receipts. Electronic commercial receipts (scontrini) with number, date, status, type (sale, void, return) and totals.
- `acube_get_receipt`: Get an electronic receipt. One electronic receipt by uuid: type, status, number, date, total and links to voiding or returned receipts (no line items: use acube\_get\_receipt\_details).
- `acube_get_receipt_details`: Get electronic receipt details. The line items and VAT, discount and taxable totals of one electronic receipt.
- `acube_list_business_registry_configurations`: List business registry configurations. The businesses (fiscal ids) set up on the account, with which services are on: customer invoices, supplier invoices, receipts, signature, legal storage.
- `acube_get_business_registry_configuration`: Get a business registry configuration. One business by fiscal id: name, email, enabled services and its webhook configurations.
- `acube_list_webhooks`: List webhook configurations. The webhooks (events and target URLs) configured on the account. Authentication keys and tokens are never returned.
- `acube_list_numbering_sequences`: List numbering sequences. The invoice numbering sequences (name, year, last number).
- `acube_get_current_numbering_sequence`: Get the current numbering sequence. The sequence now in use for a sequence name. Its number is the LAST number used: the next invoice gets that number plus one.
- `acube_list_jobs`: List background jobs. Background jobs (invoice, report and zip downloads, F24 and daily receipt report downloads) with status ready, started, completed or error.
- `acube_get_job`: Get a background job. One background job by uuid with its status and result.
- `acube_verify_fiscal_id`: Check a fiscal id. Checks whether a codice fiscale or partita IVA is valid.
- `acube_verify_company`: Look up an Italian company. Basic registry data of an Italian company by VAT number (name, address, status), optionally with the split-payment check.
- `acube_get_recipient_code`: Get the SDI recipient code. The account's 7-character SDI recipient code (codice destinatario), the address customers put on invoices they send to you.

### Changes data (3)

- `acube_create_draft_invoice`: Create a draft invoice. WRITE: saves a new invoice as a DRAFT in A-Cube. Nothing is sent to the SDI until acube\_send\_draft\_invoice. Not idempotent: calling it twice creates two drafts. Validate first with acube\_validate\_invoice.
- `acube_send_draft_invoice`: Send a draft invoice to the SDI. WRITE: accepts a draft and transmits it to the Sistema di Interscambio. This is a legal act: a sent e-invoice cannot be recalled (only corrected with a credit note) and may be billed by A-Cube. Without confirm: true it only returns the draft for review. Show the draft to the user and get their explicit OK first.
- `acube_delete_draft_invoice`: Delete a draft invoice. WRITE: permanently deletes a draft invoice (a draft only: a sent invoice answers 409). Without confirm: true it only returns the draft.

### Your UsefulAPI plan (4)

- `acube_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `acube_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the A-Cube tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `acube_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for A-Cube (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `acube_cancel_subscription`: Cancel the paid plan. Cancel every paid A-Cube subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run acube\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with A-Cube in Claude or ChatGPT?

Review invoice delivery. Review electronic receipts. Validate an invoice draft. Prepare an agreed draft. Submit an approved draft. See [what you can do](https://usefulapi.io/acube/#uses) for the details.

### Is this an official A-Cube product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by A-Cube. The server calls the A-Cube API with your own A-Cube access, so it sees only the data that your account can see.

### How do I connect A-Cube to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **A-Cube by UsefulAPI** and the URL `https://acube.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **A-Cube account email**, **A-Cube account password** and **Environment**. Then turn on **A-Cube by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http acube https://acube.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/acube/#connect).

### How do I connect A-Cube to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **A-Cube by UsefulAPI** and the URL `https://acube.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **A-Cube account email**, **A-Cube account password** and **Environment**. Then install **A-Cube by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted A-Cube MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **A-Cube account email**, **A-Cube account password** and **Environment**. See [Before you connect](https://usefulapi.io/acube/#setup) for where to find them.

### Do I put my A-Cube key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **A-Cube account email**, **A-Cube account password** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my A-Cube credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the A-Cube API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in A-Cube.

### Can the AI change my A-Cube data?

Yes, if you approve it. 3 of the 24 A-Cube tools can create or change data. The other 21 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`acube_usage_status` is free). They do not change the limits of the A-Cube API, which still apply. Each subscription covers this A-Cube server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `acube_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `acube_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `acube_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a A-Cube tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `acube_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [A-Cube MCP server page](https://usefulapi.io/acube/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
