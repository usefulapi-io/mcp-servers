# Fatture in Cloud MCP server

> Read invoices, clients, suppliers and cashbook; create invoices and clients in Fatture in Cloud. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Fatture in Cloud).

- Server URL: https://fatture-in-cloud.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/fatture-in-cloud/

## Connect Fatture in Cloud to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Fatture in Cloud by UsefulAPI, URL https://fatture-in-cloud.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fatture%20in%20Cloud%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffatture-in-cloud.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http fatture-in-cloud https://fatture-in-cloud.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install fatture-in-cloud@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Fatture in Cloud by UsefulAPI' https://fatture-in-cloud.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add fatture-in-cloud --url https://fatture-in-cloud.usefulapi.io/mcp`, then `codex mcp login fatture-in-cloud`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Fatture in Cloud by UsefulAPI, URL https://fatture-in-cloud.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Fatture in Cloud by UsefulAPI, URL https://fatture-in-cloud.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://fatture-in-cloud.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Fatture in Cloud account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

This server reads your clients, suppliers, products, issued and received documents (also their PDFs and attached files), cashbook and settings. It can create clients, products and documents (invoices, quotes, proformas, receipts, delivery notes, credit notes, orders), and, only when you ask, e-mail a document to a customer or send an e-invoice to the SDI (both cannot be undone). It can mark an existing document's installment as paid (paid date and account). Only after you approve a preview, it can change the fiscal fields (withholdings, stamp duty, order reference, e-invoice payment method, notes) of a document that was not sent to the SDI, and edit a quote (lines, prices, date, subject, notes, payment method); it has no other tools that edit, and none that delete, existing records; a send can update the sending status of a document. The records you ask for go to your AI client and its model provider. You can revoke access any time in Fatture in Cloud: Impostazioni, Applicazioni collegate.

## Example requests

- Which invoices are still unpaid, and when are they due?
- List this month's supplier expenses with their totals.
- Create an invoice for Rossi S.r.l. with these lines at 22% VAT.
- Why did the SDI reject this e-invoice?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Fatture in Cloud server only.

## Tools (32)

### Read only (20)

- `fattureincloud_get_user`: Get the signed-in user. The Fatture in Cloud user this server is signed in as: id, name and email.
- `fattureincloud_list_companies`: List companies. The companies this sign-in can use, with their id (the company\_id of the other tools), name, type, plan, VAT number and tax code. Accountants also see controlled\_companies.
- `fattureincloud_get_company_info`: Get company info. One company's details: name, email, type, the user's role and permissions in it, and the Fatture in Cloud plan and its limits.
- `fattureincloud_list_clients`: List clients. Clients (Clienti) of a company, paged, with an optional filter.
- `fattureincloud_get_client`: Get a client. One client with every field (address, VAT number, defaults, e-invoice code).
- `fattureincloud_list_suppliers`: List suppliers. Suppliers (Fornitori) of a company, paged, with an optional filter.
- `fattureincloud_get_supplier`: Get a supplier. One supplier with every field.
- `fattureincloud_list_products`: List products. Products and services (Prodotti e servizi) of a company, paged, with an optional filter.
- `fattureincloud_get_product`: Get a product. One product with prices, default VAT, category and stock.
- `fattureincloud_list_issued_documents`: List issued documents. Issued documents of one type (invoices, quotes, credit notes, ...) of a company, paged. Unpaid invoices: type invoice with q next\_due\_date is not null. Date range: q date \>= '2026-01-01' and date \<= '2026-01-31'.
- `fattureincloud_revenue_report`: Revenue and receivables report. Revenue for a date range (at most 366 days) and unpaid receivables, computed here from issued documents in ONE call. Revenue: invoices dated in the range minus credit notes dated in it (net, VAT, gross, counts), per customer (default), per month, or per customer and month, with totals. Receivables (receivables true, default): the unpaid installments of every open invoice of any date, aged against as\_of (not yet due, 1-30, 31-60, 61-90, over 90 days late, no due date), with the customers that owe the most first (open and overdue amount, oldest overdue date). Open invoices are found by their next due date, so an invoice whose unpaid installments all lack a due date is not in it. Only documents in the report currency count (default EUR, never converted); others are counted in left\_out. Reads at most 30 pages of 100 documents per list; complete is false when there were more. Fatture in Cloud: GET /c/{company\_id}/issued\_documents (type invoice and credit\_note, paged). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `fattureincloud_get_issued_document`: Get an issued document. One issued document with its customer, items, payments, totals, e-invoice status (ei\_status) and PDF link.
- `fattureincloud_list_received_documents`: List received documents. Received documents (expenses, supplier credit notes, delivery notes, self-invoices) of a company, paged.
- `fattureincloud_get_received_document`: Get a received document. One received document with its supplier, items, payments and totals.
- `fattureincloud_get_document_file`: Read a document's PDF or attached file. Read the file of one document, so you can check its content: the PDF of an issued document, or the attached file of an issued or received document (for example the supplier's invoice PDF or a photo of a receipt). A PDF comes back as its text, an image as an image. Reads the document (GET .../issued\_documents/{id} or .../received\_documents/{id}, fieldset detailed), then downloads its temporary file link. Read-only.
- `fattureincloud_list_cashbook_entries`: List cashbook entries. Cashbook (Prima nota) entries of a company between two dates: money in and out, with the linked documents and payment accounts. Returns 25 entries per reply by default; use limit and offset to read the rest (next\_offset is null on the last page).
- `fattureincloud_list_settings`: List company settings. Reference lists of a company that other tools need: vat\_types (the vat\_id of document items), payment\_methods, payment\_accounts (for paid payments and cashbook filters), revenue\_centers, cost\_centers, product\_categories, received\_document\_categories.
- `fattureincloud_get_new_document_info`: Get new document info. What Fatture in Cloud needs to create a document of one type: numerations and next numbers, templates, default values (default VAT, template, payment method), payment methods and accounts, languages and units. Large reference tables are left out unless you ask for them in include: vat\_types (also in fattureincloud\_list\_settings), currencies, countries, e\_invoice\_codes (SDI document types, regimes, cassa, withholding and payment reason codes) and e\_invoice\_structure (the XML field limits).
- `fattureincloud_verify_einvoice_xml`: Verify an e-invoice XML. Check whether an issued document produces a valid e-invoice XML before it goes to the SDI. Returns success or the validation errors.
- `fattureincloud_get_einvoice_rejection`: Get an e-invoice rejection reason. Why the SDI rejected an e-invoice: the reason, the e-invoice status, the error code and a suggested solution. If Fatture in Cloud has no reason for the document, the error names its e-invoice status (ei\_status).

### Changes data (8)

- `fattureincloud_create_client`: Create a client. Create a client (Cliente) in a company's registry. Returns the new client with its id.
- `fattureincloud_create_product`: Create a product. Create a product or service in a company's catalogue. Returns the new product with its id.
- `fattureincloud_create_issued_document`: Create an issued document. Create an invoice, quote, proforma, receipt, delivery note, credit note or order. It gets the next number unless you give one. Give client\_id (the tool copies the stored client's details, as Fatture in Cloud does not fill them in) or a client object. Each item needs a vat\_id (fattureincloud\_list\_settings kind vat\_types). Without payments, invoices, proformas, receipts and credit notes get one unpaid payment of the full total, due on due\_date or the document date. This does NOT send anything: e-mail it with fattureincloud\_send\_document\_email or send an e-invoice with fattureincloud\_send\_einvoice. Replacement invoice after an e-invoice send that failed without a clear refusal: create it only after the user confirms in Fatture in Cloud that the first one did not go out (its ei\_status via fattureincloud\_get\_issued\_document helps; attempt means it is still being sent). Otherwise the customer can get two invoices for one sale. A credit note that reverses an invoice that went out (delivered or not), and the new invoice that follows it, are not affected.
- `fattureincloud_record_issued_document_payment`: Record a payment on an issued document. Mark an existing invoice, proforma, receipt or credit note as paid (saldata), in full or in part: one unpaid installment gets status paid, the paid date and the payment account (conto di saldo). A part payment splits that installment into a paid part and an unpaid rest with the same due date. Items, totals and the other installments stay as they are. payment\_account\_id comes from fattureincloud\_list\_settings kind payment\_accounts (Fatture in Cloud refuses a paid installment without one). Not idempotent: after an uncertain result, read the document with fattureincloud\_get\_issued\_document before you call again. The API has no lock: a change made to the same document's payments in the same second elsewhere can be overwritten; the reply compares the saved installments with the intended ones.
- `fattureincloud_update_issued_document`: Update an unsent document's fiscal fields. Change the fiscal fields of an issued document that was NOT sent to the SDI (ei\_status empty or not\_sent): withholding, a second withholding (for example FPLS / ex ENPALS: other\_withholding\_tax\_type RT06, causal ZO, rate and taxable base), stamp duty, the order / contract reference, the e-invoice payment method, notes and the printed subject. Lines, client and every other field stay as they are. Two steps: call without confirm to get a preview (current and new values) and its preview\_hash; show it to the user; after the user approves, call again with the same input, confirm: true and that preview\_hash. The confirmed call refuses if the document changed since the preview. For an e-invoice the reply includes Fatture in Cloud's XML check and a check of the generated XML. It sends nothing (no e-mail, no SDI). This tool does not copy documents. fattureincloud\_create\_issued\_document carries withholdings, stamp duty, the order reference, payment and bank data, but not cassa, rivalsa, split payment or ei\_raw: a copy made with it can lose those settings.
- `fattureincloud_update_quote`: Edit a quote. Edit an existing quote (preventivo): its lines (quantity, price, VAT, discount, text; add or remove lines), date, subject, notes and payment method. items is the COMPLETE new list in order: give item\_id for a line that stays (with only the fields that change), leave item\_id out for a new line; a line you do not list is REMOVED. Read the quote first with fattureincloud\_get\_issued\_document (items\_list id = item\_id). Two steps: call without confirm to get a preview (line changes and the new totals, computed by Fatture in Cloud) and its preview\_hash; show it to the user; after the user approves, call again with the same input, confirm: true and that preview\_hash. The confirmed call refuses if the quote changed since the preview. Fatture in Cloud has no lock: do not edit the same quote elsewhere at that moment. It sends no e-mail, creates no invoice and edits quotes only. For the PDF use fattureincloud\_get\_document\_file.
- `fattureincloud_send_document_email`: E-mail an issued document. IRREVERSIBLE: e-mail an issued document to the customer from Fatture in Cloud. Use only when the user asks to send it. Recipient, sender, subject and body default to Fatture in Cloud's suggestions for this document. Other files (attachment, delivery note, accompanying invoice) go only when you ask for them.
- `fattureincloud_send_einvoice`: Send an e-invoice to the SDI. IRREVERSIBLE: send an issued e-invoice (e\_invoice true) to the Italian exchange system SDI. Use only when the user asks to send it. Run fattureincloud\_verify\_einvoice\_xml first; dry\_run true checks the send without sending. A real send first reads the document's ei\_status and refuses a document that is being sent or was sent (attempt, sent, pending, processing, accepted, no\_response, not\_delivered). If a send fails without a clear refusal, do not send again: read ei\_status with fattureincloud\_get\_issued\_document.

### Your UsefulAPI plan (4)

- `fattureincloud_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `fattureincloud_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Fatture in Cloud tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `fattureincloud_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Fatture in Cloud (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `fattureincloud_cancel_subscription`: Cancel the paid plan. Cancel every paid Fatture in Cloud subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run fattureincloud\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Fatture in Cloud in Claude or ChatGPT?

Find unpaid invoices and their due dates. Review supplier expenses and their totals. Check cash in and out for a period. Create an invoice for a client. E-mail a finished invoice to the customer. Find out why the SDI rejected an e-invoice. See [what you can do](https://usefulapi.io/fatture-in-cloud/#uses) for the details.

### Is this an official Fatture in Cloud product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Fatture in Cloud. The server calls the Fatture in Cloud API with your own Fatture in Cloud access, so it sees only the data that your account can see.

### How do I connect Fatture in Cloud to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Fatture in Cloud by UsefulAPI** and the URL `https://fatture-in-cloud.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the **Fatture in Cloud** login page: sign in and approve the access. Then turn on **Fatture in Cloud by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http fatture-in-cloud https://fatture-in-cloud.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/fatture-in-cloud/#connect).

### How do I connect Fatture in Cloud to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Fatture in Cloud by UsefulAPI** and the URL `https://fatture-in-cloud.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the **Fatture in Cloud** login page: sign in and approve the access. Then install **Fatture in Cloud by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Fatture in Cloud MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

A Fatture in Cloud account. You sign in to Fatture in Cloud and approve the access. You do not need an API key.

### Do I add an Authorization header to the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: you sign in with your Fatture in Cloud account. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Fatture in Cloud credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Fatture in Cloud API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. You can revoke the access in Fatture in Cloud at any time.

### Can the AI change my Fatture in Cloud data?

Yes, if you approve it. 8 of the 28 Fatture in Cloud tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`fattureincloud_usage_status` is free). They do not change the limits of the Fatture in Cloud API, which still apply. Each subscription covers this Fatture in Cloud server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `fattureincloud_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `fattureincloud_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `fattureincloud_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Fatture in Cloud tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `fattureincloud_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Fatture in Cloud MCP server page](https://usefulapi.io/fatture-in-cloud/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
