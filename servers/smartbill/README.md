# SmartBill MCP server

> Read SmartBill series, taxes, stock, clients and products; draft and issue invoices and estimates. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by SmartBill).

- Server URL: https://smartbill.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/smartbill/

## Connect SmartBill to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name SmartBill by UsefulAPI, URL https://smartbill.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=SmartBill%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fsmartbill.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http smartbill https://smartbill.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install smartbill@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'SmartBill by UsefulAPI' https://smartbill.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add smartbill --url https://smartbill.usefulapi.io/mcp`, then `codex mcp login smartbill`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name SmartBill by UsefulAPI, URL https://smartbill.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name SmartBill by UsefulAPI, URL https://smartbill.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://smartbill.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartBill account email**, **API token (V1)** and **Company CIF**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find the **Email**, **Token** and **CIF** in SmartBill Cloud under **Integrari → API** ([cloud.smartbill.ro/core/integrari](https://cloud.smartbill.ro/core/integrari/)). The optional **API V3 token** from the same page unlocks the client, supplier, product and warehouse lists. The API is part of selected SmartBill plans. Your credentials are used only to call the SmartBill API on your behalf; they are never shown to anyone.

## Example requests

- Has invoice FCT 0042 been paid, and how much is still owed?
- Which VAT rates are set up in my billing account?
- How much stock do we have in each warehouse today?
- Find the client Acme SRL and show me their details.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this SmartBill server only.

## Tools (27)

### Read only (13)

- `smartbill_list_series`: List document series. List the document series configured in SmartBill Cloud with their next number. Invoice and proforma tools need a series name from here. type: f = invoice series, p = proforma, c = receipt (chitanta); omit for all.
- `smartbill_list_taxes`: List VAT rates (V1). List the VAT rates configured in the account (name and percentage). Use the name as tax\_name and the percentage as tax\_percentage on document lines. Works without a V3 token.
- `smartbill_get_stock`: Get stock levels. Stock quantities per warehouse as of a date (needs the SmartBill stock module). Optional filters: warehouse\_name (case-sensitive), product\_name, product\_code. No filters = all products in all warehouses. Paged by product rows: limit (default 25, max 100) and offset (default 0); the reply gives total, returned and next\_offset (pass it as offset, null on the last page).
- `smartbill_get_invoice_payment_status`: Get invoice payment status. Whether an invoice is paid and how much remains: invoiceTotalAmount, paidAmount, unpaidAmount and the paid flag.
- `smartbill_get_estimate_invoices`: Get invoices of a proforma. Whether a proforma was invoiced and the invoices (series, number) made from it. A draft invoice shows with an empty number.
- `smartbill_list_clients`: List or search clients. List clients from the SmartBill client list, optionally filtered by name (partial, case-insensitive), internal code (exact) or CIF (exact). Needs the API V3 token. Cursor paged: pass the reply's next\_args as the next call's arguments.
- `smartbill_get_client`: Get a client. One client by V3 id (cus\_...): name, CIF, address, bank, contact, VAT-payer flag and delivery addresses. Needs the API V3 token.
- `smartbill_list_suppliers`: List or search suppliers. List suppliers, optionally filtered by name (partial), internal code (exact) or CIF (exact). Needs the API V3 token. Cursor paged: pass the reply's next\_args as the next call's arguments.
- `smartbill_get_supplier`: Get a supplier. One supplier by V3 id (sup\_...). Needs the API V3 token.
- `smartbill_list_products`: List or search products and services. List the product and service catalog (price, unit, VAT rate, currency), optionally filtered by name (whole-word match) or internal code (exact). Needs the API V3 token. Cursor paged: pass the reply's next\_args as the next call's arguments.
- `smartbill_get_product`: Get a product or service. One product or service by V3 id (prod\_...). Needs the API V3 token.
- `smartbill_list_warehouses`: List warehouses. List warehouses (name, type en gros / en detail, keeper, address). Needs the API V3 token. Cursor paged: pass the reply's next\_args as the next call's arguments.
- `smartbill_list_vat_rates`: List VAT rates (V3). List VAT rates with ids, name, percentage and reverse-charge flag. Filter by name (partial) or percentage (exact). Needs the API V3 token (smartbill\_list\_taxes does the same without it). Cursor paged: pass the reply's next\_args as the next call's arguments.

### Changes data (10)

- `smartbill_create_invoice`: Create an invoice. Create an invoice for a client with product/service lines. By default it is saved as a DRAFT (no number) for review in SmartBill Cloud. With draft=false the invoice is ISSUED: it takes the next number of the series, cannot be deleted or edited through this server, can only be cancelled or reversed (storno), and, depending on the account's e-Factura setup, may be transmitted to ANAF. Confirm every field with the user before draft=false. Returns series, number, documentId, documentUrl (needs login) and documentViewUrl (public PDF link).
- `smartbill_create_invoice_from_estimate`: Create an invoice from a proforma. Create an invoice from an existing proforma (client and lines are copied from it). Default is a DRAFT; with draft=false the invoice is ISSUED with the next number of the series and may be transmitted to e-Factura / ANAF. Stock is not discharged. POST /invoice/v2 (useEstimateDetails).
- `smartbill_create_estimate`: Create a proforma. Create a proforma (estimate) for a client with product/service lines. Default is a DRAFT (no number); with draft=false it takes the next number of the proforma series. A proforma is not a fiscal invoice. Returns series, number, documentId and links.
- `smartbill_reverse_invoice`: Reverse an invoice (storno). ISSUE a storno (credit) invoice that reverses an issued invoice. It takes the next number, an invoice can be reversed only once, and the storno cannot be undone; it may be transmitted to e-Factura / ANAF. Confirm the exact series and number with the user first.
- `smartbill_cancel_invoice`: Cancel an invoice. Cancel an existing invoice (it stays in the books as cancelled; smartbill\_restore\_invoice undoes it). Changes the document's fiscal status, so confirm with the user.
- `smartbill_restore_invoice`: Restore a cancelled invoice. Restore an invoice that was cancelled, making it active again.
- `smartbill_cancel_estimate`: Cancel a proforma. Cancel an existing proforma (smartbill\_restore\_estimate undoes it).
- `smartbill_restore_estimate`: Restore a cancelled proforma. Restore a proforma that was cancelled.
- `smartbill_record_invoice_payment`: Record a payment against invoices. Record a collection (incasare) against one or more issued invoices; client and amount are taken from the invoices. With value (single invoice only) a partial payment is recorded. type Chitanta issues a numbered RECEIPT on receipt\_series (cannot be undone from this server); the other types (Card, Ordin plata, ...) record the payment without a document. It changes the invoice's paid status in the books: confirm with the user. Fiscal receipts (Bon) are not supported.
- `smartbill_send_document`: Email an invoice or proforma. Send an issued invoice or proforma by email from SmartBill. This EMAILS A THIRD PARTY and cannot be recalled. Without `to` it goes to the client's email on the document; without subject/body\_text the account's email template is used. Confirm the recipient with the user first.

### Your UsefulAPI plan (4)

- `smartbill_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `smartbill_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the SmartBill tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `smartbill_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for SmartBill (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `smartbill_cancel_subscription`: Cancel the paid plan. Cancel every paid SmartBill subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run smartbill\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with SmartBill in Claude or ChatGPT?

Check invoice payments and proforma invoicing status. Check stock levels per warehouse. Look up clients, suppliers and products. Check document series and VAT rates. Draft an invoice or proforma for a client. Record a payment, email, cancel or reverse an invoice. See [what you can do](https://usefulapi.io/smartbill/#uses) for the details.

### Is this an official SmartBill product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by SmartBill. The server calls the SmartBill API with your own SmartBill access, so it sees only the data that your account can see.

### How do I connect SmartBill to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **SmartBill by UsefulAPI** and the URL `https://smartbill.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **SmartBill account email**, **API token (V1)** and **Company CIF**. Then turn on **SmartBill by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http smartbill https://smartbill.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/smartbill/#connect).

### How do I connect SmartBill to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **SmartBill by UsefulAPI** and the URL `https://smartbill.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **SmartBill account email**, **API token (V1)** and **Company CIF**. Then install **SmartBill by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted SmartBill MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **SmartBill account email**, **API token (V1)** and **Company CIF**. See [Before you connect](https://usefulapi.io/smartbill/#setup) for where to find them.

### Do I put my SmartBill key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **SmartBill account email**, **API token (V1)** and **Company CIF**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my SmartBill credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the SmartBill API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in SmartBill.

### Can the AI change my SmartBill data?

Yes, if you approve it. 10 of the 23 SmartBill tools can create or change data. The other 13 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`smartbill_usage_status` is free). They do not change the limits of the SmartBill API, which still apply. Each subscription covers this SmartBill server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `smartbill_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `smartbill_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `smartbill_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a SmartBill tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `smartbill_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [SmartBill MCP server page](https://usefulapi.io/smartbill/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
