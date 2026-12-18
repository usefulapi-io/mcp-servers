# Oblio MCP server

> Read Oblio clients, products and documents; create proformas, issue, collect and cancel invoices. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Oblio).

- Server URL: https://oblio.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/oblio/

## Connect Oblio to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Oblio by UsefulAPI, URL https://oblio.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Oblio%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Foblio.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http oblio https://oblio.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install oblio@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Oblio by UsefulAPI' https://oblio.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add oblio --url https://oblio.usefulapi.io/mcp`, then `codex mcp login oblio`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Oblio by UsefulAPI, URL https://oblio.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Oblio by UsefulAPI, URL https://oblio.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://oblio.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Oblio login e-mail** and **Oblio API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Your e-mail is the one you log in to Oblio with. The API secret is the token under **Setari \> Date Cont** in [Oblio.eu](https://www.oblio.eu); it changes whenever the Oblio password is reset. The secret is only used to call the Oblio API on your behalf and is never shown to anyone. Issuing, cancelling and sending invoices are fiscal actions: they always need your confirmation.

## Example requests

- Which of my invoices from this month have not been collected yet?
- Show invoices issued to client Acme SRL since January.
- Which document series do I have and what is the next number in each?
- Which products are in my catalog, with their prices and VAT rates?

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Oblio server only.

## Tools (22)

### Read only (10)

- `oblio_list_companies`: List companies. The companies (CIF, name, your access level) linked to the connected Oblio account. Good first call: every other tool needs a CIF from here.
- `oblio_list_vat_rates`: List VAT rates. VAT rates (name, percent, default) of a company; use the name and percent on document lines.
- `oblio_list_series`: List document series. Document series of a company (type Factura/Proforma/Aviz, name, start, next number, default). Use the name as series\_name.
- `oblio_list_languages`: List document languages. Foreign languages a company can issue documents in (code, name).
- `oblio_list_management`: List stock managements. Stock managements (gestiuni) of a company with their work point and type; works only when stock is enabled.
- `oblio_list_clients`: List or search clients. Clients of a company, optionally filtered by name or client CIF. Up to 250 per page: pass next\_offset as offset for the next page.
- `oblio_list_products`: List or search products. Products and services of a company with unit, price, VAT and (with stock) quantities. limit products per reply (1-250, default 100; fields without a value are left out): pass next\_offset as offset for the next ones. GET /api/nomenclature/products (Oblio sends 250 per request; the tool picks the rows for offset and limit).
- `oblio_get_document`: Get a document. One invoice, proforma or notice by series and number: type, series, number, link to the PDF and (invoices) the collections.
- `oblio_list_invoices`: List invoices. Invoices of a company with filters (series, number, dates, client, draft/canceled/collected), newest first by default. Optional products, collections and e-Factura (SPV) status per invoice. Pass next\_offset as offset for the next page.
- `oblio_list_webhooks`: List webhooks. The webhook subscriptions of the account (id, CIF, topic, endpoint).

### Changes data (8)

- `oblio_create_proforma`: Create a proforma. Create a PROFORMA (not a fiscal invoice; the preferred first step). It takes the next number of the series immediately, there is no draft state, and Oblio sends no e-mail. Check client, lines, VAT (oblio\_list\_vat\_rates) and series (oblio\_list\_series) first. Returns the series, number and a PDF link. Not retried: if the reply is an error, look in Oblio before repeating.
- `oblio_issue_invoice`: Issue an invoice (fiscal, irreversible). ISSUE a real INVOICE. This is a legal fiscal document: it takes the next number in the series at once, there is no draft state, it cannot be edited, and it can only be cancelled afterwards (it may also be sent to ANAF e-Factura / SPV, automatically if the account is set up so). Needs confirm: true, an idempotency\_key, and the user's explicit approval of the exact client, lines, totals and series. Optionally base it on a proforma or notice (reference\_document), record the payment at once (collect) or set the delivery date. Not retried: if the reply is an error, look in Oblio before repeating. Oblio never e-mails the client from this tool.
- `oblio_collect_invoice`: Record an invoice payment (collect). Record that an issued invoice was paid (receipt, bank order, card...). Changes the invoice's paid status and is not reversible from the API. Needs confirm: true and the user's approval of the amount. Not retried.
- `oblio_cancel_document`: Cancel a document (fiscal). CANCEL an invoice, proforma or notice. A cancelled invoice stays in the series but is void; if it was already sent to e-Factura / SPV, check the SPV side as well. Needs confirm: true and the user's approval. Not retried.
- `oblio_restore_document`: Restore a cancelled document (fiscal). Restore a previously CANCELLED invoice, proforma or notice. Needs confirm: true and the user's approval. Not retried.
- `oblio_send_einvoice_to_spv`: Send an invoice to e-Factura (SPV). SEND an issued invoice to ANAF e-Factura (SPV). Irreversible: a document accepted by ANAF cannot be withdrawn from this API. Needs confirm: true and the user's approval. Not retried: check the status with oblio\_list\_invoices (with\_einvoice\_status) before repeating. Returns text, sent and a code (-1 not sent, 2 errors, 0 processing, 1 sent).
- `oblio_create_webhook`: Create a webhook. Subscribe an HTTPS endpoint to an Oblio event (stock changes, drafts/updates/cancellations of documents, collections). Oblio will POST account data to that URL, so only use an endpoint the user named and controls; it must answer 200 with the base64 of the X-Oblio-Request-Id header. Needs confirm: true.
- `oblio_delete_webhook`: Delete a webhook. Delete a webhook subscription by id (from oblio\_list\_webhooks). Needs confirm: true.

### Your UsefulAPI plan (4)

- `oblio_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `oblio_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Oblio tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `oblio_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Oblio (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `oblio_cancel_subscription`: Cancel the paid plan. Cancel every paid Oblio subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run oblio\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Oblio in Claude or ChatGPT?

Find invoices that are not collected yet. Show the invoices issued to one client. Check document series, VAT rates and products. Create a proforma for a client. Issue an invoice and record its payment. Send an e-invoice, or cancel or restore a document. See [what you can do](https://usefulapi.io/oblio/#uses) for the details.

### Is this an official Oblio product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Oblio. The server calls the Oblio API with your own Oblio access, so it sees only the data that your account can see.

### How do I connect Oblio to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Oblio by UsefulAPI** and the URL `https://oblio.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Oblio login e-mail** and **Oblio API secret**. Then turn on **Oblio by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http oblio https://oblio.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/oblio/#connect).

### How do I connect Oblio to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Oblio by UsefulAPI** and the URL `https://oblio.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Oblio login e-mail** and **Oblio API secret**. Then install **Oblio by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Oblio MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Oblio login e-mail** and **Oblio API secret**. See [Before you connect](https://usefulapi.io/oblio/#setup) for where to find them.

### Do I put my Oblio key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Oblio login e-mail** and **Oblio API secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Oblio credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Oblio API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Oblio.

### Can the AI change my Oblio data?

Yes, if you approve it. 8 of the 18 Oblio tools can create or change data. The other 10 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`oblio_usage_status` is free). They do not change the limits of the Oblio API, which still apply. Each subscription covers this Oblio server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `oblio_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `oblio_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `oblio_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Oblio tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `oblio_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Oblio MCP server page](https://usefulapi.io/oblio/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
