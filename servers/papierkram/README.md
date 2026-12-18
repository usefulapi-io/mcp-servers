# Papierkram MCP server

> Read Papierkram invoices, vouchers, contacts, projects, time; create contacts, time, draft invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Papierkram).

- Server URL: https://papierkram.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/papierkram/

## Connect Papierkram to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Papierkram by UsefulAPI, URL https://papierkram.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Papierkram%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fpapierkram.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http papierkram https://papierkram.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install papierkram@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Papierkram by UsefulAPI' https://papierkram.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add papierkram --url https://papierkram.usefulapi.io/mcp`, then `codex mcp login papierkram`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Papierkram by UsefulAPI, URL https://papierkram.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Papierkram by UsefulAPI, URL https://papierkram.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://papierkram.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Papierkram account** and **Papierkram API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

The account is the first part of your Papierkram address (`https://**yourcompany**.papierkram.de`). Create the token in Papierkram under **Einstellungen → API** (the API is a beta feature of the plans M and L). Every API call uses up credits of your monthly quota. Your token is used only to call the Papierkram API on your behalf; it is never shown to anyone.

## Example requests

- Which of my invoices are still unpaid, and for how much?
- Show my expense vouchers from last quarter for supplier Hetzner.
- How many hours did I track on project Website Relaunch this month and are they billed?
- Create a draft invoice for customer Mustermann GmbH for 8 hours of consulting at 120 EUR net.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per account, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per account, 100,000 tool calls / month
- Max: $95/mo · $950/yr per account, 1,000,000 tool calls / month

Each paid plan covers this Papierkram server only.

## Tools (48)

### Read only (27)

- `papierkram_get_info`: Get account info. Read the API version and the account's custom invoice templates (ids usable as custom\_template\_id when creating an invoice).
- `papierkram_list_companies`: List companies. List contacts (companies: customers and suppliers) with address, VAT id and contact data. Paged: 25 per page by default (page\_size up to 100).
- `papierkram_get_company`: Get company. Get one contact (company) by id, with its people.
- `papierkram_list_persons`: List persons of a company. List the contact persons of one company. Paged.
- `papierkram_get_person`: Get person. Get one contact person of a company.
- `papierkram_list_invoices`: List invoices. List outgoing invoices (Ausgangsrechnungen) with state (draft, ...), dates, totals and outstanding\_amount. Filter by company, project or document date range. Paged: 25 per page by default (page\_size up to 100).
- `papierkram_get_invoice`: Get invoice. Get one outgoing invoice with its line items, billing address and payment term.
- `papierkram_list_estimates`: List estimates. List estimates (Angebote) with state, dates and totals. Filter by company, project or document date range. Paged.
- `papierkram_get_estimate`: Get estimate. Get one estimate with its line items.
- `papierkram_list_vouchers`: List expense vouchers. List expense vouchers (Belege / incoming invoices and receipts) with creditor, state, dates and amounts. Filter by creditor (supplier company), project or document date range. Paged.
- `papierkram_get_voucher`: Get expense voucher. Get one expense voucher with its line items.
- `papierkram_list_payment_terms`: List payment terms. List the payment term templates (ids needed as payment\_term\_id when creating an invoice).
- `papierkram_list_propositions`: List products and services. List the stored products and services (Leistungen/Artikel) with article number, price and unit (the VAT rate is only in papierkram\_get\_proposition). Paged.
- `papierkram_get_proposition`: Get product or service. Get one stored product or service, including its vat\_rate (name such as 19% and rate such as 0.19).
- `papierkram_list_projects`: List projects. List projects with dates, budget and state. Filter by company. Paged.
- `papierkram_get_project`: Get project. Get one project by id.
- `papierkram_list_tasks`: List tasks. List time-tracking tasks. Filter by project or product/service. Paged.
- `papierkram_get_task`: Get task. Get one task by id.
- `papierkram_list_time_entries`: List time entries. List tracked time entries. Filter by project, task, invoice, user, billing state or start time range (RFC 3339 date-time). Paged.
- `papierkram_get_time_entry`: Get time entry. Get one time entry by id.
- `papierkram_list_bank_connections`: List bank connections. List the bank accounts connected to Papierkram (name, IBAN, balance data as Papierkram reports it). Paged.
- `papierkram_list_bank_transactions`: List bank transactions. List bank transactions (value, currency, usage text, booking date, counterparty). Filter by bank connection. Paged.
- `papierkram_get_bank_transaction`: Get bank transaction. Get one bank transaction by id.
- `papierkram_list_users`: List users. List the users of the account (ids needed as user\_id for time entries and tasks).
- `papierkram_get_user`: Get user. Get one user by id.
- `papierkram_get_voucher_pdf`: Get voucher PDF. Get the PDF that Papierkram makes for one expense voucher (GET /expense/vouchers/{id}/pdf). The API reference does not say whether it embeds the uploaded receipt; for the original uploaded file use papierkram\_get\_voucher\_document. Returns the text of the PDF (up to 10 MB).
- `papierkram_get_voucher_document`: Get voucher document. Get an original file uploaded to an expense voucher (a receipt PDF or image), so its content can be read. Reads the voucher (papierkram\_get\_voucher) and fetches documents\[\].uri. Images come back as images, PDFs as their text (up to 10 MB). The API has no documented download for one document: if Papierkram does not serve the file to an API token, the tool says so; then use papierkram\_get\_voucher\_pdf. Files that are not yet attached to a voucher (the upload inbox) are not reachable through the Papierkram API.

### Changes data (17)

- `papierkram_create_company`: Create company. WRITE: create a contact (company) in Papierkram. Papierkram assigns the customer number. Nothing is sent to the contact. Check papierkram\_list\_companies first to avoid duplicates. Costs Papierkram API credits (a create 10, an invoice or estimate 50; the monthly quota is limited).
- `papierkram_update_company`: Update company. WRITE: change fields of an existing contact (only the fields you pass are changed). Read it first with papierkram\_get\_company.
- `papierkram_update_person`: Update person. WRITE: change a contact person of a company (only the fields you pass are changed). Read it first with papierkram\_get\_person. Costs 1 Papierkram API credit.
- `papierkram_update_project`: Update project. WRITE: change fields of an existing project (only the fields you pass are changed). Read it first with papierkram\_get\_project. Costs 1 Papierkram API credit.
- `papierkram_update_task`: Update task. WRITE: change fields of an existing time-tracking task (only the fields you pass are changed). Read it first with papierkram\_get\_task. Costs 1 Papierkram API credit.
- `papierkram_update_time_entry`: Update time entry. WRITE: change a tracked time entry (only the fields you pass are changed). Read it first with papierkram\_get\_time\_entry. Costs 1 Papierkram API credit.
- `papierkram_create_person`: Create person. WRITE: add a contact person to an existing company. Nothing is sent to the person. Costs Papierkram API credits (a create 10, an invoice or estimate 50; the monthly quota is limited).
- `papierkram_create_project`: Create project. WRITE: create a project for a customer. Costs Papierkram API credits (a create 10, an invoice or estimate 50; the monthly quota is limited).
- `papierkram_create_task`: Create task. WRITE: create a time-tracking task in a project. Costs Papierkram API credits (a create 10, an invoice or estimate 50; the monthly quota is limited).
- `papierkram_create_time_entry`: Create time entry. WRITE: record a time entry (worked time) on a task. Not billed until an invoice is made. Costs Papierkram API credits (a create 10, an invoice or estimate 50; the monthly quota is limited).
- `papierkram_create_proposition`: Create product or service. WRITE: create a stored product or service (Leistung/Artikel) with a price. Costs Papierkram API credits (a create 10, an invoice or estimate 50; the monthly quota is limited).
- `papierkram_create_invoice`: Create draft invoice. WRITE: create a DRAFT outgoing invoice (state draft; it is NOT finalized or sent, and gets no invoice number until the user completes it in Papierkram). Needs a payment term id (papierkram\_list\_payment\_terms) and at least one line item. Use papierkram\_list\_invoices afterwards to check it. Costs Papierkram API credits (a create 10, an invoice or estimate 50; the monthly quota is limited).
- `papierkram_create_estimate`: Create draft estimate. WRITE: create a DRAFT estimate (Angebot; state draft, it is NOT finalized or sent, and gets no estimate number until the user completes it in Papierkram). Needs a customer and at least one line item (name, quantity, unit, net unit price, VAT rate). Use papierkram\_list\_estimates afterwards to check it. Costs 50 Papierkram API credits (the monthly quota is limited).
- `papierkram_upload_voucher_document`: Upload voucher document. WRITE: attach a file (receipt PDF or image) to an existing expense voucher (POST /expense/vouchers/{id}/documents). Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. Up to 10 MB. Check papierkram\_get\_voucher first: a repeated upload attaches the file twice. Costs 10 Papierkram API credits.
- `papierkram_create_voucher`: Create expense voucher. WRITE: book an expense voucher (Beleg) in Papierkram, e.g. from a receipt. Papierkram books it at once (state unpaid, no draft), so this tool works in two steps. Without confirm it creates nothing: it returns the exact request and possible duplicates (same document date, creditor and total) for the user to review. After the user approves, call again with the same arguments and confirm: true. Then attach the file with papierkram\_upload\_voucher\_document and record a payment with papierkram\_pay\_voucher. Asset categories that need a depreciation (AfA) setting must be finished in Papierkram. Costs 50 Papierkram API credits; each duplicate check reads 1.
- `papierkram_pay_voucher`: Pay expense voucher. WRITE: book a payment of an expense voucher (POST /expense/vouchers/{id}/pay), with a value and payment date or with an existing bank transaction. Without confirm it changes nothing: it reads the voucher and returns the exact request for the user to review. After approval, call again with confirm: true. A value that differs from the open amount needs difference\_reason (teilzahlung = part payment, skonto = cash discount, mahnung = reminder fee, schmaelerung = reduction, sonstige = other). A repeated call books a second payment: after an error, check the voucher state with papierkram\_get\_voucher before retrying.
- `papierkram_update_voucher`: Update expense voucher. WRITE: change an existing expense voucher (PUT /expense/vouchers/{id}): title, supplier, provenance, dates, notes, flag or line items (amount, VAT rate, category). Only the fields you pass are changed. line\_items REPLACES all lines of the voucher: pass the full new list. Without confirm it changes nothing: it reads the voucher and returns its current values next to the exact request for the user to review. After approval, call again with the same arguments and confirm: true. Papierkram refuses a voucher that can no longer be edited (e.g. a paid or locked one). Lines with a billing (re-invoicing) or depreciation (AfA) setting cannot be replaced here, so the tool refuses line\_items for such a voucher; change those lines in Papierkram. Payments are booked with papierkram\_pay\_voucher. Costs 1 Papierkram API credit; the preview, and a confirmed line change, also read the voucher (1 each).

### Your UsefulAPI plan (4)

- `papierkram_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `papierkram_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Papierkram tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `papierkram_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Papierkram (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `papierkram_cancel_subscription`: Cancel the paid plan. Cancel every paid Papierkram subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run papierkram\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Papierkram in Claude or ChatGPT?

See which invoices are still unpaid. Review expense vouchers of a supplier. Check tracked hours on a project. Check bank connections and transactions. Prepare a draft invoice or add a contact. Create a project and task, then record time. See [what you can do](https://usefulapi.io/papierkram/#uses) for the details.

### Is this an official Papierkram product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Papierkram. The server calls the Papierkram API with your own Papierkram access, so it sees only the data that your account can see.

### How do I connect Papierkram to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Papierkram by UsefulAPI** and the URL `https://papierkram.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Papierkram account** and **Papierkram API token**. Then turn on **Papierkram by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http papierkram https://papierkram.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/papierkram/#connect).

### How do I connect Papierkram to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Papierkram by UsefulAPI** and the URL `https://papierkram.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Papierkram account** and **Papierkram API token**. Then install **Papierkram by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Papierkram MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Papierkram account** and **Papierkram API token**. See [Before you connect](https://usefulapi.io/papierkram/#setup) for where to find them.

### Do I put my Papierkram key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Papierkram account** and **Papierkram API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Papierkram credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Papierkram API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Papierkram.

### Can the AI change my Papierkram data?

Yes, if you approve it. 17 of the 44 Papierkram tools can create or change data. The other 27 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`papierkram_usage_status` is free). They do not change the limits of the Papierkram API, which still apply. Each subscription covers this Papierkram server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `papierkram_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `papierkram_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `papierkram_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Papierkram tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `papierkram_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Papierkram MCP server page](https://usefulapi.io/papierkram/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
