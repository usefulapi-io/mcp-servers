# Bsale MCP server

> Read Bsale products, documents and stock; manage customers, prices, receipts and payments. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Bsale).

- Server URL: https://bsale.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/bsale/

## Connect Bsale to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Bsale by UsefulAPI, URL https://bsale.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bsale%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fbsale.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http bsale https://bsale.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install bsale@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Bsale by UsefulAPI' https://bsale.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add bsale --url https://bsale.usefulapi.io/mcp`, then `codex mcp login bsale`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Bsale by UsefulAPI, URL https://bsale.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Bsale by UsefulAPI, URL https://bsale.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://bsale.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bsale access token** and **Country**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Bsale does not show the token in the app: ask for a dedicated token for this UsefulAPI connection by email at **ayuda@bsale.app** (from the account owner's address), or use a sandbox token from a free Bsale test account. The token acts with the permissions of the Bsale user it was issued for. Customer, document and stock records you request pass to your chosen AI client and its LLM provider. When requested, tools can create/update customers, change prices, receive stock and record payments; they do not charge a card. Ask Bsale to revoke or replace the token to stop vendor access. Billing follows the verified Bsale company and API host.

## Example requests

- How much did we sell last month, by document type and branch?
- Which products are low on stock in my main branch?
- Does client 12.345.678-9 have unpaid invoices?
- Show the details of invoice number 4521.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per Bsale company and API host, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per Bsale company and API host, 100,000 tool calls / month
- Max: $95/mo · $950/yr per Bsale company and API host, 1,000,000 tool calls / month

Each paid plan covers this Bsale server only.

## Tools (30)

### Read only (20)

- `bsale_list_documents`: List documents (sales). List issued documents (boletas, facturas, notas de credito, guias...) newest-first as Bsale returns them, with number, dates, net/tax/total amounts, state, SII status and public PDF link. Filter by emission date range, document type, client, office, folio number or SII code. Use expand (details, payments, client, office, document\_type) to embed related data.
- `bsale_get_document`: Get document. One document by id with its amounts, dates, state and links. Use expand=\[details,payments,client,office,document\_type,references,sellers\] to include line items, payments and related records.
- `bsale_sales_summary`: Sales summary. Totals of sales documents (net, tax, total, count) by month, document type and office for a date range; set per\_document to list each document instead. Good for 'how much did we sell in September?'.
- `bsale_list_returns`: List returns. List returns (devoluciones) with date, motive, amounts and the credit note issued. Use expand=\[reference\_document,credit\_note,details\] for more.
- `bsale_list_document_types`: List document types. List document types (boleta, factura, nota de credito, guia de despacho...) with their id and tax (SII) code. Use the id when filtering documents.
- `bsale_list_clients`: List clients. List customers with name, tax id (code), email, phone, address, credit limit and loyalty points. Filter by tax id, name, last name or email.
- `bsale_get_client`: Get client. One customer by id. Use expand=\[contacts,attributes,addresses\] to include contacts and extra attributes.
- `bsale_client_unpaid_documents`: Client unpaid documents. A client's receivables: overdue and upcoming debt, total owed, and the unpaid documents with amounts. Give client\_id or client\_code.
- `bsale_list_products`: List products. List products and services (name, description, class, stock control, state). SKUs live on variants: see bsale\_list\_variants.
- `bsale_get_product`: Get product. One product by id; expand=\[product\_type\] adds the type.
- `bsale_list_variants`: List variants (SKUs). List product variants, the sellable SKUs: description, SKU code, barcode, stock settings and product link. Search by SKU code, barcode, description or product id.
- `bsale_get_variant`: Get variant. One variant (SKU) by id; expand=\[product\] embeds the product.
- `bsale_list_stocks`: List stock levels. Stock per variant and office: quantity, reserved and available. Filter by office, variant id, SKU code or barcode (for a pack give a variant filter plus office\_id). expand=\[variant,office\] adds names.
- `bsale_list_price_lists`: List price lists. List price lists with name, currency and state. Use the id with bsale\_list\_price\_list\_details.
- `bsale_list_price_list_details`: List price list prices. Prices in one price list: the net price (variantValue) and price with taxes per variant, plus the detail id needed to change a price. Filter by variant id, SKU code or barcode.
- `bsale_list_payments`: List payments. List payments received (amount, date, payment type, document, office, user). Filter by payment date, document id, or document tax code plus folio number.
- `bsale_list_payment_types`: List payment types. List payment methods (cash, card, transfer, credit...) with their id. The id is needed to record a payment.
- `bsale_list_offices`: List offices (branches). List branches (sucursales) with name, address and cost center. Use the id for stock and document filters.
- `bsale_list_users`: List users (sellers). List Bsale users (sellers/cashiers) with name and office.
- `bsale_user_sales_summary`: Sales by seller. Sales and tax subtotal per seller for a date range (default: today, UTC), or for one user.

### Changes data (6)

- `bsale_create_client`: Create client. WRITE: create a new customer in Bsale (it is visible to every user of the instance). Give at least a first name or a company. Bsale rejects a second client with the same tax id.
- `bsale_update_client`: Update client. WRITE: change fields of an existing customer; only the fields you pass are sent. This overwrites the stored values.
- `bsale_update_price`: Update price list price. WRITE: set the net price (variantValue, without taxes) of one variant in a price list. This changes what Bsale charges on new sales using that list. Get detail\_id from bsale\_list\_price\_list\_details.
- `bsale_create_stock_reception`: Receive stock. WRITE: record a stock reception (ingreso de stock) that ADDS quantities to an office's inventory. Each line names the variant by id, SKU code or barcode, with quantity and unit cost. It changes stock levels and cost; Bsale has no undo through this API, so confirm the numbers first.
- `bsale_create_payment`: Record payment. WRITE: record a payment against an issued document (normally a credit sale that is still unpaid). It changes the document's receivable balance in the books and cannot be removed through this API. Check the amount with bsale\_client\_unpaid\_documents first and get payment\_type\_id from bsale\_list\_payment\_types.
- `bsale_create_internal_document`: Create internal document. WRITE: create an internal, non-tax document in Bsale, such as a sales note (nota de venta), a quote (cotización) or a custom type like a workshop order, with a client and product lines. Electronic documents and types with a tax code (boleta, factura, notes, guías) are refused. The first call, without confirm\_token, only returns a preview, a reference and a confirm\_token and creates nothing. Show the preview to the user; after they agree, call again with the same arguments plus the reference, emission\_date and confirm\_token of the preview. Stock is not deducted and no email is sent. This API tool cannot delete the document. Get document\_type\_id from bsale\_list\_document\_types.

### Your UsefulAPI plan (4)

- `bsale_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `bsale_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Bsale tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `bsale_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Bsale (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `bsale_cancel_subscription`: Cancel the paid plan. Cancel every paid Bsale subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run bsale\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Bsale in Claude or ChatGPT?

Review sales by branch. Find stock shortages. Check customer receivables. Record a payment. See [what you can do](https://usefulapi.io/bsale/#uses) for the details.

### Is this an official Bsale product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Bsale. The server calls the Bsale API with your own Bsale access, so it sees only the data that your account can see.

### How do I connect Bsale to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Bsale by UsefulAPI** and the URL `https://bsale.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Bsale access token** and **Country**. Then turn on **Bsale by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http bsale https://bsale.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/bsale/#connect).

### How do I connect Bsale to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Bsale by UsefulAPI** and the URL `https://bsale.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Bsale access token** and **Country**. Then install **Bsale by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Bsale MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Bsale access token** and **Country**. See [Before you connect](https://usefulapi.io/bsale/#setup) for where to find them.

### Do I put my Bsale key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Bsale access token** and **Country**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Bsale credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Bsale API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Bsale.

### Can the AI change my Bsale data?

Yes, if you approve it. 6 of the 26 Bsale tools can create or change data. The other 20 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`bsale_usage_status` is free). They do not change the limits of the Bsale API, which still apply. Each subscription covers this Bsale server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `bsale_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `bsale_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `bsale_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Bsale tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `bsale_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Bsale MCP server page](https://usefulapi.io/bsale/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
