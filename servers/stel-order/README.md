# STEL Order MCP server

> Read clients, invoices, orders and stock; create or update clients, add contacts in STEL Order. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by STEL Order).

- Server URL: https://stel-order.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/stel-order/

## Connect STEL Order to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name STEL Order by UsefulAPI, URL https://stel-order.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=STEL%20Order%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fstel-order.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http stel-order https://stel-order.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install stel-order@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'STEL Order by UsefulAPI' https://stel-order.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add stel-order --url https://stel-order.usefulapi.io/mcp`, then `codex mcp login stel-order`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name STEL Order by UsefulAPI, URL https://stel-order.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name STEL Order by UsefulAPI, URL https://stel-order.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://stel-order.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **STEL Order APIKEY**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find it in STEL Order → **Functionalities → API** (create a new key or use an existing one). Use a superadmin account. Your key is used only to call the STEL Order API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- Which clients have unpaid invoice receipts that were due before today?
- Show the sales orders created this week and their status.
- What stock movements did we have in the main warehouse last month?
- Create a client called Acme Ltd with the email billing@acme.example.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this STEL Order server only.

## Tools (27)

### Read only (16)

- `stelorder_get_company`: Get company. Get the STEL Order company of this APIKEY: legal name, tax number, plan, subscription status, currency and time zone. Good first call. API: GET /app/company. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_clients`: List clients. List clients (customers) with their reference, legal name, tax number, contact details and rate. Filter by name, email, tax number or last change time. API: GET /app/clients. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_get_client`: Get a client. Get one client by id, with its addresses, rate and payment settings. API: GET /app/clients/{ID}. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_contacts`: List contacts. List contacts (people) with their name, email, phone and position. Filter by client (account\_id). Use IS\_NULL\_VALUE as account\_id for contacts with no client. API: GET /app/contacts. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_products`: List products. List products and services with their reference, name, description, barcode and inactive or composite flags. Filter by name, reference, category or change time. API: GET /app/products. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_get_product`: Get a product. Get one product or service by id, with its prices, tax and stock settings. API: GET /app/products/{ID}. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_sales_estimates`: List sales estimates. List sales estimates (quotes) with their reference, title, date, client and document state. Filter by date range, client or state. API: GET /app/salesEstimates. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_sales_orders`: List sales orders. List sales orders with their reference, title, date, client and document state. Filter by date range, client, state or parent document. API: GET /app/salesOrders. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_ordinary_invoices`: List ordinary invoices. List ordinary invoices with their reference, title, date, client and document state. For a specific client or period, supply account\_id and start\_date/end\_date rather than scanning every invoice. Returns 10 invoices per page by default; use limit (up to 500) and start offsets (start 10, 20, ...) to page through more. Repeated broad reads can be slow upstream; do not launch parallel full-history scans. For incremental synchronization use utc\_last\_modification\_date, or use stelorder\_get\_ordinary\_invoice for a known id. Sorting fields include date, reference and utc-last-modification-date. API: GET /app/ordinaryInvoices. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_get_ordinary_invoice`: Get an ordinary invoice. Get one ordinary invoice by id, with its lines, client, totals and tax. API: GET /app/ordinaryInvoices/{ID}. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_sales_delivery_notes`: List sales delivery notes. List sales delivery notes (albaranes de venta) with their reference, title, date, client, totals and document state. Find one by number with full\_reference (the number as shown, with its series) or reference (the number without the series), by date with start\_date/end\_date, or by client with account\_id (from stelorder\_list\_clients). Read one in full with stelorder\_get\_sales\_delivery\_note. API: GET /app/salesDeliveryNotes. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_get_sales_delivery_note`: Get a sales delivery note. Get one sales delivery note (albarán de venta) by id: lines (item, units, prices, warehouse), client, addresses, totals, tax breakdown and email status. The API has no PDF download; pdf-path is returned as STEL Order sends it (often empty). To email the document to the client, use stelorder\_send\_document; to change its lines, use stelorder\_update\_sales\_delivery\_note\_lines. API: GET /app/salesDeliveryNotes/{ID}. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_invoice_receipts`: List invoice receipts. List ordinary invoice receipts: the payment items of invoices, with amount, payment term date, paid and settled flags. Use paid=false and an end\_payment\_term\_date to find unpaid items that are due. API: GET /app/ordinaryInvoiceReceipts. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_warehouses`: List warehouses. List warehouses (stock locations) with their name, description and visibility. API: GET /app/warehouses. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_stock_movements`: List stock movements. List stock movements (stock in, out and transfers) with date, item, warehouses, employee and real stock before and after. Filter by item, warehouse, type or change time. API: GET /app/stockMovements. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_list_payment_options`: List payment options. List the payment options (formas de pago, for example transfer, cash, card) of the account. Use an id as payment\_option\_id in stelorder\_record\_invoice\_payment. API: GET /app/paymentOptions. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.

### Changes data (7)

- `stelorder_update_sales_delivery_note_lines`: Update sales delivery note lines. WRITE: change the lines of an existing sales delivery note (albarán de venta) and keep its reference, date, client and other fields. Change a line (units, price, discount, name, description) by line\_id (the id of a line from stelorder\_get\_sales\_delivery\_note), remove lines by line\_id, or add lines by item\_id (from stelorder\_list\_products). Lines you do not name stay as they are. Without confirm it only returns a preview (before, after, removed): show it to the user and call again with exactly the same changes, confirm=true and plan\_id from the preview. The call is refused if the note or the changes differ from the preview. STEL Order replaces the whole line list in one request; the server sends every kept line with its values and reads the note back to check it. Delivery notes move real stock in STEL Order, so changing units, items or warehouses of stock products can change stock. An invoice already made from this note does not change. Do not use it while someone edits the same note in the STEL Order app: the last write wins. Notes with lines of a type other than ITEM (for example components of a composite product) are refused: edit them in the STEL Order app. API: GET/PUT /app/salesDeliveryNotes/{ID}. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_create_client`: Create a client. WRITE: create one client in STEL Order. Only legal\_name is required. Creates a new record in the customer's account. API: POST /app/clients. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_update_client`: Update a client. WRITE: change fields of one existing client. Fields you leave out keep their values. Setting a field changes the live client record. API: PUT /app/clients/{ID}. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_create_contact`: Create a contact. WRITE: create one contact (a person) in STEL Order, optionally linked to a client with account\_id. API: POST /app/contacts. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_create_sales_estimate`: Create a sales estimate. WRITE: create one sales estimate (quote, presupuesto) for an EXISTING client with product lines (existing products or services: find them with stelorder\_list\_products; a client with stelorder\_list\_clients). Confirm the client, products, quantities and prices with the user before calling. The reference comes from the default serial unless you pass one; price, name, description and tax of a line default to the product's values. Returns the created estimate with its id, reference and totals. API: POST /app/salesEstimates. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_send_document`: Email a document. WRITE: STEL Order emails one document (for example a sales delivery note, invoice, estimate or order) from its own mail service. Without email it goes to the address of the document's client; with email it goes to that address. This sends a real email and is not retried, so confirm the document and the recipient with the user first and check the result before sending again. The API reference does not describe the email text or attachments. API: PUT /app/sendDocument/{ID}. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.
- `stelorder_record_invoice_payment`: Record an invoice payment. WRITE: record full payment (cobro) of one unpaid invoice receipt. Use the STEL Order app for partial payments. The tool returns the paid receipt and STEL Order's reported invoice balance when the observed change agrees with the payment amount. Find the receipt with stelorder\_list\_invoice\_receipts (paid=false) or stelorder\_get\_ordinary\_invoice. Without confirm it returns a preview: show it to the user, then call again with confirm=true, amount and receipt\_amount after the user agrees. API: GET/PUT /app/ordinaryInvoiceReceipts/{ID}. Usage limits: 60 calls per minute per key, and 300 (Lite), 1000 (Business) or 2000 (Pro) calls per day.

### Your UsefulAPI plan (4)

- `stelorder_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `stelorder_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the STEL Order tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `stelorder_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for STEL Order (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `stelorder_cancel_subscription`: Cancel the paid plan. Cancel every paid STEL Order subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run stelorder\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with STEL Order in Claude or ChatGPT?

Find unpaid invoice receipts that are due. Review sales orders of a period. Find a delivery note and email it to the client. Check stock movements in a warehouse. Add a client and a contact. Find a product by reference. See [what you can do](https://usefulapi.io/stel-order/#uses) for the details.

### Is this an official STEL Order product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by STEL Order. The server calls the STEL Order API with your own STEL Order access, so it sees only the data that your account can see.

### How do I connect STEL Order to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **STEL Order by UsefulAPI** and the URL `https://stel-order.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **STEL Order APIKEY**. Then turn on **STEL Order by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http stel-order https://stel-order.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/stel-order/#connect).

### How do I connect STEL Order to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **STEL Order by UsefulAPI** and the URL `https://stel-order.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **STEL Order APIKEY**. Then install **STEL Order by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted STEL Order MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **STEL Order APIKEY**. See [Before you connect](https://usefulapi.io/stel-order/#setup) for where to find it.

### Do I put my STEL Order key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **STEL Order APIKEY**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my STEL Order credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the STEL Order API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in STEL Order.

### Can the AI change my STEL Order data?

Yes, if you approve it. 7 of the 23 STEL Order tools can create or change data. The other 16 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`stelorder_usage_status` is free). They do not change the limits of the STEL Order API, which still apply. Each subscription covers this STEL Order server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `stelorder_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `stelorder_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `stelorder_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a STEL Order tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `stelorder_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [STEL Order MCP server page](https://usefulapi.io/stel-order/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
