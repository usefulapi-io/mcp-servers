# tefacturo MCP server

> Read SUNAT status, XML, PDF and CDR; emit invoices, receipts, notes and voids in tefacturo. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by tefacturo).

- Server URL: https://tefacturo.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/tefacturo/

## Connect tefacturo to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name tefacturo by UsefulAPI, URL https://tefacturo.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=tefacturo%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftefacturo.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http tefacturo https://tefacturo.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install tefacturo@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'tefacturo by UsefulAPI' https://tefacturo.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add tefacturo --url https://tefacturo.usefulapi.io/mcp`, then `codex mcp login tefacturo`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name tefacturo by UsefulAPI, URL https://tefacturo.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name tefacturo by UsefulAPI, URL https://tefacturo.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://tefacturo.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RUC of the company (11 digits)**, **tefacturo user email** and **tefacturo clave (password)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your company's tefacturo account owner or the Close2u team creates the user and the clave. This server uses the login only to call the tefacturo API for your company and to derive a private account id. The clave is sent only to tefacturo's login endpoint.

## Example requests

- Show the SUNAT status of invoice FFA2-15.
- Get the PDF of receipt BBV5-4 so I can send it to the customer.
- Preview this invoice layout before we file it with SUNAT.
- Get the SUNAT receipt (CDR) of invoice FFA2-15 for our records.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this tefacturo server only.

## Tools (14)

### Read only (5)

- `tefacturo_get_status`: Get document status. Get the three states of one issued document: SUNAT answer (estadoSunat), declaration (estadoComprobante) and mail delivery (estadoEntrega), with the declaration text. Use it before a document is sent again. Read-only.
- `tefacturo_get_xml`: Get document XML. Get the signed UBL XML of one issued document. The reply holds xmlFirma, the XML in base64, and hashCode (may be null). Read-only.
- `tefacturo_get_pdf`: Get document PDF. Get the printed PDF of one issued document, as a base64 string (decode it to a .pdf file). Read-only.
- `tefacturo_get_cdr`: Get SUNAT receipt (CDR). Get the SUNAT receipt (CDR) of one document as a base64 ZIP that holds an XML answer from SUNAT. The CDR proves SUNAT accepted the document. Read-only.
- `tefacturo_preview_document`: Preview a document. Render a PDF preview of a document from its JSON, without a number and without a SUNAT filing (the tool sets datosDocumento.numero to 0). Use it to check the layout before tefacturo\_emit\_invoice. Read-only. Returns base64Pdf.

### Changes data (5)

- `tefacturo_emit_invoice`: Emit an invoice (files with SUNAT). SUNAT FILING, IRREVERSIBLE: files a new invoice (factura, type 01) with SUNAT for this login's RUC. The numero must be new: check the series with tefacturo\_get\_status first. Use tefacturo\_preview\_document to check the layout first. Use the same JSON as the tefacturo docs for this document (close2u, datosDocumento, detalleDocumento, emisor, receptor, informacionAdicional). The emisor.numeroDocumentoIdentidad must be this login's RUC; the tool sets it and rejects another RUC.
- `tefacturo_emit_receipt`: Emit a receipt (files with SUNAT). SUNAT FILING, IRREVERSIBLE: files a new receipt (boleta de venta, type 03) for a consumer with SUNAT, through the daily summary. The numero must be new: check the series with tefacturo\_get\_status first. Use the same JSON as the tefacturo docs for this document (close2u, datosDocumento, detalleDocumento, emisor, receptor, informacionAdicional). The emisor.numeroDocumentoIdentidad must be this login's RUC; the tool sets it and rejects another RUC.
- `tefacturo_emit_credit_note`: Emit a credit note (files with SUNAT). SUNAT FILING, IRREVERSIBLE: files a credit note (nota de crédito, type 07) that adjusts an earlier invoice or receipt. The payload must name the original document in comprobanteAjustado and a motivo. Use the same JSON as the tefacturo docs for this document (close2u, datosDocumento, detalleDocumento, emisor, receptor, informacionAdicional). The emisor.numeroDocumentoIdentidad must be this login's RUC; the tool sets it and rejects another RUC.
- `tefacturo_emit_debit_note`: Emit a debit note (files with SUNAT). SUNAT FILING, IRREVERSIBLE: files a debit note (nota de débito, type 08) that adds a charge to an earlier invoice or receipt. The payload must name the original document in comprobanteAjustado and a motivo. Use the same JSON as the tefacturo docs for this document (close2u, datosDocumento, detalleDocumento, emisor, receptor, informacionAdicional). The emisor.numeroDocumentoIdentidad must be this login's RUC; the tool sets it and rejects another RUC.
- `tefacturo_void_documents`: Void documents (files with SUNAT). SUNAT FILING, IRREVERSIBLE: sends a voiding summary (resumen de baja) that cancels issued invoices or receipts. The payload holds fechaGeneracion, fechaDocumentoBaja and resumenBajaItemList (serie, numero, tipoComprobante 01 or 03, motivo). SUNAT processes it later: check it with tefacturo\_get\_status. Use the same JSON as the tefacturo docs for this document (close2u, datosDocumento, detalleDocumento, emisor, receptor, informacionAdicional). The emisor.numeroDocumentoIdentidad must be this login's RUC; the tool sets it and rejects another RUC.

### Your UsefulAPI plan (4)

- `tefacturo_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `tefacturo_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the tefacturo tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `tefacturo_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for tefacturo (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `tefacturo_cancel_subscription`: Cancel the paid plan. Cancel every paid tefacturo subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run tefacturo\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with tefacturo in Claude or ChatGPT?

Check the SUNAT status of a document before resending it. Get the PDF or the XML of an issued document. Keep the SUNAT receipt of each accepted document. Preview an invoice layout before you file it. File a new invoice or receipt with SUNAT. Correct a filed document with a note or a voiding summary. See [what you can do](https://usefulapi.io/tefacturo/#uses) for the details.

### Is this an official tefacturo product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by tefacturo. The server calls the tefacturo API with your own tefacturo access, so it sees only the data that your account can see.

### How do I connect tefacturo to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **tefacturo by UsefulAPI** and the URL `https://tefacturo.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **RUC of the company (11 digits)**, **tefacturo user email** and **tefacturo clave (password)**. Then turn on **tefacturo by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http tefacturo https://tefacturo.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/tefacturo/#connect).

### How do I connect tefacturo to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **tefacturo by UsefulAPI** and the URL `https://tefacturo.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **RUC of the company (11 digits)**, **tefacturo user email** and **tefacturo clave (password)**. Then install **tefacturo by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted tefacturo MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **RUC of the company (11 digits)**, **tefacturo user email** and **tefacturo clave (password)**. See [Before you connect](https://usefulapi.io/tefacturo/#setup) for where to find them.

### Do I put my tefacturo key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **RUC of the company (11 digits)**, **tefacturo user email** and **tefacturo clave (password)**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my tefacturo credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the tefacturo API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in tefacturo.

### Can the AI change my tefacturo data?

Yes, if you approve it. 5 of the 10 tefacturo tools can create or change data. The other 5 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`tefacturo_usage_status` is free). They do not change the limits of the tefacturo API, which still apply. Each subscription covers this tefacturo server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `tefacturo_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `tefacturo_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `tefacturo_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a tefacturo tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `tefacturo_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [tefacturo MCP server page](https://usefulapi.io/tefacturo/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
