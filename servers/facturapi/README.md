# Facturapi MCP server

> Read customers, invoices and receipts; create customers, products and draft invoices in Facturapi. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Facturapi).

- Server URL: https://facturapi.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/facturapi/

## Connect Facturapi to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Facturapi by UsefulAPI, URL https://facturapi.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Facturapi%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Ffacturapi.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http facturapi https://facturapi.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install facturapi@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Facturapi by UsefulAPI' https://facturapi.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add facturapi --url https://facturapi.usefulapi.io/mcp`, then `codex mcp login facturapi`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Facturapi by UsefulAPI, URL https://facturapi.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Facturapi by UsefulAPI, URL https://facturapi.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://facturapi.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Facturapi secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Use a **sk_test_** key to try things out, or a **sk_live_** key for real invoices. Find the keys in your Facturapi dashboard under the organization's API keys. Account keys (sk_user_) are not accepted. The key is used only to call the API on your behalf and to derive a private account id.

## Example requests

- Which invoices from this month are still unpaid, and what is the total?
- Find the customer with RFC XAXX010101000 and show their details.
- Create a draft invoice for customer cus\_123 with two units of product prd\_456.
- Search the SAT product key catalog for software services.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr per user, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr per user, 100,000 tool calls / month
- Max: $95/mo · $950/yr per user, 1,000,000 tool calls / month

Each paid plan covers this Facturapi server only.

## Tools (19)

### Read only (12)

- `facturapi_get_organization`: Get the organization. Get the organization that owns this API key: legal name, tax id (RFC), tax regime, environment, and settings. Good first call to confirm which company the key controls.
- `facturapi_list_customers`: List customers. Search or list the organization's customers (receivers of invoices) with legal name, RFC, tax system and email.
- `facturapi_get_customer`: Get a customer. Get one customer by id, including RFC, legal name, tax system, address and default invoice use.
- `facturapi_list_products`: List products. Search or list the organization's products and services (catalog items used on invoices) with description, product key, price, unit and taxes.
- `facturapi_get_product`: Get a product. Get one product by id, including its SAT product key, unit key, price and tax settings.
- `facturapi_search_product_keys`: Search SAT product keys. Search the SAT product and service key catalog (clave prodserv), needed to create a product. Use the returned key as product\_key.
- `facturapi_search_units`: Search SAT unit keys. Search the SAT measurement unit catalog (clave unidad), needed for a product's unit\_key.
- `facturapi_list_invoices`: List invoices. List or search CFDI invoices: folio, customer, total, payment status, SAT UUID and date. Filter by date range, customer, type, payment status or series.
- `facturapi_get_invoice`: Get an invoice. Get one invoice by id: status, folio, SAT UUID, customer, items, totals, payment status and cancellation status.
- `facturapi_get_invoice_download_url`: Get an invoice download link. Get a temporary download URL for an invoice file: PDF, XML or ZIP (PDF and XML).
- `facturapi_list_receipts`: List e-receipts. List or search e-receipts (non-fiscal sales receipts that a customer can later convert to an invoice). Filter by date range or customer.
- `facturapi_get_receipt`: Get an e-receipt. Get one e-receipt by id, including its items, total, customer and whether it was invoiced.

### Changes data (3)

- `facturapi_create_customer`: Create a customer. Create a customer (invoice receiver) with legal name, RFC, SAT tax system and postal code. Creates a record only; nothing is sent or stamped.
- `facturapi_create_product`: Create a product. Create a product or service for invoices, with its SAT product key, price and unit. Use facturapi\_search\_product\_keys and facturapi\_search\_units first.
- `facturapi_create_draft_invoice`: Create a draft invoice. Create a DRAFT CFDI invoice for an existing customer and existing products. A draft is not stamped and not sent to the SAT; review it in the Facturapi dashboard before stamping there. Facturapi API: POST /invoices with status 'draft'.

### Your UsefulAPI plan (4)

- `facturapi_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `facturapi_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Facturapi tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `facturapi_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Facturapi (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `facturapi_cancel_subscription`: Cancel the paid plan. Cancel every paid Facturapi subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run facturapi\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Facturapi in Claude or ChatGPT?

Find invoices and their totals. Look up a customer and its tax details. Find the catalog keys for a product. Get the PDF or XML file of an invoice. Review e-receipts before invoicing them. Create a customer and a draft invoice. See [what you can do](https://usefulapi.io/facturapi/#uses) for the details.

### Is this an official Facturapi product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Facturapi. The server calls the Facturapi API with your own Facturapi access, so it sees only the data that your account can see.

### How do I connect Facturapi to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Facturapi by UsefulAPI** and the URL `https://facturapi.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Facturapi secret key**. Then turn on **Facturapi by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http facturapi https://facturapi.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/facturapi/#connect).

### How do I connect Facturapi to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Facturapi by UsefulAPI** and the URL `https://facturapi.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Facturapi secret key**. Then install **Facturapi by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Facturapi MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Facturapi secret key**. See [Before you connect](https://usefulapi.io/facturapi/#setup) for where to find it.

### Do I put my Facturapi key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Facturapi secret key**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Facturapi credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Facturapi API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Facturapi.

### Can the AI change my Facturapi data?

Yes, if you approve it. 3 of the 15 Facturapi tools can create or change data. The other 12 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`facturapi_usage_status` is free). They do not change the limits of the Facturapi API, which still apply. Each subscription covers this Facturapi server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `facturapi_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `facturapi_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `facturapi_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Facturapi tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `facturapi_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Facturapi MCP server page](https://usefulapi.io/facturapi/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
