# Factura.com MCP server

> Read CFDIs, clients and SAT status; create CFDIs, e-mail or cancel them in Factura.com. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Factura.com).

- Server URL: https://factura-com.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/factura-com/

## Connect Factura.com to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Factura.com by UsefulAPI, URL https://factura-com.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Factura.com%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffactura-com.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http factura-com https://factura-com.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install factura-com@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Factura.com by UsefulAPI' https://factura-com.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add factura-com --url https://factura-com.usefulapi.io/mcp`, then `codex mcp login factura-com`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Factura.com by UsefulAPI, URL https://factura-com.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Factura.com by UsefulAPI, URL https://factura-com.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://factura-com.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Factura.com API key**, **Factura.com secret key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

In Factura.com open **Desarrolladores → API → Datos de acceso** ([how to get the keys](https://factura.com/apidocs/primeros-pasos.html)); activate the API there if it is off. API access belongs to a Factura.com plan that includes the API. Choose Production for real CFDIs; the Sandbox is a separate account (request it at soporte@factura.com) whose CFDIs have no fiscal validity. Your keys are used only to call the Factura.com API on your behalf; they are never shown to anyone.

## Example requests

- List the CFDIs I issued in October 2026 and total them.
- Which clients have I invoiced the most this year?
- Create a client for RFC XAXX010101000 and draft an invoice for 3 hours of consulting at 1,200 MXN plus IVA (draft only, do not stamp).
- Is CFDI F693 still valid at the SAT, and can it be cancelled?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Factura.com server only.

## Tools (21)

### Read only (11)

- `facturacom_get_account`: Get account (issuer company). The Factura.com company (issuer) these API keys belong to: uid, legal name (razon social), RFC, tax regime, address and e-mail. The API keys, certificate and key file names are never returned.
- `facturacom_list_clients`: List clients (receptores). List the clients (CFDI receivers) in the catalog: UID, legal name, RFC, tax regime, postal code, default CFDI use, contact e-mails and how many CFDIs each has. Filter by legal name (partial) or RFC. A CFDI is created against a client UID.
- `facturacom_get_client`: Get client. One client by its UID or by its RFC (if several clients share an RFC, pass the UID). Returns the fiscal data, contact e-mails and bank accounts on file. GET /v1/clients/{uid or rfc}.
- `facturacom_list_products`: List products and services. List the product/service catalog: uid, name, price (without IVA), SKU, unit and SAT keys. Filter by name, exact price or SAT product key.
- `facturacom_get_product`: Get product. One product/service of the catalog by its uid.
- `facturacom_list_series`: List series and folios. List the document series: SerieID, name, type (factura, pago, nota\_credito, ...) and status. A CFDI is stamped with a series id, and the series type must match the document type.
- `facturacom_list_cfdis`: List CFDIs. List issued CFDIs (invoices), newest first, with UUID, UID, folio, stamp date, receiver RFC and name, subtotal, total and status. Filter by month, year and receiver RFC. Read-only (the API uses POST for the search).
- `facturacom_get_cfdi`: Get CFDI. Look up one issued CFDI by its Factura.com UID, its SAT UUID (folio fiscal), its folio (series letter + number, e.g. F693) or your own order number (NumOrder).
- `facturacom_get_cancellation_status`: Get CFDI cancellation status. The SAT status of a CFDI: Vigente or Cancelado, whether it can be cancelled and the cancellation status (some need the receiver's acceptance). The SAT service can lag, so a cancelled CFDI may still show Vigente for a while.
- `facturacom_download_cfdi_xml`: Download CFDI XML. The XML of an issued CFDI, returned as text (it can be saved as the legal XML file). PDFs are not offered here.
- `facturacom_list_drafts`: List CFDI drafts. List the CFDI drafts (borradores): documents saved without being stamped, for example after a stamping error. Each draft carries the data it was saved with.

### Changes data (6)

- `facturacom_create_client`: Create client. WRITE: add a new client (CFDI receiver) to the catalog. Needs RFC, legal name, postal code, e-mail and regime key; it does not issue or send any invoice. Not idempotent: the same RFC can be registered more than once.
- `facturacom_update_client`: Update client. WRITE: update a client in the catalog. The API replaces the record, so send ALL required fields again (rfc, razons, codpos, email, regimen, pais) plus any optional ones you want kept (read the client first). Existing CFDIs are not changed.
- `facturacom_create_product`: Create product. WRITE: add a product or service to the catalog. Prices are WITHOUT IVA; the SAT product key and unit key must come from the official SAT catalogs. It does not issue any invoice. Not idempotent.
- `facturacom_create_cfdi`: Create (stamp) a CFDI. WRITE, FISCALLY BINDING: stamps a CFDI 4.0 with the SAT for an existing client and series. A stamped invoice is a legal document: it can only be undone by cancelling it (some need the receiver's acceptance). In the sandbox the CFDI has no fiscal validity. Set draft=true to save it as a draft WITHOUT stamping. Taxes are computed here from each line's `iva` (default 16%). The CFDI is NOT e-mailed to the client unless send\_email=true. Amounts are WITHOUT taxes. Get the client UID from facturacom\_list\_clients and the series id from facturacom\_list\_series. Not idempotent: use num\_order to avoid duplicates (the API refuses a repeated folio/order).
- `facturacom_send_cfdi_email`: E-mail a CFDI to the client. WRITE: Factura.com e-mails the issued CFDI (PDF and XML) to the e-mail addresses on the client's record. This sends a message to a customer, and each call sends it again.
- `facturacom_cancel_cfdi`: Cancel a CFDI. WRITE, IRREVERSIBLE: asks the SAT to cancel an issued CFDI. Reasons: 01 issued with errors, WITH a replacement (folio\_sustituto = UUID of the CFDI that replaces it, issue that one first); 02 issued with errors, no replacement; 03 the operation did not take place; 04 operation included in a global invoice. Some CFDIs only cancel after the receiver accepts; check facturacom\_get\_cancellation\_status afterwards.

### Your UsefulAPI plan (4)

- `facturacom_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `facturacom_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Factura.com tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `facturacom_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Factura.com (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `facturacom_cancel_subscription`: Cancel the paid plan. Cancel every paid Factura.com subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run facturacom\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Factura.com in Claude or ChatGPT?

Total the CFDIs of a month. Check a CFDI at the SAT. Find a client and its fiscal data. Save a CFDI draft for review. Stamp a CFDI and e-mail it to the client. Cancel an issued CFDI. See [what you can do](https://usefulapi.io/factura-com/#uses) for the details.

### Is this an official Factura.com product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Factura.com. The server calls the Factura.com API with your own Factura.com access, so it sees only the data that your account can see.

### How do I connect Factura.com to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Factura.com by UsefulAPI** and the URL `https://factura-com.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Factura.com API key**, **Factura.com secret key** and **Environment**. Then turn on **Factura.com by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http factura-com https://factura-com.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/factura-com/#connect).

### How do I connect Factura.com to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Factura.com by UsefulAPI** and the URL `https://factura-com.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Factura.com API key**, **Factura.com secret key** and **Environment**. Then install **Factura.com by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Factura.com MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Factura.com API key**, **Factura.com secret key** and **Environment**. See [Before you connect](https://usefulapi.io/factura-com/#setup) for where to find them.

### Do I put my Factura.com key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Factura.com API key**, **Factura.com secret key** and **Environment**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Factura.com credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Factura.com API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Factura.com.

### Can the AI change my Factura.com data?

Yes, if you approve it. 6 of the 17 Factura.com tools can create or change data. The other 11 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`facturacom_usage_status` is free). They do not change the limits of the Factura.com API, which still apply. Each subscription covers this Factura.com server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `facturacom_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `facturacom_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `facturacom_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Factura.com tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `facturacom_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Factura.com MCP server page](https://usefulapi.io/factura-com/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
