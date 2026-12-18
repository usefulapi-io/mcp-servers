# sevdesk MCP server

> Look up contacts, invoices, vouchers, orders and bank transactions, create drafts and send invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by sevdesk).

- Server URL: https://sevdesk.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/sevdesk/

## Connect sevdesk to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name sevdesk by UsefulAPI, URL https://sevdesk.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=sevdesk%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsevdesk.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http sevdesk https://sevdesk.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install sevdesk@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'sevdesk by UsefulAPI' https://sevdesk.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add sevdesk --url https://sevdesk.usefulapi.io/mcp`, then `codex mcp login sevdesk`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name sevdesk by UsefulAPI, URL https://sevdesk.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name sevdesk by UsefulAPI, URL https://sevdesk.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://sevdesk.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **sevDesk API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In sevDesk, open **Erweiterungen → Integrationen**, click **Einblenden** in the API token section and enter your password (32 hex characters). API access requires the **Buchhaltung Pro** plan or higher (Germany). Your token is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which invoices are still unpaid, and how much do customers owe?
- What is the current balance of my business bank account?
- Show me the bank payments that came in last month.
- Which receipts and bills did I record this month?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this sevdesk server only.

## Tools (44)

### Read only (25)

- `sevdesk_get_bookkeeping_system_version`: Get the bookkeeping system version. Return whether the account runs sevdesk bookkeeping 1.0 or 2.0 (2.0 uses taxRule instead of taxType on invoices). Also a cheap way to confirm the API token works.
- `sevdesk_list_contacts`: List contacts. List contacts (customers, suppliers, partners, prospects). By default sevdesk returns only organisations; set include\_persons to also get individual persons. At most 50 contacts per reply (a larger limit is reduced); fields without a value (null or empty) are left out of each row.
- `sevdesk_get_contact`: Get one contact. Fetch a single contact by id.
- `sevdesk_list_communication_ways`: List contact emails, phones and websites. List communication ways (email addresses, phone and mobile numbers, websites), optionally for one contact. At most 100 communication ways per reply (a larger limit is reduced); fields without a value (null or empty) are left out of each row.
- `sevdesk_list_communication_way_keys`: List communication way keys. List the labels a communication way can carry (1 Privat, 2 Arbeit, 3 Fax, 4 Mobil, 6 Autobox, 7 Newsletter, 8 Rechnungsadresse). Needed for sevdesk\_add\_communication\_way.
- `sevdesk_receivables_report`: Receivables aging report. Who owes money and for how long, computed here in ONE call from every open (200) and partly paid (750) invoice: the open amount (gross minus paid) aged by days past the due date (invoice date + payment term: not yet due, 1-30, 31-60, 61-90, over 90 days, no due date) per contact, the contacts with the most money overdue first, invoices with reminders sent, and the 25 most overdue invoices. Reminder and cancellation documents are counted apart. One currency per report (default: the one of the most open invoices); invoices in another currency are counted, not added. Open invoices are read before partly paid ones, so an invoice that gets a part payment during the read is in both reads (counted once, complete false). Reads at most 10,000 invoices per status; complete is false when there were more. sevdesk: GET /Invoice (status 200 and 750, embed contact). Report: on the Free plan each list shows only its first 5 rows; Pro, Pro+ and Max show every row.
- `sevdesk_list_invoices`: List invoices. List invoices, filterable by status, number, date range and contact. Status: 50 deactivated recurring, 100 draft, 200 open/due, 750 partially paid, 1000 paid. At most 15 invoices per reply (a larger limit is reduced); fields without a value (null or empty) are left out of each row.
- `sevdesk_get_invoice`: Get one invoice. Fetch a single invoice by id — totals, status, dates, contact and contact person.
- `sevdesk_get_invoice_positions`: Get an invoice's line items. List the positions (line items) of one invoice: name, quantity, price, tax rate, sums.
- `sevdesk_list_vouchers`: List vouchers (receipts). List vouchers — receipts and incoming/outgoing bills. Status: 50 draft, 100 unpaid/due, 1000 paid. credit\_debit C = credit (expense: you bought something), D = debit (revenue: you sold something). At most 25 vouchers per reply (a larger limit is reduced); fields without a value (null or empty) are left out of each row.
- `sevdesk_get_voucher`: Get one voucher. Fetch a single voucher (receipt) by id.
- `sevdesk_list_voucher_positions`: List a voucher's positions. List the positions (lines) of one voucher: id, tax rate, net/tax/gross amounts, booking account (account\_datev\_id) and comment. On bookkeeping 2.0 (vouchers with a taxRule), account\_datev\_id null = no booking account: sevdesk needs one on every position before the voucher can be opened (sevdesk\_set\_draft\_voucher\_account). Use the position id with sevdesk\_set\_draft\_voucher\_tax\_rate or sevdesk\_set\_draft\_voucher\_account.
- `sevdesk_list_booking_accounts`: List booking accounts for voucher positions. List the booking accounts (account\_datev\_id) a voucher position can use, with the tax rates sevdesk allows for each under a tax rule (sevdesk ReceiptGuidance). With voucher\_id the list is filtered to that voucher's receipt type (C = expense, D = revenue) and its tax rule, and tax\_rates are the rates allowed there. search matches the account number, name or description (sevdesk uses German names, e.g. Bürobedarf, Porto, Software, Reisekosten). Use the account\_datev\_id with sevdesk\_set\_draft\_voucher\_account. Bookkeeping version 2.0.
- `sevdesk_list_credit_notes`: List credit notes. List credit notes (Gutschriften), filterable by status, number, date range and contact. Status: 100 draft, 200 open/delivered, 750 partially paid, 1000 paid.
- `sevdesk_list_orders`: List orders and quotes. List orders — quotes (Angebote), order confirmations and delivery notes — filterable by status, number, date range and contact. Status: 100 draft, 200 delivered, 300 rejected, 500 accepted, 750 partially calculated, 1000 calculated.
- `sevdesk_list_parts`: List parts (products). List parts — the products and services in the sevdesk inventory, with prices, tax rate and stock.
- `sevdesk_list_check_accounts`: List payment accounts. List check accounts — the bank accounts, cash registers and clearing accounts sevdesk tracks payments on, with IBAN, type and sync status.
- `sevdesk_get_check_account_balance`: Get a payment account's balance at a date. Balance of one check account as the sum of every transaction sevdesk knows up to and including the given date. May differ from the real bank balance if older transactions were never imported.
- `sevdesk_list_transactions`: List bank transactions. List check-account transactions (bank payments in and out), filterable by account, booking state, date range, payee/payer and purpose. At most 50 transactions per reply (a larger limit is reduced); fields without a value (null or empty) are left out of each row.
- `sevdesk_get_invoice_pdf`: Get an invoice PDF. Return the PDF of an invoice (also a draft) to check it before sending: metadata as text, then the text of the PDF. The request always sets preventSendBy=true, so reading the PDF does not mark the invoice as sent and does not change its status. Up to 10 MB.
- `sevdesk_get_order_pdf`: Get an order or quote PDF. Return the PDF of an order: quote (Angebot, AN), order confirmation (AB) or delivery note (LI), also a draft, as a file to save or check: metadata as text, then the PDF. The request always sets preventSendBy=true, so reading the PDF does not mark the order as sent and does not change its status. Up to 10 MB.
- `sevdesk_get_order_positions`: Get an order with its line items and discounts. One order or quote: its head (status, header, head and foot text, reference note, sums), its line items (positions) with ids, name, text, quantity, price, tax rate and sums, and its discounts. Use the ids with sevdesk\_update\_draft\_order.
- `sevdesk_list_document_layouts`: List document templates and letterpapers. List the document templates (for one document type) and the letterpapers of the account, with id, name and default flag. Use the ids with sevdesk\_update\_draft\_invoice (template\_id, letterpaper\_id). Page breaks, margins and footer spacing are part of a template and are edited only in the sevdesk app.
- `sevdesk_get_invoice_xml`: Get the e-invoice XML. Return the XML (XRechnung) of an e-invoice: metadata as text, then the XML as text. It is the same XML that is embedded in the ZUGFeRD PDF. Reading it changes nothing.
- `sevdesk_render_invoice`: Render an invoice and show its layout values. Render the invoice PDF (without forcing a re-render) and return its document id and current layout parameters (template, letterpaper, language, ...) with the allowed values. It never re-renders an invoice that was already sent. Get the PDF itself with sevdesk\_get\_invoice\_pdf. sevdesk: POST /Invoice/{invoiceId}/render (forceReload false).

### Changes data (15)

- `sevdesk_set_draft_voucher_supplier`: Set the supplier on a draft voucher. Assign an existing sevdesk contact as the supplier on an unlocked draft voucher (status 50). Use sevdesk\_list\_contacts or sevdesk\_get\_contact for the contact id. The tool verifies the saved supplier.
- `sevdesk_attach_draft_voucher_file`: Attach a receipt file to a draft voucher. Upload a PDF, JPEG or PNG (at most 10 MB) and attach it as the receipt document of an unlocked DRAFT voucher (status 50). A voucher holds one document: if it already has one, the tool refuses unless replace\_existing is true. Send exactly one of file or content\_base64. file: a file the user attached in the chat, or a public https link to the file. Never invent file contents, hashes or links. The voucher's fields and positions stay as they are; the tool reads them back. Attach one file per voucher at a time, not in parallel. sevdesk: POST /Voucher/Factory/uploadTempFile, then POST /Voucher/Factory/saveVoucher with the file name.
- `sevdesk_set_draft_voucher_tax_rate`: Change the tax rate of a draft voucher position. Change the VAT rate of one position of an unlocked DRAFT voucher (status 50). keep\_amount says which amount stays: gross (sevdesk recalculates net and tax) or net (it recalculates tax and gross). Default: the amount the position was entered with. The rate must be allowed for the position's booking account under the voucher's tax rule (sevdesk ReceiptGuidance): sevdesk itself saves any rate, so the tool checks. The tool sends all positions again (sevdesk recalculates the voucher total from the positions sent) and reads them back. Bookkeeping version 2.0 only; a voucher with asset, GWG, catering, percentage, special-field or foreign-currency positions is refused (change it in the sevdesk app). Get position ids from sevdesk\_list\_voucher\_positions. Change one voucher at a time, never in parallel (each call sends all positions).
- `sevdesk_set_draft_voucher_account`: Set the booking accounts of draft voucher positions. Set the booking account (account\_datev\_id) of one or more positions of an unlocked DRAFT voucher (status 50), each optionally with a new tax rate. sevdesk needs a booking account on every position before a voucher can be opened (sevdesk\_set\_voucher\_status). Each account must fit the voucher's receipt type (C expense / D revenue) and tax rule, and the position's tax rate must be allowed for it (sevdesk ReceiptGuidance): the tool checks, because sevdesk saves any combination. Each position's entered amount stays. Set all positions of a voucher in ONE call: never call this tool or sevdesk\_set\_draft\_voucher\_tax\_rate in parallel for the same voucher (each call sends all positions, so parallel calls overwrite each other). The tool reads the positions back; the reply lists positions that still have no account. Find accounts with sevdesk\_list\_booking\_accounts (voucher\_id filters them) and position ids with sevdesk\_list\_voucher\_positions. Bookkeeping version 2.0 only; a voucher with asset, GWG, catering, special-field or foreign-currency positions is refused (change it in the sevdesk app).
- `sevdesk_set_voucher_status`: Change a voucher's status (draft / open). Move a voucher between draft and open. status open: a draft (50) becomes an open, unpaid booking (100), which counts in the evaluations and the VAT return; a paid or partially paid voucher (1000/750) goes back to open, which unlinks its payments (the bank transactions become open again) and resets asset depreciation. status draft: an open voucher (100) becomes an editable draft again (asset depreciation is reset). A paid voucher must be set to open first. Enshrined vouchers are refused. A draft opens only when every position has a booking account (sevdesk\_set\_draft\_voucher\_account). Without confirm\_token it only returns a preview with a confirm\_token and changes nothing. Show the preview to the user; after they agree, call again with the same arguments and that confirm\_token. sevdesk: POST /Voucher/Factory/saveVoucher (draft to open), PUT /Voucher/{id}/resetToOpen, PUT /Voucher/{id}/resetToDraft.
- `sevdesk_link_voucher_transaction`: Book a voucher against a bank transaction. Link an OPEN voucher (status 100, or 750 partially paid) to one open bank transaction (status 100) and book the payment: the voucher becomes paid (or partially paid) and the transaction is linked. A draft must be set to open first (sevdesk\_set\_voucher\_status); sevdesk refuses to pay a draft. amount defaults to the voucher's open amount (sumGross minus paidAmount); a smaller amount is a partial payment. The booking date is the transaction's value date. The transaction's sign must fit the voucher (C expense: money out; D revenue: money in) and its bank account must have the voucher's currency. Without confirm\_token it only returns a preview with a confirm\_token and books nothing. Show the preview to the user; after they agree, call again with the same arguments and that confirm\_token. Book once, not in parallel. Undo: sevdesk\_set\_voucher\_status open (unlinks the payment) while the voucher is not enshrined. Find transactions with sevdesk\_list\_transactions.
- `sevdesk_create_contact`: Create a contact. Create a contact. Give `name` for an organisation, or `surename`/`familyname` for a person. Addresses and emails are separate (use sevdesk\_add\_communication\_way).
- `sevdesk_update_contact`: Update a contact. Update fields on an existing contact; only the fields you pass are sent.
- `sevdesk_add_communication_way`: Add an email, phone or website to a contact. Attach an email address, phone/mobile number or website to a contact. key\_id labels it (2 Arbeit/work is a good default; see sevdesk\_list\_communication\_way\_keys).
- `sevdesk_create_draft_invoice`: Create a draft invoice. Create a normal invoice (type RE) with its line items, ALWAYS saved as a DRAFT (status 100): it is not sent, not booked and stays editable in sevdesk. contact\_person\_id is the sevdesk USER responsible for it — copy contactPerson.id from any existing invoice (sevdesk\_get\_invoice). Bookkeeping 2.0 accounts use tax\_rule\_id (1 = taxable sales in Germany, the usual choice); 1.0 accounts pass tax\_type instead (check sevdesk\_get\_bookkeeping\_system\_version).
- `sevdesk_create_draft_order`: Create a draft order. WRITE: create an order (estimate / proposal by default) with its line items, ALWAYS saved as a DRAFT (status 100): it is not sent and stays editable in sevdesk. Ask the user before calling this. contact\_person\_id is the sevdesk USER responsible for it: copy contactPerson.id from an existing order or invoice. Bookkeeping 2.0 accounts use tax\_rule\_id; 1.0 accounts pass tax\_type.
- `sevdesk_update_draft_order`: Edit a draft order or quote. Change an existing DRAFT order (status 100: quote, order confirmation or delivery note) in place: header, head and foot text, reference note, line items (name, text, quantity, price, tax rate) and order discounts. Only the fields you pass change; the tool reads the order first and keeps every other value. Discounts in sevdesk belong to the whole order (a percentage or an amount), not to one line: add one with add\_discount, remove one with delete\_discount\_ids (ids from sevdesk\_get\_order\_positions). It refuses an order that is not a draft. It never sends the order. After saving, it reads the order again and reports the result, including any requested change sevdesk did not apply. Check the result with sevdesk\_get\_order\_pdf. sevdesk: POST /Order/Factory/saveOrder (with the order id).
- `sevdesk_update_draft_invoice`: Edit a draft invoice. Change an existing DRAFT invoice (status 100) in place instead of creating a new draft: header fields and texts, dates, payment term, address, line items (change, add, remove) and its template, letterpaper or language. Only the fields you pass change; the tool reads the invoice first and keeps every other value. It refuses an invoice that is not a draft. It never sends, books or finalises the invoice. After saving, it reads the invoice again and reports the result, including any requested change that sevdesk did not apply. Check the result with sevdesk\_get\_invoice\_pdf. Page breaks and margins cannot be set through the API (they belong to the template). sevdesk: POST /Invoice/Factory/saveInvoice (with the invoice id) and PUT /Invoice/{invoiceId}/changeParameter.
- `sevdesk_send_invoice_email`: Send a draft invoice by e-mail. E-mail a DRAFT invoice to the customer through sevdesk (PDF, or with send\_xml the e-invoice XML). Sending finalises it: sevdesk marks it as sent and it cannot be changed afterwards. Without confirm\_token it only returns a preview (invoice, totals, recipient, copy, attachment, and whether the address is one of the contact's e-mails) with a confirm\_token, and sends nothing. Show the preview to the user; after they agree, call again with the same arguments and that confirm\_token. Send once (not in parallel). An invoice that was already sent is refused.
- `sevdesk_mark_invoice_sent`: Mark a draft invoice as sent. Record that a DRAFT invoice was sent outside sevdesk's e-mail (print, post, e-mail from elsewhere, downloaded PDF). This finalises it: the status changes from draft and sevdesk creates its report bookings. Nothing is delivered to anyone. Without confirm\_token it only returns a preview with a confirm\_token; call again with it after the user agrees. An invoice already sent is refused. sevdesk: PUT /Invoice/{invoiceId}/sendBy (sendDraft false).

### Your UsefulAPI plan (4)

- `sevdesk_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `sevdesk_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the sevdesk tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `sevdesk_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for sevdesk (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `sevdesk_cancel_subscription`: Cancel the paid plan. Cancel every paid sevdesk subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run sevdesk\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with sevdesk in Claude or ChatGPT?

See which invoices are still unpaid. Check bank balance and payments. Review receipts and bills by status. Look up a customer and add contact details. Prepare a draft invoice. See [what you can do](https://usefulapi.io/sevdesk/#uses) for the details.

### Is this an official sevdesk product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by sevdesk. The server calls the sevdesk API with your own sevdesk access, so it sees only the data that your account can see.

### How do I connect sevdesk to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **sevdesk by UsefulAPI** and the URL `https://sevdesk.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **sevDesk API token**. Then turn on **sevdesk by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http sevdesk https://sevdesk.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/sevdesk/#connect).

### How do I connect sevdesk to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **sevdesk by UsefulAPI** and the URL `https://sevdesk.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **sevDesk API token**. Then install **sevdesk by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted sevdesk MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **sevDesk API token**. See [Before you connect](https://usefulapi.io/sevdesk/#setup) for where to find it.

### Do I put my sevdesk key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **sevDesk API token**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my sevdesk credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the sevdesk API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in sevdesk.

### Can the AI change my sevdesk data?

Yes, if you approve it. 15 of the 40 sevdesk tools can create or change data. The other 25 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`sevdesk_usage_status` is free). They do not change the limits of the sevdesk API, which still apply. Each subscription covers this sevdesk server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `sevdesk_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `sevdesk_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `sevdesk_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a sevdesk tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `sevdesk_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [sevdesk MCP server page](https://usefulapi.io/sevdesk/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
