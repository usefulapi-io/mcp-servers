# TOConline MCP server

> Read TOConline customers, suppliers, products, sales documents, receipts and purchases. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by TOConline).

- Server URL: https://toconline.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/toconline/

## Connect TOConline to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name TOConline by UsefulAPI, URL https://toconline.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TOConline%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ftoconline.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http toconline https://toconline.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install toconline@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'TOConline by UsefulAPI' https://toconline.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add toconline --url https://toconline.usefulapi.io/mcp`, then `codex mcp login toconline`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name TOConline by UsefulAPI, URL https://toconline.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name TOConline by UsefulAPI, URL https://toconline.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://toconline.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API URL**, **OAuth URL**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

An Empresário opens **Empresa → Configurações → Dados API** and names an integrator. The integrator receives a 72-hour link containing the Client ID, Client secret, OAuth URL and API URL. Paste those values below. Keep the registered redirect URI unless it was changed in TOConline; its default is **https://oauth.pstmn.io/v1/callback**. The authorization redirect is read directly and never followed. TOConline may require an active commercial-management licence for writes; this server exposes only reads. Credentials are used only to call TOConline, and are never displayed or returned.

## Example requests

- List my TOConline customers and find one by tax number.
- Which sales invoices are still open?
- Show the line items on a sales document.
- Find the product with item code 100 and its sales price.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per company, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per company, 100,000 tool calls / month
- Max: $95/mo · $950/yr per company, 1,000,000 tool calls / month

Each paid plan covers this TOConline server only.

## Tools (24)

### Read only (20)

- `toconline_list_customers`: List customers. List the connected TOConline company's customers. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_suppliers`: List suppliers. List the connected TOConline company's suppliers. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_products`: List products. List the connected TOConline company's products. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_services`: List services. List the connected TOConline company's services. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_sales_documents`: List sales documents. List the connected TOConline company's sales documents. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_sales_receipts`: List sales receipts. List the connected TOConline company's sales receipts. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_purchase_documents`: List purchase documents. List the connected TOConline company's purchase documents. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_purchase_payments`: List purchase payments. List the connected TOConline company's purchase payments. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_countries`: List countries. List the connected TOConline company's countries. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_tax_descriptors`: List tax descriptors. List the connected TOConline company's tax descriptors. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_item_families`: List item families. List the connected TOConline company's item families. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_units_of_measure`: List units of measure. List the connected TOConline company's units of measure. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_document_series`: List document series. List the connected TOConline company's document series. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_list_currencies`: List currencies. List the connected TOConline company's currencies. Returns the vendor's JSON:API data, attributes, relationships and pagination metadata. Read-only.
- `toconline_get_customer`: Get customer. Read one TOConline customer by numeric record id. Returns its JSON:API data and relationships.
- `toconline_get_supplier`: Get supplier. Read one TOConline supplier by numeric record id. Returns its JSON:API data and relationships.
- `toconline_get_sales_document`: Get sales document. Read one TOConline sales document by numeric record id. Returns its JSON:API data and relationships.
- `toconline_get_sales_receipt`: Get sales receipt. Read one TOConline sales receipt by numeric record id. Returns its JSON:API data and relationships.
- `toconline_get_purchase_payment`: Get purchase payment. Read one TOConline purchase payment by numeric record id. Returns its JSON:API data and relationships.
- `toconline_list_sales_document_lines`: List sales document lines. Read all line items of a sales document. GET /api/commercial\_sales\_documents/{id}/lines. No documents are changed or finalized.

### Your UsefulAPI plan (4)

- `toconline_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `toconline_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the TOConline tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `toconline_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for TOConline (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `toconline_cancel_subscription`: Cancel the paid plan. Cancel every paid TOConline subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run toconline\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with TOConline in Claude or ChatGPT?

Find customer and supplier details. Review sales documents and invoice lines. Check purchases and recorded payments. Look up products and accounting reference data. See [what you can do](https://usefulapi.io/toconline/#uses) for the details.

### Is this an official TOConline product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by TOConline. The server calls the TOConline API with your own TOConline access, so it sees only the data that your account can see.

### How do I connect TOConline to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **TOConline by UsefulAPI** and the URL `https://toconline.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **API URL**, **OAuth URL**, **Client ID** and **Client secret**. Then turn on **TOConline by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http toconline https://toconline.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/toconline/#connect).

### How do I connect TOConline to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **TOConline by UsefulAPI** and the URL `https://toconline.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **API URL**, **OAuth URL**, **Client ID** and **Client secret**. Then install **TOConline by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted TOConline MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **API URL**, **OAuth URL**, **Client ID** and **Client secret**. See [Before you connect](https://usefulapi.io/toconline/#setup) for where to find them.

### Do I put my TOConline key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **API URL**, **OAuth URL**, **Client ID** and **Client secret**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my TOConline credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the TOConline API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in TOConline.

### Can the AI change my TOConline data?

All 20 TOConline tools are marked read-only.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`toconline_usage_status` is free). They do not change the limits of the TOConline API, which still apply. Each subscription covers this TOConline server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `toconline_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `toconline_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `toconline_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a TOConline tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `toconline_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [TOConline MCP server page](https://usefulapi.io/toconline/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
