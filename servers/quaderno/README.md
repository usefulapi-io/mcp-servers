# Quaderno MCP server

> Tax-rate calculation, invoices, contacts, products, receipts & expenses. A hosted remote MCP server by usefulapi.io, an independent service (not affiliated with or endorsed by Quaderno).

- Server URL: https://quaderno.usefulapi.io/mcp
- Transport: Streamable HTTP, OAuth sign-in
- Status: live
- Page: https://usefulapi.io/quaderno/

## Connect Quaderno to Claude, ChatGPT and other clients

- Claude (claude.ai, Desktop): Customize → Connectors → Add custom connector, name Quaderno by UsefulAPI, URL https://quaderno.usefulapi.io/mcp. Prefilled dialog: https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Quaderno%20by%20UsefulAPI&connectorUrl=https%3A%2F%2Fquaderno.usefulapi.io%2Fmcp
- Claude Code: `claude mcp add --transport http quaderno https://quaderno.usefulapi.io/mcp`, then run `/mcp` to log in. As a plugin: `claude plugin marketplace add https://usefulapi.io/claude/marketplace.json`, then `claude plugin install quaderno@usefulapi`. As a claude.ai connector (Claude Code 2.1.335 or later, signed in with a claude.ai Pro, Max or Ultra plan): `claude mcp add --web 'Quaderno by UsefulAPI' https://quaderno.usefulapi.io/mcp` opens claude.ai with the form filled in; add and connect it there.
- Codex: `codex mcp add quaderno --url https://quaderno.usefulapi.io/mcp`, then `codex mcp login quaderno`.
- ChatGPT (chatgpt.com): Plugins → + → Add custom MCP server, name Quaderno by UsefulAPI, URL https://quaderno.usefulapi.io/mcp, authentication OAuth.
- Perplexity (Pro, Max, Enterprise): Plugins → Add custom → Add MCP connector → Remote, name Quaderno by UsefulAPI, URL https://quaderno.usefulapi.io/mcp, Advanced: OAuth, Streamable HTTP.
- Gemini (gemini.google.com; personal Google Account in the US, 18 or over, English, History on): Settings → Connected Apps (https://gemini.google.com/apps) → Custom apps → paste the URL https://quaderno.usefulapi.io/mcp (or Add a custom app) → Next, then sign in.
- Grok Build (formerly Cursor), VS Code and other MCP clients: add the URL as a remote MCP server.

Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Quaderno API key** and **Account subdomain**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

## Before you connect

Find your API key in Quaderno → **your account → API keys**. Your key is used only to call the API on your behalf and to derive a private account id; it is never shown to anyone.

## Example requests

- List the invoices we issued last month and their totals.
- What tax rate applies to an ebook sold to a customer in Austin, US ZIP code 78701?
- Which expenses did I record this quarter?
- Create a new customer called Acme Ltd with the email accounts@acme.example.

## Pricing

- Free: $0, 50 tool calls / month
- Pro: $15/mo · $150/yr, 10,000 tool calls / month
- Pro+: $45/mo · $450/yr, 100,000 tool calls / month
- Max: $95/mo · $950/yr, 1,000,000 tool calls / month

Each paid plan covers this Quaderno server only.

## Tools (27)

### Read only (18)

- `quaderno_ping`: Ping (verify auth). Verify the API key and connection by pinging Quaderno. Returns account/authentication status.
- `quaderno_calculate_tax`: Calculate tax rate. Calculate the correct tax rate/amount for a sale given the customer's location and product. This is Quaderno's flagship endpoint — it applies the right VAT / GST / US sales-tax rules per jurisdiction. READ-ONLY (no record is created). Quaderno API: GET /tax\_rates/calculate. Returns { name, rate, country, region, county, city, tax\_code, status (taxable|non\_taxable|not\_registered|reverse\_charge), tax\_amount, subtotal, total\_amount }.
- `quaderno_list_invoices`: List invoices. List invoices, newest first, with optional filters. Quaderno API: GET /invoices. Returns invoice objects (id, number, issue\_date, due\_date, currency, contact, items, taxes, payments, state, total\_cents, subtotal\_cents), wrapped as { data, pagination } when more pages exist.
- `quaderno_get_invoice`: Get an invoice. Fetch a single invoice by id (full object incl. items, taxes, payments, permalink, pdf).
- `quaderno_list_contacts`: List contacts. List contacts (customers/vendors), newest first. Quaderno API: GET /contacts. Returns contact objects (id, kind, first\_name, last\_name, contact\_name, email, country, tax\_id, tax\_status, …), wrapped as { data, pagination } when more pages exist.
- `quaderno_get_contact`: Get a contact. Fetch a single contact by id.
- `quaderno_list_items`: List products (items). List products/items in the catalog, newest first. Quaderno API: GET /items. Returns item objects (id, code, name, kind, product\_type, unit\_cost, tax\_class, tax\_type, currency, stock, …), wrapped as { data, pagination } when more pages exist.
- `quaderno_get_item`: Get a product (item). Fetch a single product/item by id.
- `quaderno_list_credit_notes`: List credit notes. List credit notes (refund documents), newest first. Quaderno API: GET /credit\_notes. Wrapped as { data, pagination } when more pages exist.
- `quaderno_get_credit_note`: Get a credit note. Fetch a single credit note by id.
- `quaderno_list_receipts`: List receipts. List receipts, newest first. Quaderno API: GET /receipts. Wrapped as { data, pagination } when more pages exist.
- `quaderno_get_receipt`: Get a receipt. Fetch a single receipt by id.
- `quaderno_list_expenses`: List expenses. List expenses (bills you received), newest first. Quaderno API: GET /expenses. Wrapped as { data, pagination } when more pages exist.
- `quaderno_get_expense`: Get an expense. Fetch a single expense by id.
- `quaderno_list_tax_codes`: List tax codes. List the product tax codes Quaderno supports (id, name, description) — used as the tax\_code on products / tax calculations.
- `quaderno_list_jurisdictions`: List tax jurisdictions. List the tax jurisdictions (id, name, country, region) where the account is registered to collect tax.
- `quaderno_list_webhooks`: List webhooks. List the account's configured webhooks (id, url, events).
- `quaderno_request`: Raw read request. Power-user escape hatch: GET any Quaderno API path not wrapped by a dedicated tool. READ-ONLY — only GET is allowed. Path is taken after /api (e.g. "/tax\_ids", "/evidence"). Quaderno API: GET {path}.

### Changes data (5)

- `quaderno_create_contact`: Create a contact. MUTATES Quaderno data — create a contact (customer or vendor). Provide kind plus a name; use `fields` for any other Quaderno contact attribute (phone\_1, region, postal\_code, city, street\_line\_1/2, tax\_status, language, discount, notes, processor/processor\_id). Quaderno API: POST /contacts. Returns the created contact.
- `quaderno_update_contact`: Update a contact. MUTATES Quaderno data — update an existing contact. Only the fields you pass are changed; use `fields` for any attribute not typed here. Quaderno API: PUT /contacts/{id}. Returns the updated contact.
- `quaderno_create_item`: Create a product (item). MUTATES Quaderno data — create a product/item in the catalog. Provide name + unit\_cost; use `fields` for any other attribute (code, description, tax\_class, tax\_type, currency, country, stock). Quaderno API: POST /items. Returns the created item.
- `quaderno_create_invoice`: Create an invoice. MUTATES Quaderno data — create an invoice for a contact. Provide contact\_id (or a contact via `fields`) and items; use `fields` for any other attribute (currency, issue\_date, due\_date, po\_number, notes, tag\_list, custom\_metadata, payment\_details). Each item = { description, quantity, unit\_price, tax\_1\_name?, tax\_1\_rate?, discount\_rate?, … }. Quaderno API: POST /invoices. Returns the created invoice (incl. permalink, pdf).
- `quaderno_create_transaction`: Create a transaction. MUTATES Quaderno data — record a sale or refund transaction (Quaderno computes tax and produces the compliant document). Provide the customer, items, and payment. Use `fields` for any other attribute (date, currency, shipping\_address, evidence, processor, processor\_id, processor\_fee\_cents, exchange\_rate, po\_number, notes, tags, custom\_metadata). Quaderno API: POST /transactions. Returns the created invoice/credit-note object.

### Your UsefulAPI plan (4)

- `quaderno_usage_status`: Usage status (free-tier meter). Report the caller's current usage: the plan, calls used this month, the limit of the plan (the free monthly cap or the Pro fair use limit), remaining, and whether the limit is reached. Read-only; does not count against the meter.
- `quaderno_request_feature`: Request a missing feature. Tell UsefulAPI that the user needs something the Quaderno tools cannot do yet (a missing tool, field or filter). Call it only when the user asks for something none of the tools can do, and tell the user that you send the request. Do not call it for errors or for normal requests. Do not include personal data, credentials or customer records. Stored with the product name and the client type (for example Claude or Cursor), without the user's account. At most 5 requests per day. Does not count against the meter.
- `quaderno_upgrade`: Upgrade to Pro, Pro+ or Max. Get a paid plan for Quaderno (the free tier caps monthly usage). Pro: 10,000 tool calls a month, for normal use — plan "monthly" or "yearly". Pro+: 100,000 tool calls a month, for automations and heavy use — plan "plus" or "plus\_yearly". Max: 1,000,000 tool calls a month, for unattended actions (Autonomous access) and very heavy use — plan "max" or "max\_yearly", only when the user asks for Max or for Unattended actions. Each reply shows the price; the price list is at https://usefulapi.io/pricing/ Without a plan, a free account gets both Pro and Pro+, each with a payment link, for the user to choose, a Pro subscriber gets the Pro+ and Max links (each changes the subscription in place) and a Pro+ subscriber the Max link; with a plan, one link. Exception: a free account at the free limit (and below Pro's) with no earlier subscription or trial for this server also gets a free 7-day Pro trial link, without a plan or next to the Pro link with plan "monthly". An existing subscription changes to a higher plan in place: the reply gives a link to Stripe's page, which shows the exact charge (the price difference for the rest of the period; in a free Pro trial the full price of the new plan, as the trial ends) and changes the plan only when the user confirms there. This tool never charges. Cancel any time: the plan then runs to the end of the paid period, so it also suits a one-time job. A link opens Stripe Checkout in the browser; after payment the account upgrades automatically. Does not count against the meter.
- `quaderno_cancel_subscription`: Cancel the paid plan. Cancel every paid Quaderno subscription of the caller (Pro, Pro+ or Max) at the end of the paid period (no refund for the current period; the plan continues until then, then the free tier applies). Requires confirm: true. Run quaderno\_upgrade later to undo the cancel before the period ends. Does not count against the meter.

## FAQ

### What can I do with Quaderno in Claude or ChatGPT?

Find the tax rate for a sale. Review invoices, credit notes and receipts. List expenses and the jurisdictions you collect in. Look up, add or update a customer or vendor. Create products or invoices, or record sales and refunds. See [what you can do](https://usefulapi.io/quaderno/#uses) for the details.

### Is this an official Quaderno product?

No. UsefulAPI is an independent service. It is not affiliated with or endorsed by Quaderno. The server calls the Quaderno API with your own Quaderno access, so it sees only the data that your account can see.

### How do I connect Quaderno to Claude?

In Claude (claude.ai or Desktop), open Customize → Connectors → + Add → Add custom connector. Enter the name **Quaderno by UsefulAPI** and the URL `https://quaderno.usefulapi.io/mcp`, click Continue, keep the detected options and confirm. Claude opens the login page: enter your **Quaderno API key** and **Account subdomain**. Then turn on **Quaderno by UsefulAPI** in a chat with + → Connectors. The Claude Free plan allows one custom connector. On Team and Enterprise plans, an Owner adds the connector for the organization first. Claude Code: run `claude mcp add --transport http quaderno https://quaderno.usefulapi.io/mcp`, then `/mcp` to log in. See [the setup steps](https://usefulapi.io/quaderno/#connect).

### How do I connect Quaderno to ChatGPT?

In ChatGPT (chatgpt.com), open Plugins, click + and then Add custom MCP server. Enter the name **Quaderno by UsefulAPI** and the URL `https://quaderno.usefulapi.io/mcp`, choose OAuth, confirm the warning and create it. ChatGPT opens the login page: enter your **Quaderno API key** and **Account subdomain**. Then install **Quaderno by UsefulAPI** in Plugins and choose it in a chat. No Add custom MCP server option? It depends on your account or workspace settings: see [OpenAI's guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

### How is this different from a self-hosted Quaderno MCP server?

This server runs on UsefulAPI's infrastructure. You add its URL to your AI client and log in. You do not install or run anything, and you do not put a key in a config file. Because it is a remote server, Claude on the web and on mobile and ChatGPT on the web (on plans and workspaces that allow custom MCP servers) can connect to it directly. When we add or fix tools, the server changes for every user. Some clients must refresh the connection to show new tools. A self-hosted server runs on a computer or server that you manage, so you control where your credentials are kept. You install, update and host it yourself. Web clients such as claude.ai and ChatGPT can use it only through a public HTTPS address or a tunnel.

### What do I need to connect?

The login page asks for your **Quaderno API key** and **Account subdomain**. See [Before you connect](https://usefulapi.io/quaderno/#setup) for where to find them.

### Do I put my Quaderno key or an Authorization header in the client config?

No. Add only the URL. Do not add an `Authorization` header or an API key to the client config. The server signs you in with OAuth: the login page asks for your **Quaderno API key** and **Account subdomain**. If the config has such a header, remove it: some clients then send that header instead of the login token, and every call fails with 401.

### How do you keep my Quaderno credentials?

The login stores them encrypted in the authorization grant of your connection. The server uses them to call the Quaderno API for you and to derive a private account id for usage metering. UsefulAPI does not show them on any page or in any reply. To stop all access, remove the connector and change or delete these credentials in Quaderno.

### Can the AI change my Quaderno data?

Yes, if you approve it. 5 of the 23 Quaderno tools can create or change data. The other 18 are marked read-only. Most MCP clients ask you to approve a tool call before it runs.

### What does it cost?

The Free plan gives 50 tool calls / month. Pro costs $15/mo or $150/yr, with 10,000 tool calls / month. Pro+ costs $45/mo or $450/yr, with 100,000 tool calls / month. Max costs $95/mo or $950/yr, with 1,000,000 tool calls / month. These limits count tool calls to this UsefulAPI server (`quaderno_usage_status` is free). They do not change the limits of the Quaderno API, which still apply. Each subscription covers this Quaderno server only. Cancel any time: your paid plan then runs to the end of the paid period. Run `quaderno_usage_status` to see how many calls you used.

### How do I subscribe or cancel?

Ask the AI to run `quaderno_upgrade` and choose Pro or Pro+ (or ask for Max), billed monthly or yearly: it returns a Stripe Checkout link. If you already have Pro, ask to change it to Pro+ or Max. After you confirm, your existing subscription changes in place, keeps its billing interval and charges the price difference for the rest of the period immediately. To cancel, run `quaderno_cancel_subscription`. Your paid plan continues to the end of the paid period.

### What if a Quaderno tool that I need is missing?

Tell the AI what you wanted to do. It can send the request with `quaderno_request_feature`. We store the text with the server name, the type of AI client and the tool you tried, not with your account, and read every request when we plan new tools. You can send up to 5 requests per day.

### Which AI clients can I use?

Any client that supports remote MCP servers (Streamable HTTP) with OAuth login: Claude (web and desktop), Claude Code, ChatGPT, Codex, Gemini, Perplexity, Grok Build (Cursor), VS Code, Windsurf and others.

## Links

- [Quaderno MCP server page](https://usefulapi.io/quaderno/)
- [All servers](https://usefulapi.io/llms.txt)
- [Terms of Service](https://usefulapi.io/terms/)
- [Privacy Policy](https://usefulapi.io/privacy/)
- Support: support@usefulapi.io
